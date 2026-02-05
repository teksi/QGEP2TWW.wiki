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

## Check and fill missing `fk_owner`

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

## Check and fill missing `fk_dataowner`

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

## Check and fill missing `fk_provider`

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

TODO : Add other steps as well.