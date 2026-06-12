# QGEP INTERLIS Export

[Here you can find the QGEP INTERLIS Export / Import Documentation]
(https://github.com/QGEP/docs/blob/master/en/admin-guide/interlis-io/index.rst](https://qgep.github.io/docs/fr/admin-guide/interlis-io/index.html). It gives you a basic overview of the functionality and the logs generated during the process.

Depending on your situation and status of your data set, you will first have to invest some time and prepare your data first - see the next chapter for details.

# Making QGEP Export Ready

This is the hardest / most complex step! Courage!

> [!Note]
> If necessary, drop symbology triggers to avoid high computation time when dealing with mass edits

```sql
SELECT qgep_sys.drop_symbology_triggers() ;
```

## Check for QGEP original datamodel changes
If you changed some parameters of the original model, you can get errors at the export.
* Length of the text / string attributes > restore to the original length

You can use PUM for that: [Detect QGEP changes](https://github.com/teksi/QGEP2TWW/wiki/Dealing-with-customizations#detects-changes-with-pum-library)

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

## Making organisations concordant with VSA organisations

Naming of organisations can be adapted to better match VSA organisations.

If necessary obj_id can also be modified but it requires an adaptation in the current constraints :

```sql
ALTER TABLE IF EXISTS qgep_od.txt_symbol DROP CONSTRAINT rel_txt_symbol_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.txt_symbol DROP CONSTRAINT rel_txt_symbol_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.mutation DROP CONSTRAINT rel_od_mutation_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.mutation DROP CONSTRAINT rel_od_mutation_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.aquifier DROP CONSTRAINT rel_od_aquifier_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.aquifier DROP CONSTRAINT rel_od_aquifier_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.surface_water_bodies DROP CONSTRAINT rel_od_surface_water_bodies_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.surface_water_bodies DROP CONSTRAINT rel_od_surface_water_bodies_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.water_course_segment DROP CONSTRAINT rel_od_water_course_segment_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.water_course_segment DROP CONSTRAINT rel_od_water_course_segment_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.water_catchment DROP CONSTRAINT rel_od_water_catchment_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.water_catchment DROP CONSTRAINT rel_od_water_catchment_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.river_bank DROP CONSTRAINT rel_od_river_bank_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.river_bank DROP CONSTRAINT rel_od_river_bank_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.river_bed DROP CONSTRAINT rel_od_river_bed_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.river_bed DROP CONSTRAINT rel_od_river_bed_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.sector_water_body DROP CONSTRAINT rel_od_sector_water_body_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.sector_water_body DROP CONSTRAINT rel_od_sector_water_body_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.organisation DROP CONSTRAINT rel_od_organisation_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.organisation DROP CONSTRAINT rel_od_organisation_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.wastewater_structure DROP CONSTRAINT rel_od_wastewater_structure_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.wastewater_structure DROP CONSTRAINT rel_od_wastewater_structure_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.maintenance_event DROP CONSTRAINT rel_od_maintenance_event_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.maintenance_event DROP CONSTRAINT rel_od_maintenance_event_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.zone DROP CONSTRAINT rel_od_zone_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.zone DROP CONSTRAINT rel_od_zone_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.pipe_profile DROP CONSTRAINT rel_od_pipe_profile_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.pipe_profile DROP CONSTRAINT rel_od_pipe_profile_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.wwtp_energy_use DROP CONSTRAINT rel_od_wwtp_energy_use_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.wwtp_energy_use DROP CONSTRAINT rel_od_wwtp_energy_use_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.waste_water_treatment DROP CONSTRAINT rel_od_waste_water_treatment_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.waste_water_treatment DROP CONSTRAINT rel_od_waste_water_treatment_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.sludge_treatment DROP CONSTRAINT rel_od_sludge_treatment_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.sludge_treatment DROP CONSTRAINT rel_od_sludge_treatment_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.control_center DROP CONSTRAINT rel_od_control_center_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.control_center DROP CONSTRAINT rel_od_control_center_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.water_control_structure DROP CONSTRAINT rel_od_water_control_structure_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.water_control_structure DROP CONSTRAINT rel_od_water_control_structure_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.fish_pass DROP CONSTRAINT rel_od_fish_pass_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.fish_pass DROP CONSTRAINT rel_od_fish_pass_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.bathing_area DROP CONSTRAINT rel_od_bathing_area_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.bathing_area DROP CONSTRAINT rel_od_bathing_area_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.hydr_geometry DROP CONSTRAINT rel_od_hydr_geometry_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.hydr_geometry DROP CONSTRAINT rel_od_hydr_geometry_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.wastewater_networkelement DROP CONSTRAINT rel_od_wastewater_networkelement_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.wastewater_networkelement DROP CONSTRAINT rel_od_wastewater_networkelement_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.reach_point DROP CONSTRAINT rel_od_reach_point_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.reach_point DROP CONSTRAINT rel_od_reach_point_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.profile_geometry DROP CONSTRAINT rel_od_profile_geometry_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.profile_geometry DROP CONSTRAINT rel_od_profile_geometry_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.hydr_geom_relation DROP CONSTRAINT rel_od_hydr_geom_relation_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.hydr_geom_relation DROP CONSTRAINT rel_od_hydr_geom_relation_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.mechanical_pretreatment DROP CONSTRAINT rel_od_mechanical_pretreatment_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.mechanical_pretreatment DROP CONSTRAINT rel_od_mechanical_pretreatment_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.retention_body DROP CONSTRAINT rel_od_retention_body_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.retention_body DROP CONSTRAINT rel_od_retention_body_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.overflow_char DROP CONSTRAINT rel_od_overflow_char_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.overflow_char DROP CONSTRAINT rel_od_overflow_char_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.hq_relation DROP CONSTRAINT rel_od_hq_relation_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.hq_relation DROP CONSTRAINT rel_od_hq_relation_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.structure_part DROP CONSTRAINT rel_od_structure_part_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.structure_part DROP CONSTRAINT rel_od_structure_part_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.connection_object DROP CONSTRAINT rel_od_connection_object_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.connection_object DROP CONSTRAINT rel_od_connection_object_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.hazard_source DROP CONSTRAINT rel_od_hazard_source_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.hazard_source DROP CONSTRAINT rel_od_hazard_source_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.accident DROP CONSTRAINT rel_od_accident_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.accident DROP CONSTRAINT rel_od_accident_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.substance DROP CONSTRAINT rel_od_substance_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.substance DROP CONSTRAINT rel_od_substance_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.catchment_area DROP CONSTRAINT rel_od_catchment_area_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.catchment_area DROP CONSTRAINT rel_od_catchment_area_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.surface_runoff_parameters DROP CONSTRAINT rel_od_surface_runoff_parameters_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.surface_runoff_parameters DROP CONSTRAINT rel_od_surface_runoff_parameters_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.measuring_point DROP CONSTRAINT rel_od_measuring_point_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.measuring_point DROP CONSTRAINT rel_od_measuring_point_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.measuring_device DROP CONSTRAINT rel_od_measuring_device_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.measuring_device DROP CONSTRAINT rel_od_measuring_device_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.measurement_series DROP CONSTRAINT rel_od_measurement_series_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.measurement_series DROP CONSTRAINT rel_od_measurement_series_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.measurement_result DROP CONSTRAINT rel_od_measurement_result_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.measurement_result DROP CONSTRAINT rel_od_measurement_result_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.overflow DROP CONSTRAINT rel_od_overflow_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.overflow DROP CONSTRAINT rel_od_overflow_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.throttle_shut_off_unit DROP CONSTRAINT rel_od_throttle_shut_off_unit_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.throttle_shut_off_unit DROP CONSTRAINT rel_od_throttle_shut_off_unit_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.hydraulic_char_data DROP CONSTRAINT rel_od_hydraulic_char_data_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.hydraulic_char_data DROP CONSTRAINT rel_od_hydraulic_char_data_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.wastewater_structure_symbol DROP CONSTRAINT rel_od_wastewater_structure_symbol_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.wastewater_structure_symbol DROP CONSTRAINT rel_od_wastewater_structure_symbol_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.damage DROP CONSTRAINT IF EXISTS rel_od_damage_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.damage DROP CONSTRAINT IF EXISTS rel_od_damage_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.data_media DROP CONSTRAINT IF EXISTS rel_od_data_media_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.data_media DROP CONSTRAINT IF EXISTS rel_od_data_media_fk_dataprovider;
ALTER TABLE IF EXISTS qgep_od.file DROP CONSTRAINT IF EXISTS rel_od_file_fk_dataowner;
ALTER TABLE IF EXISTS qgep_od.file DROP CONSTRAINT IF EXISTS rel_od_file_fk_dataprovider;
```
AND 

```sql
ALTER TABLE qgep_od.txt_symbol ADD CONSTRAINT rel_txt_symbol_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.txt_symbol ADD CONSTRAINT rel_txt_symbol_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.mutation ADD CONSTRAINT rel_od_mutation_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.mutation ADD CONSTRAINT rel_od_mutation_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.aquifier ADD CONSTRAINT rel_od_aquifier_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.aquifier ADD CONSTRAINT rel_od_aquifier_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.surface_water_bodies ADD CONSTRAINT rel_od_surface_water_bodies_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.surface_water_bodies ADD CONSTRAINT rel_od_surface_water_bodies_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.water_course_segment ADD CONSTRAINT rel_od_water_course_segment_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.water_course_segment ADD CONSTRAINT rel_od_water_course_segment_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.water_catchment ADD CONSTRAINT rel_od_water_catchment_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.water_catchment ADD CONSTRAINT rel_od_water_catchment_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.river_bank ADD CONSTRAINT rel_od_river_bank_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.river_bank ADD CONSTRAINT rel_od_river_bank_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.river_bed ADD CONSTRAINT rel_od_river_bed_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.river_bed ADD CONSTRAINT rel_od_river_bed_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.sector_water_body ADD CONSTRAINT rel_od_sector_water_body_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.sector_water_body ADD CONSTRAINT rel_od_sector_water_body_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.organisation ADD CONSTRAINT rel_od_organisation_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.organisation ADD CONSTRAINT rel_od_organisation_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wastewater_structure ADD CONSTRAINT rel_od_wastewater_structure_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wastewater_structure ADD CONSTRAINT rel_od_wastewater_structure_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.maintenance_event ADD CONSTRAINT rel_od_maintenance_event_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.maintenance_event ADD CONSTRAINT rel_od_maintenance_event_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.zone ADD CONSTRAINT rel_od_zone_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.zone ADD CONSTRAINT rel_od_zone_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.pipe_profile ADD CONSTRAINT rel_od_pipe_profile_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.pipe_profile ADD CONSTRAINT rel_od_pipe_profile_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wwtp_energy_use ADD CONSTRAINT rel_od_wwtp_energy_use_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wwtp_energy_use ADD CONSTRAINT rel_od_wwtp_energy_use_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.waste_water_treatment ADD CONSTRAINT rel_od_waste_water_treatment_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.waste_water_treatment ADD CONSTRAINT rel_od_waste_water_treatment_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.sludge_treatment ADD CONSTRAINT rel_od_sludge_treatment_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.sludge_treatment ADD CONSTRAINT rel_od_sludge_treatment_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.control_center ADD CONSTRAINT rel_od_control_center_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.control_center ADD CONSTRAINT rel_od_control_center_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.water_control_structure ADD CONSTRAINT rel_od_water_control_structure_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.water_control_structure ADD CONSTRAINT rel_od_water_control_structure_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.fish_pass ADD CONSTRAINT rel_od_fish_pass_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.fish_pass ADD CONSTRAINT rel_od_fish_pass_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.bathing_area ADD CONSTRAINT rel_od_bathing_area_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.bathing_area ADD CONSTRAINT rel_od_bathing_area_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hydr_geometry ADD CONSTRAINT rel_od_hydr_geometry_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hydr_geometry ADD CONSTRAINT rel_od_hydr_geometry_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wastewater_networkelement ADD CONSTRAINT rel_od_wastewater_networkelement_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wastewater_networkelement ADD CONSTRAINT rel_od_wastewater_networkelement_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.reach_point ADD CONSTRAINT rel_od_reach_point_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.reach_point ADD CONSTRAINT rel_od_reach_point_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.profile_geometry ADD CONSTRAINT rel_od_profile_geometry_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.profile_geometry ADD CONSTRAINT rel_od_profile_geometry_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hydr_geom_relation ADD CONSTRAINT rel_od_hydr_geom_relation_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hydr_geom_relation ADD CONSTRAINT rel_od_hydr_geom_relation_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.mechanical_pretreatment ADD CONSTRAINT rel_od_mechanical_pretreatment_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.mechanical_pretreatment ADD CONSTRAINT rel_od_mechanical_pretreatment_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.retention_body ADD CONSTRAINT rel_od_retention_body_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.retention_body ADD CONSTRAINT rel_od_retention_body_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.overflow_char ADD CONSTRAINT rel_od_overflow_char_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.overflow_char ADD CONSTRAINT rel_od_overflow_char_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hq_relation ADD CONSTRAINT rel_od_hq_relation_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hq_relation ADD CONSTRAINT rel_od_hq_relation_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.structure_part ADD CONSTRAINT rel_od_structure_part_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.structure_part ADD CONSTRAINT rel_od_structure_part_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.connection_object ADD CONSTRAINT rel_od_connection_object_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.connection_object ADD CONSTRAINT rel_od_connection_object_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hazard_source ADD CONSTRAINT rel_od_hazard_source_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hazard_source ADD CONSTRAINT rel_od_hazard_source_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.accident ADD CONSTRAINT rel_od_accident_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.accident ADD CONSTRAINT rel_od_accident_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.substance ADD CONSTRAINT rel_od_substance_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.substance ADD CONSTRAINT rel_od_substance_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.catchment_area ADD CONSTRAINT rel_od_catchment_area_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.catchment_area ADD CONSTRAINT rel_od_catchment_area_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.surface_runoff_parameters ADD CONSTRAINT rel_od_surface_runoff_parameters_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.surface_runoff_parameters ADD CONSTRAINT rel_od_surface_runoff_parameters_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measuring_point ADD CONSTRAINT rel_od_measuring_point_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measuring_point ADD CONSTRAINT rel_od_measuring_point_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measuring_device ADD CONSTRAINT rel_od_measuring_device_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measuring_device ADD CONSTRAINT rel_od_measuring_device_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measurement_series ADD CONSTRAINT rel_od_measurement_series_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measurement_series ADD CONSTRAINT rel_od_measurement_series_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measurement_result ADD CONSTRAINT rel_od_measurement_result_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.measurement_result ADD CONSTRAINT rel_od_measurement_result_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.overflow ADD CONSTRAINT rel_od_overflow_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.overflow ADD CONSTRAINT rel_od_overflow_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.throttle_shut_off_unit ADD CONSTRAINT rel_od_throttle_shut_off_unit_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.throttle_shut_off_unit ADD CONSTRAINT rel_od_throttle_shut_off_unit_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hydraulic_char_data ADD CONSTRAINT rel_od_hydraulic_char_data_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.hydraulic_char_data ADD CONSTRAINT rel_od_hydraulic_char_data_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wastewater_structure_symbol ADD CONSTRAINT rel_od_wastewater_structure_symbol_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.wastewater_structure_symbol ADD CONSTRAINT rel_od_wastewater_structure_symbol_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE SET NULL;
ALTER TABLE qgep_od.damage ADD CONSTRAINT rel_od_damage_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null;
ALTER TABLE qgep_od.damage ADD CONSTRAINT rel_od_damage_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null;
ALTER TABLE qgep_od.data_media ADD CONSTRAINT rel_od_data_media_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null;
ALTER TABLE qgep_od.data_media ADD CONSTRAINT rel_od_data_media_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null;
ALTER TABLE qgep_od.file ADD CONSTRAINT rel_od_file_fk_dataowner FOREIGN KEY (fk_dataowner) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null;
ALTER TABLE qgep_od.file ADD CONSTRAINT rel_od_file_fk_dataprovider FOREIGN KEY (fk_provider) REFERENCES qgep_od.organisation(obj_id) ON UPDATE CASCADE ON DELETE set null;
```

This was really practical on my side to create valid TID for INTERLIS export 👍 

```sql
UPDATE  qgep_od.organisation CASCADE
SET obj_id = 'ch176dc9OG000007'
WHERE obj_id = '7'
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

When you create an interlis export from QGIS, messages are loggued in QGIS. They count the number of entities missing `fk_owner`, `fk_dataowner`, `fk_provider` and `fk_operator`.

### Fk_operator
```sql

-- Operators
UPDATE qgep_od.connection_object
SET fk_operator = '00000000OG000000'
WHERE fk_operator IS NULL;

UPDATE qgep_od.measuring_point
SET fk_operator = '00000000OG000000'
WHERE fk_operator IS NULL;

UPDATE qgep_od.wastewater_structure
SET fk_operator = '00000000OG000000'
WHERE fk_operator IS NULL;

```
See an example of sql script to **generate** the queries for each table below.

### Check and fill missing foreign keys`fk_owner`

```sql
select obj_id, fk_owner 
from qgep_od.wastewater_structure 
where fk_owner is null;
```

Fill missing `fk_owner`

```sql
update qgep_od.wastewater_structure 
set fk_owner = 'XXXXXXXXXX'
where fk_owner is null;
```

### Check and fill missing `fk_dataowner`

```sql
select obj_id, fk_dataowner
from qgep_od.wastewater_structure 
where fk_owner is null;
```

Fill missing `fk_dataowner`

```sql
update qgep_od.wastewater_structure 
set fk_dataowner= 'XXXXXXXXXX'
where fk_dataowneris null;
```

### Check and fill missing `fk_provider`

```sql
select obj_id, fk_provider
from qgep_od.wastewater_structure 
where fk_provider is null;
```

Fill missing `fk_provider`

```sql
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
```sql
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

## Link cover to nearest wastewater_structure

**Use the tolerance adapted to your data**

```sql
SELECT
  c.obj_id AS cover_id,
  w_match.obj_id AS wastewater_structure_id,
  w_match.dist_m AS distance_m
FROM qgep_od.vw_cover c
LEFT JOIN LATERAL (
  SELECT
    w.obj_id,
    ST_Distance(c.situation_geometry, w.situation_geometry) AS dist_m
  FROM qgep_od.vw_qgep_wastewater_structure w
  WHERE ST_DWithin(c.situation_geometry, w.situation_geometry, 0.1)
  ORDER BY c.situation_geometry <-> w.situation_geometry
  LIMIT 1
) AS w_match ON TRUE
WHERE
  c.fk_wastewater_structure IS NULL
  AND w_match.obj_id IS NOT NULL
ORDER BY distance_m;
```

```sql
WITH matches AS (
  SELECT
    c.obj_id AS cover_id,
    w_match.obj_id AS ws_id
  FROM qgep_od.vw_cover c
  LEFT JOIN LATERAL (
    SELECT w.obj_id
    FROM qgep_od.vw_qgep_wastewater_structure w
    WHERE ST_DWithin(c.situation_geometry, w.situation_geometry, 0.1)
    ORDER BY c.situation_geometry <-> w.situation_geometry
    LIMIT 1
  ) AS w_match ON TRUE
  WHERE
    c.fk_wastewater_structure IS NULL
    AND w_match.obj_id IS NOT NULL
)
UPDATE qgep_od.vw_cover AS c
SET fk_wastewater_structure = m.ws_id
FROM matches AS m
WHERE c.obj_id = m.cover_id;
```

## Check `year_of_construction`

```sql
SELECT year_of_construction
FROM qgep_od.wastewater_structure
WHERE year_of_construction < 1800
OR year_of_construction > extract(year FROM now())
ORDER BY 1;
```

```sql
UPDATE qgep_od.wastewater_structure
SET year_of_construction = NULL
WHERE year_of_construction < 1800
OR year_of_construction > extract(year FROM now());
```

## Check `dimension1` and `dimension2`

```sql
SELECT dimension1
FROM qgep_od.manhole
WHERE dimension1 > 4000
ORDER BY 1;

SELECT dimension2
FROM qgep_od.manhole
WHERE dimension2 > 4000
ORDER BY 1;
```

```sql
UPDATE qgep_od.manhole
SET dimension1 = NULL
WHERE dimension1 > 4000;

UPDATE qgep_od.manhole
SET dimension2 = NULL
WHERE dimension2 > 4000;
```

## Remark with special caracters
Specificaly remark longer than 80 must be manually corrected
```sql
select remark, regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')
from qgep_od.wastewater_structure 
WHERE remark~ E'[\\r\\n]' and length(regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')) >80;

SELECT
  remark,
  regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')
FROM qgep_od.wastewater_networkelement
WHERE remark ~ E'[\\r\\n]';
```

```sql
UPDATE qgep_od.wastewater_structure
set remark = regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')
WHERE remark ~ E'[\\r\\n]';

UPDATE qgep_od.wastewater_networkelement
SET remark = regexp_replace(remark, E'[\\r\\n]+', '; ', 'g')
WHERE remark ~ E'[\\r\\n]';
```

## Duplicate vertices

```sql
UPDATE qgep_od.reach
SET progression_geometry = ST_RemoveRepeatedPoints(progression_geometry)
WHERE ST_NPoints(progression_geometry) <> ST_NPoints(ST_RemoveRepeatedPoints(progression_geometry));
```

Remaining duplicate vertices to be corrected manually

```sql
SELECT obj_id, ST_AsText(progression_geometry)
FROM qgep_od.reach
WHERE ST_NPoints(progression_geometry) <> ST_NPoints(ST_RemoveRepeatedPoints(ST_Force2D(progression_geometry)));
```

Or execute this query **with caution**, to clean geometries by removing XY duplicate vertices, keeping the one with valid altitude when one Z is null and the other isn't.

```sql
WITH candidates AS (
  SELECT r.obj_id
  FROM qgep_od.reach r
  CROSS JOIN LATERAL (
    SELECT
      ST_X(ST_PointN(ST_CurveToLine(r.progression_geometry), i)) AS x,
      ST_Y(ST_PointN(ST_CurveToLine(r.progression_geometry), i)) AS y
    FROM generate_series(1, ST_NPoints(ST_CurveToLine(r.progression_geometry))) AS i
  ) p
  GROUP BY r.obj_id
  HAVING COUNT(*) <> COUNT(DISTINCT (x, y))
),
cleaned AS (
  WITH pts AS (
    SELECT
      r.obj_id,
      i,
      ST_PointN(ST_CurveToLine(r.progression_geometry), i) AS pt,
      ROW_NUMBER() OVER (
        PARTITION BY r.obj_id,
                     ST_X(ST_PointN(ST_CurveToLine(r.progression_geometry), i)),
                     ST_Y(ST_PointN(ST_CurveToLine(r.progression_geometry), i))
        ORDER BY
          CASE
            WHEN ST_Z(ST_PointN(ST_CurveToLine(r.progression_geometry), i)) IS NULL
              OR ST_Z(ST_PointN(ST_CurveToLine(r.progression_geometry), i)) = 0
            THEN 1 ELSE 0
          END,
          ST_Z(ST_PointN(ST_CurveToLine(r.progression_geometry), i)) DESC NULLS LAST,
          i
      ) AS keep_rank
    FROM qgep_od.reach r
    JOIN candidates c ON c.obj_id = r.obj_id
    CROSS JOIN LATERAL generate_series(
      1, ST_NPoints(ST_CurveToLine(r.progression_geometry))
    ) AS i
  )
  SELECT
    obj_id,
    ST_SetSRID(
      ST_ForceCurve(
        ST_LineToCurve(
          ST_MakeLine(pt ORDER BY i)
        )
      ),
      (SELECT ST_SRID(progression_geometry)
       FROM qgep_od.reach
       WHERE obj_id = pts.obj_id
       LIMIT 1)
    ) AS newgeom
  FROM pts
  WHERE keep_rank = 1
  GROUP BY obj_id
)
UPDATE qgep_od.reach r
SET progression_geometry = c.newgeom
FROM cleaned c
WHERE r.obj_id = c.obj_id;
```

## Delete reach points not used in reach

```sql
DELETE
FROM qgep_od.reach_point rp
WHERE NOT EXISTS (
    SELECT 1
    FROM qgep_od.vw_qgep_reach r
    WHERE r.rp_to_obj_id = rp.obj_id
       OR r.rp_from_obj_id = rp.obj_id
);
```


TODO : Add other steps as well.
