# Making QGEP Export Ready

This is the hardest / most complex step! Courage!

> [!Note]
> If necessary, drop symbology triggers to avoid high computation time when dealing with mass edits

```sql
SELECT qgep_sys.drop_symbology_triggers() ;
```

## Filling organization subclasses

For each item in qgep_od.organisation, there should be the same `obj_id` in either `Municipality`, `Private `or `Wastewater_association`

```sql
-- Insert Municipalities
INSERT INTO qgep_od.municipality (obj_id)
VALUES 
( '1' ),
( '5' ),
( '6' ),
( '7' );

-- Insert Private / unknown
INSERT INTO qgep_od.private (obj_id)
VALUES
( '2' ),
( '3' ),
( '4' );

-- Insert wastewater associations
/*INSERT INTO qgep_od.waste_water_association (obj_id)
VALUES
( 'ch13p7mzOG000015' );*/
```

> [!WARNING]
> If this is not set correctly following message will appear at export:
> 
> ERROR: number of subclass elements of wastewater_structure NOT CORRECT in schema qgep_od: 
Add missing obj_id in wastewater_structure subclasses so that number of subclass elements match wastewater_structure elements. 
See qgep logs tab for details.
>
> Sucess: OK: Integrity checks organisation

## Check for unrelated WS

```sql
SELECT ws.obj_id
   FROM qgep_od.wastewater_structure ws
     LEFT JOIN qgep_od.cover main_co ON main_co.obj_id::text = ws.fk_main_cover::text
     LEFT JOIN qgep_od.structure_part main_co_sp ON main_co_sp.obj_id::text = ws.fk_main_cover::text
     LEFT JOIN qgep_od.manhole ma ON ma.obj_id::text = ws.obj_id::text
     LEFT JOIN qgep_od.special_structure ss ON ss.obj_id::text = ws.obj_id::text
     LEFT JOIN qgep_od.discharge_point dp ON dp.obj_id::text = ws.obj_id::text
     LEFT JOIN qgep_od.infiltration_installation ii ON ii.obj_id::text = ws.obj_id::text
     LEFT JOIN qgep_od.wwtp_structure wt ON wt.obj_id::text = ws.obj_id::text
     LEFT JOIN qgep_od.wastewater_networkelement ne ON ne.obj_id::text = ws.fk_main_wastewater_node::text
     LEFT JOIN qgep_od.wastewater_node wn ON wn.obj_id::text = ws.fk_main_wastewater_node::text
     LEFT JOIN qgep_od.channel ch ON ch.obj_id::text = ws.obj_id::text
            WHERE ma.obj_id IS NULL
            AND ss.obj_id IS NULL 
            AND dp.obj_id IS NULL 
            AND ii.obj_id IS NULL 
            AND wt.obj_id IS NULL 
            AND ch.obj_id IS NULL ;
```

## Check and fill missing foreign keys

When you create an interlis export from QGIS, messages are loggued in QGIS. They count the number of entities missing `fk_owner`, `fk_dataowner`, `fk_provider`.

See an example of sql script to generate the queries for each table below.

### Check and fill missing foreign keys`fk_owner`

```
select obj_id, fk_owner 
from qgep_od.wastewater_structure 
where fk_owner is null;
```

Fill missing `fk_owner`

```
update qgep_od.wastewater_structure 
set fk_owner = 'XXXXXXXXXX'
where fk_owner is null;
```

### Check and fill missing `fk_dataowner`

```
select obj_id, fk_dataowner
from qgep_od.wastewater_structure 
where fk_owner is null;
```

Fill missing `fk_dataowner`

```
update qgep_od.wastewater_structure 
set fk_dataowner= 'XXXXXXXXXX'
where fk_dataowneris null;
```

### Check and fill missing `fk_provider`

```
select obj_id, fk_provider
from qgep_od.wastewater_structure 
where fk_provider is null;
```

Fill missing `fk_provider`

```
update qgep_od.wastewater_structure 
set fk_provider= 'XXXXXXXXXX'
where fk_provider is null;
```



## Handle unique identifiers


```sql
-- Add new column to store original identifiers
ALTER TABLE qgep_od.wastewater_structure 
ADD COLUMN pully_identifier varchar(60);

-- Copy old identifiers to new column
UPDATE qgep_od.wastewater_structure 
SET pully_identifier = identifier
WHERE identifier IS NOT NULL;

-- Set to identifier to obj_id to avoid issues during migration
UPDATE qgep_od.wastewater_structure 
SET identifier = obj_id;
```

For 

`wastewater_structure`
`wastewater_networkelement`
`structure_part`
`maintenance_event`
`file`

## Generate queries for identifier processing and missing foreign key for the list of table concerned

Sql must be adapted to your default value
```
SELECT string_agg(sql, E'\n\n')
FROM (
SELECT format($sql$
-- %I
UPDATE qgep_od.%I
SET identifier = obj_id;

UPDATE qgep_od.%I
SET fk_provider = '00000000OG000000'
WHERE fk_provider IS NULL;

UPDATE qgep_od.%I
SET fk_dataowner = '00000000OG000000'
WHERE fk_dataowner IS NULL;

$sql$,
table_name,
table_name,
table_name,
table_name) as sql
FROM information_schema.tables
WHERE table_schema = 'qgep_od'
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

## Check `year_of_construction ``

```
select year_of_construction 
from qgep_od.wastewater_structure 
where year_of_construction < 1900;
```

```
update qgep_od.wastewater_structure 
set year_of_construction = NULL
where year_of_construction < 1900
```

## Remark with special caracters

```
select remark, regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')
from qgep_od.wastewater_structure 
WHERE remark~ E'[\\r\\n]';
```

```
UPDATE qgep_od.wastewater_structure
set remark = regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')
WHERE remark ~ E'[\\r\\n]';
```

## Duplicate vertices

```
Select obj_id 
FROM qgep_od.reach
WHERE ST_NPoints(geom) <> ST_NPoints(ST_RemoveRepeatedPoints(geom));
```

```
UPDATE qgep_od.reach
SET progression_geometry = ST_RemoveRepeatedPoints(progression_geometry)
WHERE ST_NPoints(geom) <> ST_NPoints(ST_RemoveRepeatedPoints(geom));
```

Remaining duplicate vertices to be corrected manually

```
select obj_id, st_astext(progression_geometry)
from qgep_od.reach
WHERE ST_NPoints(progression_geometry) <> ST_NPoints(ST_RemoveRepeatedPoints(st_force2D(progression_geometry)));
```

TODO : Add other steps as well.