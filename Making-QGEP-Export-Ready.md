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


