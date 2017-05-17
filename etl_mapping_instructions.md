Mapping from data files into OMOP CDM using the ETL.Stage schema and
procedures

-   Create omop database and load vocabulary.  

    -   This can use the default OMOP database creation and vocabulary
        load ( and then run the
        update\_exisiting\_cdm\_with\_audit\_ddl.sql ),

    -   Or you can use my "create\_new\_omop\_cdm+with\_audit\_ddl.sql"
        ad then load the vocabulary tables using the default OMOP data
        and load script.

    -   The vocabularies are available from the ohdsi Athena website (
        <http://www.ohdsi.org/web/athena/> ). Note that some of the
        vocabularies require licenses.

-   Create ETL tables using the "create\_etl\_tables.sql" script.  

-   Load the source data files to the etl.stage\* tables.  

    -   The easiest way to do this for me has been to load the source
        data files into a new schema in the database in their
        original format.

    -   Map from the source tables to the etl.stage\* tables.  There are
        two scripts in the codes for this.  One is the
        "default\_stage\_insert.sql", which is just an empty insert
        statement for each of the tables.  

    -   The other is the insert script for the mimic
        conversion, "example\_stage\_insert\_mimic.sql".  This should
        give an example of the fields to include and where they go.
         Some tables are mandatory due to constraints in the system.

-   Mapping the source tables to the ETL tables:

    -   NOTE: the various code\_source\_type fields may be left null,
        but this may cause unwanted mappings. The process is more
        accurate if the coding systems used are known or can
        be determined.

    -   Etl.stage\_person. This table is used to create the individual
        patient records for the dataset. This should be unique patients.

        -   person\_source\_value = this is the patient\_id or other
            unique identifier for the patient.  This is the value that
            will link the patient with their records in the other files.

        -   Gender - map from the gender\_source\_value into single
            character genders ( 'M', 'F', 'A', 'U', 'O' or null )

        -   Dob/Dod ( date of birth/date of death ) - convert to
            date/timestamp format

        -   gender\_source\_value - the unconverted gender value as
            represented in the source data file ( 'Male', 'male', 'M',
            0 ).

        -   Ethnicity - ethnicity source value should be converted to (
            'Hispanic' or null )

        -   ethnicity\_source\_value = the unconverted ethnicity value
            as represented in the source data file.

        -   Race - race source value should be converted to one of the
            following values ( 'White', 'Black', 'Asian', 'American
            Indian or Alaska Native', 'Native Hawaiian or Other Pacific
            Islander', 'Other' or null )

        -   Address information fields ( address\_1, address\_2, city,
            state, zip, county )

        -   Location\_source\_value – this should be a unique value to
            represent the **address of the patient**. It is used to
            create an entry in the location table. This source value is
            used to link to the patient’s home address. It is
            a varchar(50) size field, so something like **substr(
            concat\_wc( ‘\_’, zip, address\_1, address\_2, city, state
            ), 1, 50 )** and then whenever you reference this address
            later in the code, this concatenated source value field is
            how it is linked. For the patient, this may be the only time
            it is used, but locations are also created for providers and
            care site locations.

        -   Provider\_source\_value – this is the link to the provider
            record created in the table. Usually NPI or
            some substr(concat\_wc…. ) created value that is used to
            link into the provider table.

        -   Care\_site\_source \_value – this is the link to the
            care\_site for the patient. It is probably not applicable in
            this table, but could be for a default provider/clinic.

    -   -   Etl.stage\_provider. This is used to create the individual
        providers in the dataset.

        -   provider\_source\_value – a unique identifier for
            the provider. Could be based on the NPI or name information.
            This should be a value that is accessible in the other
            tables ( such as visit or procedure or Rx ) as it is used to
            link that information to the correct provider. A varchar(50)
            column.

        -   provider\_name – varchar(50) column to hold provide name

        -   NPI – national provider identifier. A 10 digit number to
            identify health providers.

        -   DEA – the DEA registration number of a provider. Should be a
            alphanumeric value of 9 characters.

        -   specialty\_source\_value – Should be the omop concept\_code
            listed in the SNOMED Provider\_specialty domain.

        -   care\_site\_source\_value - the unique identifier for the
            care\_site

        -   location\_source\_value – the unique identifier for the
            location of the provider. **substr( concat\_wc( ‘\_’, zip,
            address\_1, address\_2, city, state ), 1, 50 )**

        -   gender – see etl.stage\_person

        -   year\_of\_birth – just the 4 digit year value of the
            provider’s DOB

        -   address\_1– see etl.stage\_person

        -   address\_2– see etl.stage\_person

        -   city– see etl.stage\_person

        -   state– see etl.stage\_person

        -   zip– see etl.stage\_person

        -   county– see etl.stage\_person

        -   gender\_source\_value– see etl.stage\_person

    -   etl.stage\_visit. This is used to create
        visit/encounter information. There could be multiple visits/day
        or everything could be combined into a single visit/day.
        Different data sources behave differently.

        -   visit\_source\_value – a unique value for the visit (
            visit\_id or concat\_ws(‘\_’, claim\_number, line\_number ),
            or something unique to the dataset. It will be used to link
            the visit to the condition/procedure/etc records.

        -   visit\_type – one of the following values ( ‘IP’, ‘OUT’,
            ‘ER’, ‘LONGTERM’ ) to describe the type of visit.
            IP=inpatient ( hospital ), OUT=outpatient( doctor visit or
            other ), ER= Emergency room/department, LONGTERM= longterm
            care( nursing home, etc ).

        -   visit\_source\_type\_value – source of the data. One of the
            following values ( ‘CLAIM’, ‘EHR’, ‘STUDY’ )

        -   visit\_start\_date,

        -   visit\_end\_date,

        -   total\_charge,

        -   total\_cost,

        -   total\_paid,

        -   paid\_by\_payer,

        -   paid\_by\_patient,

        -   paid\_patient\_copay,

        -   paid\_patient\_coinsurance,

        -   paid\_patient\_deductible,

        -   paid\_by\_primary,

        -   person\_source\_value – unique identifier for the patient

        -   provider\_source\_value – unique identifier for the provider

        -   care\_site\_source\_value – unique identifier for the
            care\_site

    -   etl.stage\_condition. Table used to create the
        diagnosis records. This table will also map other
        condition\_type records ( ICD9/10 code can be observations,
        procedures or measurements also ).

        -   condition\_code\_source\_type – the vocabulary id for the
            coding system used. Should be in the list ( ‘SNOMED’,
            ‘ICD10CM’, ‘ICD9CM’, ‘HCPCS’, ‘MedDRA’ )

        -   condition\_source\_value – the value of the code,
            without decimals. For example, 299.00 = diagnosis of autism
            and should be entered as ‘29900’, with a
            condition\_code\_source\_type = ‘ICD9CM’

        -   condition\_source\_type\_value – the source for the value of
            the code. This is an OMOP concept id that represents the
            type of data source ( claim, ehr,etc ) and the relative
            position of the diagnosis code ( primary diagnosis, 1^st^
            position, 2^nd^ position, etc ). The domain\_id = ‘Type
            Concept’, vocabulary\_id = ‘Condition Type’. For example,
            the condition type concept for the primary diagnosis would
            be 38000183 for an inpatient detail record. It would be
            45756835 for the first position of a claims record. Usually
            there are multiple sequential position records for a
            distinct visit/line. The Type concept\_ids are
            sequential also. See the mimic etl source for an example.

        -   start\_date,

        -   end\_date,

        -   stop\_reason – usually not populated

        -   visit\_source\_value – unique identifier for visit

        -   person\_source\_value – unique identifier for patient

        -   provider\_source\_value – unique identifier for provider

    -   etl.stage\_lab. Used to create records for labs and measurements

        -   measurement\_source\_type – the omop vocabulary\_id for the
            coding system used for the lab records ( ‘LOINC’, ‘ICD10CM’,
            ‘HCPCS’, ‘CPT4’, ‘ICD9CM’, ‘SNOMED’ )

        -   measurement\_source\_value – the value of the code.
            No decimal.

        -   measurement\_date – date and timestamp

        -   operator\_source\_value – ‘&lt;’, ‘=’ (default), etc should
            map to the concept table with domain id of ‘Meas Value
            Operator’

        -   unit\_source\_value – unit of measurement should map to the
            concept table with domain\_id of ‘Unit’

        -   value\_source\_value – original source value of measurement

        -   range\_low,

        -   range\_high,

        -   visit\_source\_value – unique identifier for visit

        -   person\_source\_value –unique identifier for patient

        -   provider\_source\_value – unique identifier for provider

    -   etl.stage\_procedure. Used to create procedure records.

        -   procedure\_code\_source\_type – omop vocabulary\_id for the
            type of coding system used ( ‘ICD10CM’, ‘HCPCS’, ‘CPT4’,
            ‘ICD9CM’, ICD9Proc’, ‘SNOMED’ )

        -   procedure\_source\_value – procedure code, without decimals.

        -   procedure\_source\_type\_value – see explanation fro the
            condition\_source\_type\_value, but the vocabulary\_id =
            ‘Procedure Type’

        -   code\_modifier – modifier to the code. Should be of
            concept\_class\_id like ‘%Modifier%’

        -   procedure\_date

        -   quantity

        -   stop\_reason

        -   total\_charge,

        -   total\_cost,

        -   total\_paid,

        -   paid\_by\_payer,

        -   paid\_by\_patient,

        -   paid\_patient\_copay,

        -   paid\_patient\_coinsurance,

        -   paid\_patient\_deductible,

        -   paid\_by\_primary,

        -   visit\_source\_value – unique identifier for visit

        -   person\_source\_value –unique identifier for patient

        -   provider\_source\_value – unique identifier for provider

    -   etl.stage\_rx. Used to create drug records.

        -   drug\_source\_type – coding system used ( ‘NDC’, ‘RxNorm’,
            ‘SNOMED’, ‘VA Product’, ‘HCPCS’, ‘CPT4’ )

        -   drug\_source\_value – code representing the drug

        -   drug\_start\_date,

        -   drug\_end\_date,

        -   stop\_reason,

        -   refills,

        -   quantity,

        -   days\_supply,

        -   dose\_unit\_source\_value – shoud be of domain\_id = ‘Unit’

        -   effective\_drug\_dose,

        -   total\_charge,

        -   total\_cost,

        -   total\_paid,

        -   paid\_by\_payer,

        -   paid\_by\_patient,

        -   paid\_patient\_copay,

        -   paid\_patient\_coinsurance,

        -   paid\_patient\_deductible,

        -   paid\_by\_primary,

        -   paid\_ingredient\_cost,

        -   pait\_dispensing\_fee,

        -   route\_source\_value – should be of domain\_id = ‘Route’

        -   visit\_source\_value – unique identifier for visit

        -   person\_source\_value –unique identifier for patient

        -   provider\_source\_value – unique identifier for provider

-   After the data is loaded into the staging tables, It is ready to
    call the functions to load into the OMOP CDM tables:

    -   Run the run\_all\_create\_procedures.sh script to create the
        individual postgres functions.

    -   Run the run\_all\_create\_qa\_procedures.sh to create the QA
        postgres functions.

    -   Run the run\_omop\_load.sql. This will run the
        generic\_create\_\* scripts in the proper order. The process
        logs to the etl.logmessage table, so you can track progress or
        if you need to debug failures.

    -   Run the run\_qa.sql script to create statistics to check how
        many records were mapped successfully into the concept tables.
        This is an indicator of how well data was mapped.

    -   Run the commands in the analyze\_QA\_output.sql script manually
        to check the QA statistics.

    -   Run the deleted\_loaded\_entries.sql script. This will removed
        unmapped entries in the ‘main” tables ( condition, procedure,
        rx, measurement ) that may have gotten successfully mapped into
        another domain. This prevents duplicate records and an excessive
        number of unmapped concepts.
