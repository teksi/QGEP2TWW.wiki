# Dealing with customizations

* Step 1: Migrate customization
* Step 2: Detect and migrate custom value lists
* Step 3: Restore identifiers with initial values

## Detect and migrate custom columns

Detects custom columns (if they are named `usr_` and generates migration queries (create and fill custom columns) (**Work in progress**).

Alternatively, PUM library can be used to list the customisation of QGEP database.

```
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
## Detect and migrate custom value lists.
If you have added a new value in a qgep list, you must have assigned a corresponding `vsacode` beside the new `code`. The entities should have been migrated with the value corresponding to the `vsacode`.

In order to migrate you customisation you must:

* Detect the modified value lists
* Migrate the modified values in tww value lists
* Detect the entities with customized values
* Update their values in tww

### Detect the modified values lists
```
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

        -- objets présents dans schema2 mais absents dans schema1
        --RETURN QUERY EXECUTE format(
        --    'SELECT %L, %L, value_fr
        --     FROM %I.%I
        --     EXCEPT
       --      SELECT %L, %L, value_fr
       --      FROM %I.%I',
        --     schema2, r.table_b,
        --     schema2, r.table_b,
        --     schema2, r.table_b,
        --     schema1, r.table_a
        --);

    END LOOP;
END;
$$;

select diff_entities_between_schemas('qgep_vl', 'tww_vl')

select diff_entities_between_schemas('qgep_vl', 'tww_vl')
```

## Migrate identifiers

`Obj_id` were assigned to `identifier` in order to have a similar key for the migration of customisation. In this step, original values are restored.

Generate queries (**Work In Progress**)

```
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