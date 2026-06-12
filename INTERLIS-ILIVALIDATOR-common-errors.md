- [x] Error: line 709: DSS_2020_1_LV95.Siedlungsentwaesserung.Normschacht: tid 1404b: value <1404b> is not a valid OID
    
Fix identifier to a standard and valid OID (16 char)

- [x] Error: line 553: DSS_2020_1_LV95.Siedlungsentwaesserung.Normschacht: tid ch176dc9WN022304: OID ch176dc9WN022304 of object DSS_2020_1_LV95.Siedlungsentwaesserung.Normschacht already exists in DSS_2020_1_LV95.Siedlungsentwaesserung.Abwasserknoten.

You seem to have two wastewater_nodes with the same OID ch176dc9WN022304

- [x] Error: line 746: DSS_2020_1_LV95.Siedlungsentwaesserung.Spezialbauwerk: tid ch176dc9WN022302: OID ch176dc9WN022302 of object DSS_2020_1_LV95.Siedlungsentwaesserung.Spezialbauwerk already exists in DSS_2020_1_LV95.Siedlungsentwaesserung.Abwasserknoten.

You seem to have two wastewater_nodes with the same OID ch176dc9WN022302 

- [x] Error: line 1841: DSS_2020_1_LV95.Siedlungsentwaesserung.Deckel: tid ch176dc9CO018394: DatenherrRef should associate 1 to 1 target objects (instead of 0)

Fill in Attribute Deckel.Datenherr already in QGEP. You can use an UPDATE query to copy it from the corresponding Wastewater_structure, as structure_parts usually have the same Datenherr (Dataowner)

- [x] Error: line 1841: DSS_2020_1_LV95.Siedlungsentwaesserung.Deckel: tid ch176dc9CO018394: DatenlieferantRef should associate 1 to 1 target objects (instead of 0)

Fill in Attribute Deckel.Datenlieferant already in QGEP. You can use an UPDATE query to copy it from the corresponding Wastewater_structure, as structure_parts usually have the same Datenlieferant (Provider)

- [x] Error: line 1656: DSS_2020_1_LV95.Siedlungsentwaesserung.Deckel: tid ch176dc9CO022162: wrong class DSS_2020_1_LV95.Siedlungsentwaesserung.Abwasserknoten of target object ch176dc9WN022302 for role DSS_2020_1_LV95.Siedlungsentwaesserung.BauwerksTeil_AbwasserbauwerkAssoc.AbwasserbauwerkRef.

Deckel.AbwasserbauwerkRef was linked to a wastewater_node instead of a wastewater_structure.

- [x] Error: line 563148: DSS_2020_1_LV95.Siedlungsentwaesserung.ARABauwerk: tid ch2003p6WS018769: AbwasserreinigungsanlageRef should associate 1 to 1 target objects (instead of 0)

UML Diagramm VSA-DSS 2015:

<img width="458" height="577" alt="grafik" src="https://github.com/user-attachments/assets/96dcc3f4-ac4b-49a1-8b82-3e619f093c1e" />

In 2015 ``Abwasserreinigungsanlage`` (english waste_water_treatment_plant) has been a subclass of ``Organisation``. ``ARABauwerk ``did not have a reference to ``Abwasserreinigungsanlage``.


UML Diagramm VSA-DSS 2020.1 .

<img width="498" height="403" alt="grafik" src="https://github.com/user-attachments/assets/ee42baed-07fb-4161-827b-279dac20f3c4" />

In Release 2020, ``ARABauwerk`` has to be linked to ``Abwasserreinigungsanlage`` (``AbwasserreinigungsanlageRef`` is missing). In the Transformation 2015-> 2020 / 2020.1 this relation is not created automatically.

So you have to do two things:

a) Create ``Abwasserreinigungsanlage`` also in QGEP (as a subclass of ``Organisation``) - best only as a minimal dataset with Identifier and Obj_ID
b) Add the attribute ``ARABauwerk.AbwasserbauwerkRef`` manually into the converted xtf - class ARABauwerk

<AbwasserbauwerkRef REF="ch080qwzTP000007"></AbwasserbauwerkRef>

Alternative: 

a) Create ``Abwasserreinigungsanlage`` in TWW
b) Add the attribute ``ARABauwerk.AbwasserbauwerkRef`` manually into the converted xtf - class ARABauwerk
d) Import the xtf into TWW

Hint: 

If you do not want to Add the attribute ``ARABauwerk.AbwasserbauwerkRef`` manually into the converted xtf - class ARABauwerk several times - seperate the ARABauwerk datasets into a seperate xtf so you can import this part separately from the other data.