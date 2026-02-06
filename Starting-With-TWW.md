## Follow the backend installation steps

### QGIS via osgeo4w

### upgrade Python packages

`pip install --upgrade psycopg pydantic sqlalchemy geoalchemy2 networkx`

### PostgreSQL : https://www.enterprisedb.com/downloads/postgres-postgresql-downloads
<img width="415" height="325" alt="image" src="https://github.com/user-attachments/assets/881d683c-ecee-4012-9046-ef7a68daef88" />

### PostGIS
<img width="415" height="325" alt="image" src="https://github.com/user-attachments/assets/834ca2b5-4192-4ab4-bcb9-96570d48f485" />
<img width="458" height="316" alt="image" src="https://github.com/user-attachments/assets/5f6ee618-c075-447e-8e25-7d57af9befaa" />
<img width="461" height="316" alt="image" src="https://github.com/user-attachments/assets/292e4adf-b968-4dd0-9a5f-42813c9f259e" />

### JAVA
https://javadl.oracle.com/webapps/download/AutoDL?BundleId=245058_d3c52aa6bfa54d3ca74e617f18309292


## Search for TMMT plugin 
Search `teksi` in the QGIS plugin manager

## Database

* Create a new database or duplicate an existing one
### Install TWW
<img width="824" height="538" alt="image" src="https://github.com/user-attachments/assets/f59200b1-7e98-4dad-ab81-0ab05bf40c69" />

### Install Project

<img width="554" height="143" alt="image" src="https://github.com/user-attachments/assets/09dc1844-12a6-43a8-bd0e-e63b614421f5" />

### Install plugin
Copy to directory
Then from QGIS plugin manager, install from Zip
<img width="633" height="482" alt="image" src="https://github.com/user-attachments/assets/a8947ab8-3a28-453a-91ec-61d5d341e305" />

Note: 
the name oqtopus.plugin.zip is maybe confusing, an issue has been raised here :
https://github.com/opengisch/oqtopus/issues/126


Note:
wastewater plugin requires networkx as qgep did, if it is not installed, the error message will pop up

<img width="677" height="548" alt="image" src="https://github.com/user-attachments/assets/d21443b6-c7dd-4381-894c-99ec85621286" />

To fix it, launch 
`pip install --upgrade networkx`
in the osgeo4w shell

In the admin of the plugin, check admin mode
<img width="1119" height="400" alt="Capture d&#39;écran 2026-02-06 103231" src="https://github.com/user-attachments/assets/6a37d644-d8f3-4b49-bfc1-25d3e38d072a" />

<img width="1225" height="850" alt="Capture d&#39;écran 2026-02-06 103248" src="https://github.com/user-attachments/assets/fae13560-a2c4-4f38-812f-7b4861f307cc" />

Until you open a TWW project, the plugin toolbar will be inactive

<img width="280" height="130" alt="image" src="https://github.com/user-attachments/assets/e1645e61-ef64-479d-a763-1a72f0338bf2" />

When ready, open the QGIS wasterwater.qgs project and you should be ready to import data and start editing


 


