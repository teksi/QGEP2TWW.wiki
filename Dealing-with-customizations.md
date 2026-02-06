# Dealing with customizations

## Migrate identifier

Must be applied to all table with an identifier
```
update tww.wastewater_structure as tww set tww.identifier=qgep.identifier from qgep.wastewater_structure where tww.identifier = qgep.identifier

```


## Detect custom columns

Detect custom columns and generate a migration queries (create and fill custom columns) (Work in progress)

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