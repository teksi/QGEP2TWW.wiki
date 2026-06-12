# Converting VSA DSS file from 2015 to 2020.1

## Convert from German to French

You can also create a french version of the data using the `languageconversion = true` option (page 11 of the CHECKVSA documentation).

<img width="774" alt="grafik" src="https://github.com/user-attachments/assets/0c2a3063-6a21-46b8-b4fe-f6b473a74233" />

With this, you will receive a french version of the VSA-SDEE(-Mini), and you can upload this translation a second time to receive the log files in French.

The file to upload is `lconvfr\qgep-export_DSS_2015_LV95.xtf`

## Garbage in, garbage out

Before, you try converting your data to 2020.1, make sure to run at least one check to look at what INTERLIS Errors you could have on your data.

<img width="774" height="162" alt="image" src="https://github.com/user-attachments/assets/a5ea129b-4b93-42fb-9d41-7a175a4b9c0e" />

There could be many iterations of the same errors, a simple way to look at these is to open the csv file in Excel or and filter through the error numbers. Two digits errors in the `_fp_err.csv` are **INTERLIS errors that you should aim to fix quickly**.

<img width="1920" alt="grafik" src="https://github.com/user-attachments/assets/d85bedd5-c87e-4cd4-a654-761dd6bfd3f5" />

Make sure to script as much as possible the alteration you do so you don't start everything by hand when you do the "real" migration.

To go through the errors, a **specific plugin called [QGIS XTF log checker](https://plugins.qgis.org/plugins/xtflog_checker/)** is available on the QGIS store,

<img width="1286" alt="image" src="https://github.com/user-attachments/assets/521184ff-f90b-45a6-a9e0-9dcb8be76fba" />

 see here ([on how to use it](https://github.com/GeoWerkstatt/qgis-xtf-log-checker?tab=readme-ov-file#how-to-use)). It allows you to quickly filter thru the erros as they are displayed at the coordinate of the related object.

![QGIS XTF Log Checker plugin](https://github.com/geowerkstatt/qgis-xtf-log-checker/blob/main/screenshots/xtflogchecker_igcheck_errors.png)

The constraints are defined here:
- https://vsa.ch/models/2020_1/VSADSSMINI_CHECK_A_2020_1_2_d_LV95-20231018.ili
- https://vsa.ch/models/2020_1/VSADSSMINI_CHECK_FP_2020_1_2_d_LV95-20260109.ili
- https://vsa.ch/models/2020_1/VSADSSMINI_CHECK_T_2020_1_2_d_LV95-20231018.ili

## Let's convert

When you feel ready, or simply bold enough, just add `_convert2020_1.xtf` to the end of your export file and push it to the translation engine.

After a few minutes (mainly depending on how big your dataset is), you should get an email from `rics@infogrips.ch` with a dowload link containing :

<img width="648" height="138" alt="image" src="https://github.com/user-attachments/assets/7baf7eeb-8e97-4a97-8c71-7c372b7539b0" />

> [!IMPORTANT]
> When pushing your exported `qgep_export.xtf` file for conversion, make sure you use the right postfix :
>
> e.g. `qgep_export_convert2020_1.xtf`
>
> where `_convert2020_1.xtf` means that you will do a conversion.
> Otherwise a simple check will be performed

TODO : Include slide content from Atelier National Chaux-de-fonds: https://www.teksi.ch/wp-content/uploads/A_Workshop_Migration-final.pdf

DONE: Document XTF log checker
