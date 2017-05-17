This repository contains scripts and procedures used to map from raw health data files into a staging table and then into the OMOP CDM tables. The mapping from the raw data files/tables into the staging table will do the conversion into the generic staging format that will allow the database procedures to load into OMOP_v5 dataset.

#### Scripts to create the tables needed for the etl staging and to add the audit capabilities for the OMOP CDM

**create_etl_tables.sql** - script to create the etl staging tables and procedures in the etl schema.

**create_new_omop_cdm_with_audit_ddl.sql** -- creates the OMOP CDM schema from scratch. adds the audit columns to the CDM tables.

**update_existing_cdm_with_audit_ddl.sql** -- script to update an existing CDM v5 with the audit tables. Adds new columns used for auditing to the existing tables.

#### Scripts to load the data from the raw data file into the etl.stage* tables

**default_stage_insert.sql** - an empty insert procedure for adding data to the etl.staging tables

**example_stage_insert_mimic3.sql** - an example of the procedure to add mimic3 data to etl.staging tables

#### Scripts to create the function to load from etl.stage to the omop_v5 tables:

**generic_create_all_conditions.sql** - script to populate the omop_v5.condition_occurrence table from the etl.staging tables.

**generic_create_all_procedures.sql** - script to populate the omop_v5.procedure_occurrence table from the etl.staging tables.

**generic_create_caresites.sql** - script to populate the omop_v5.care_site table from the etl.staging tables.

**generic_create_deaths.sql** - script to populate the omop_v5.death table from the etl.staging tables.

**generic_create_locations.sql** - script to populate the omop_v5.location table from the etl.staging tables.

**generic_create_measurements.sql** - script to populate the omop_v5.measurement table from the etl.staging tables.

**generic_create_person.sql** - script to populate the omop_v5.person table from the etl.staging tables.

**generic_create_providers.sql** - script to populate the omop_v5.provider table from the etl.staging tables.

**generic_create_rx.sql** - script to populate the omop_v5.drug_exposure table from the etl.staging tables.

**generic_create_visits.sql** - script to populate the omop_v5.visit_occurrence table from the etl.staging tables.

#### Scripts to QA the load from the etl tables into the omop_v5 tables:

**qa_condition_load.sql** - script to QA the load from the etl.stage_condition table.

**qa_lab_load.sql** - script to QA the load of from the etl.stage.lab table.

**qa_procedure_load.sql** - script to QA the load from the etl.stage_procedure table.

**qa_rx_load.sql** - script to QA the load from the etl.stage_rx tables.

#### Helper script to create functions in the database:

**run_all_create_procedures.sh** - script to create the generic_create* procedures.

**run_all_create_qa_procedures.sh** - script to create the qa_* procedures.

#### Helper scripts to run the omop_v5 load and qa functions in the database

**run_omop_load.sql** - script to run the generic_create* procedures

**run_qa.sql** - script to run the QA* procedures

#### Scripts to clean up the load after QA
 
**analyze_QA_output.sql** - script containing queries to look at the statistics on matching between concepts and source codes.  Data should be reviewed prior to running delete script.
 
**deleted_loaded_entries.sql** - script to delete unmatched concepts from the "main" tables when they matched to concepts in other domains.  This prevents duplication of matched vs unmatched concepts.  For example, a code may match from the stage_condition table to an observation concept, but not match to a condition concept.  In this case we would want the entry in the observation table, but not the unmatched concept ( source_concept_id = 0 ) in the condition table.  The only source_concept_id = 0 entries we want to keep are the ones that do not match to any concepts.