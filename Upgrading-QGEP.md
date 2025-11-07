# Upgrading QGEP

> [!NOTE]  
> As QGEP uses pum <= 0.1.10, pirogue 1.4.1 and psycopg2 and 
> TWW uses pum >= 1.1.14, pirogue 3.0.0, psycopg (3.x)
> It can be smart to concentrate the efforts on upgrading all QGEP databases
> before trying to migrate and install TWW

QGIS side, a specific profile can be set for QGEP and one for TWW. Installing specific python libraries will still be mandatory. 

<img width="520" height="167" alt="image" src="https://github.com/user-attachments/assets/81fa6165-961c-422f-a9d4-1047da96a1fa" />

## Create a copy of your production database

```sql
CREATE DATABASE qgep_pully_migration
TEMPLATE qgep;
```

## Drop all views and custom extensions locking primary tables (qgep_od)

> [!WARNING]
> Make sure you switch to the copy of your actual database before running SQL commands

```sql
DROP SCHEMA IF EXISTS qgep_sigip CASCADE;
DROP SCHEMA IF EXISTS qgep_swmm CASCADE;
```

## Upgrade QGEP to latest available version for datamodel and plugin

Edit the pg_service.conf to make the newly created database available.

It can be done using duplicate 

In a new QGIS profile

install `QGEP` plugin. ev. `PG service parser` and `QGIS Model Baker`

In QGEP settings activate `admin mode`.

In the osgeo4w shell / if you tried TMMT and TWW before

```shell
pip uninstall pirogue
pip uninstall pum
```



Then you can start QGIS and the datamodel tool from the QGEP plugin and install dependencies

<img width="502" height="611" alt="image" src="https://github.com/user-attachments/assets/669f80db-1457-455b-870b-5a8ecd9b7a1c" />

A QGIS restart is needed

Or you can do it manually 

```shell
pip install SQLalchemy
pip install geoalchemy2
pip install pum==0.10.0
pip install pirogue==1.4.1
```

Then you should be ready to make the upgrade through QGEP datamodel tool.

<img width="502" height="568" alt="image" src="https://github.com/user-attachments/assets/44603a0b-2b4d-40bb-a132-6df274ef92d4" />

