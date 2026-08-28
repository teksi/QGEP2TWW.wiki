# Dealing with customizations

* Step 1: Migrate customization
* Step 2: Detect and migrate custom value lists
* Step 3: Restore identifiers with initial values

## Some customization examples

```sql
-- Custom attributes
ALTER TABLE qgep_od.manhole ADD COLUMN IF NOT EXISTS usr_orientation numeric;

-- Custom values in values lists (rename existing and add new value)
UPDATE qgep_vl.wastewater_structure_structure_condition SET value_fr = 'Z0_ne_fonctionne_plus' WHERE code = 3363;
INSERT INTO qgep_vl.manhole_function (code, vsacode, value_fr, active) VALUES (10001, 10001, 'chambre_mixte', true);

-- Custom values list
ALTER TABLE qgep_od.manhole ADD COLUMN IF NOT EXISTS usr_screen_shape int4;
DROP TABLE IF EXISTS qgep_vl.usr_screen_shape;
CREATE TABLE qgep_vl.usr_screen_shape (CONSTRAINT pkey_qgep_vl_usr_screen_shape_code PRIMARY KEY (code)) INHERITS (qgep_sys.value_list_base);
INSERT INTO qgep_vl.usr_screen_shape (code, vsacode, value_en, value_fr, active) VALUES
     (10001, 10001, 'rectangular', 'rectangulaire', true),
     (10002, 10002, 'square', 'carre', true),
     (10003, 10003, 'round', 'rond', true);

-- Change column size
ALTER TABLE qgep_od.wastewater_structure ALTER COLUMN remark TYPE varchar(255);
```

## Detect and migrate custom columns

### Detect custom columns with SQL
Detects custom columns (if they are named `usr_` and generates migration queries (create and fill custom columns) (**Work in progress**).

```sql
SELECT table_name, column_name,     data_type,
    udt_name AS pg_type,
    is_nullable,
	concat('alter table ', table_name, ' add column ', column_name, ' ', udt_name, ';'),
	concat('update tww.', table_name, ' as tww set tww.', column_name, '=qgep.', column_name, ' from qgep.', table_name, ' where tww.identifier = qgep.identifier' )
FROM information_schema.columns
WHERE table_schema = 'qgep_od'
  AND column_name LIKE 'usr\_%' ESCAPE '\' and table_name not like 'vw_%'
ORDER BY table_name, column_name;
```

### Detects changes with PUM library
Alternatively, PUM library can be used to list the customisation of QGEP database

https://github.com/opengisch/pum/blob/main/docs/docs/tools/checker.md

```
pum ^
-p "postgresql://postgres:postgres@localhost/qgep_custom" check "postgresql://postgres:postgres@localhost/qgep_163"  ^
--exclude-schema qgep_vl ^
--exclude-schema qgep_ig ^
--exclude-schema public ^
--exclude-schema qgep_sys ^
--ignore views constraints triggers sequences indexes functions rules ^
 --format html  --output_file C:\Temp\comparison_report.html
```


## Detect and migrate custom value lists.
If you have added a new value in a qgep list, you must have assigned a corresponding `vsacode` beside the new `code`. The entities should have been migrated with the value corresponding to the `vsacode`.

In order to migrate your customisations you must:

* Detect the modified value lists
* Migrate the modified values in tww value lists
* Detect the entities with customized values
* Update their values in tww

### Detect the modified values lists

/!\ There are many false positive, value which have changed their names between QGEP and TWW. 

```sql
drop function if exists diff_entities_between_schemas;
CREATE OR REPLACE FUNCTION diff_entities_between_schemas(
    schema1 text,
    schema2 text
)
RETURNS TABLE(schema text, table_name text, identifier varchar(100))
LANGUAGE plpgsql AS
$$
DECLARE
    r record;
BEGIN
    FOR r IN
        SELECT
            t1.table_name AS table_a,
            t2.table_name AS table_b
        FROM information_schema.tables t1
        JOIN information_schema.tables t2
          ON t1.table_name = t2.table_name
        WHERE t1.table_schema = schema1
          AND t2.table_schema = schema2
          AND EXISTS (
              SELECT 1
              FROM information_schema.columns c
              WHERE c.table_schema = schema1
                AND c.table_name = t1.table_name
                AND c.column_name = 'value_fr'
          )
          AND EXISTS (
              SELECT 1
              FROM information_schema.columns c
              WHERE c.table_schema = schema2
                AND c.table_name = t2.table_name
                AND c.column_name = 'value_fr'
          )
    LOOP

        -- objets présents dans schema1 mais absents dans schema2
        RETURN QUERY EXECUTE format(
            'SELECT %L, %L, value_fr
             FROM %I.%I
             EXCEPT
             SELECT %L, %L, value_fr
             FROM %I.%I',
             schema1, r.table_a,
             schema1, r.table_a,
             schema1, r.table_a,
             schema2, r.table_b
        );
    END LOOP;
END;
$$;

select diff_entities_between_schemas('qgep_vl', 'tww_vl')
```

## Migrate identifiers

`Obj_id` were assigned to `identifier` in order to have a similar key for the migration of customisation. In this step, original values are restored.

Generate queries (**Work In Progress**)

```sql
SELECT string_agg(sql, E'\n\n')
FROM (
SELECT format($sql$

-- %I
update tww.%I as tww 
set tww.identifier=qgep.identifier 
from qgep.%I as qgep
where tww.identifier = qgep.identifier;

$sql$,
table_name,
table_name,
table_name,
table_name) as sql
FROM information_schema.tables
WHERE table_schema = 'tww_od'
  AND table_name IN (
      'file',
      'data_media',
      'maintenance_event',
      'organisation',
      'wastewater_structure',
      'wastewater_networkelement',
      'structure_part',
      'reach_point',
      'pipe_profile',
      'catchment_area',
      'connection_object',
      'control_center',
      'hazard_source',
      'hydr_geometry',
      'hydraulic_char_data',
      'measurement_result',
      'measurement_series',
      'measuring_device',
      'measuring_point',
      'mechanical_pretreatment',
      'overflow',
      'overflow_char',
      'retention_body',
      'river_bank',
      'river_bed',
      'sector_water_body',
      'substance',
      'surface_runoff_parameters',
      'surface_water_bodies',
      'throttle_shut_off_unit',
      'waste_water_treatment',
      'water_catchment',
      'water_control_structure',
      'water_course_segment',
      'wwtp_energy_use',
      'zone'
  )
ORDER BY table_name) s;
```