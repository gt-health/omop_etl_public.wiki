Overview of basic process

1. Initiate the etl load by calling etl.start_etl_load( p_load_name varchar2(100), p_load_description varchar2(1000) ).  This will return an int for the load_id.  Use this load_id throughout the transaction.
    
    v_loadid := etl.start_etl_load( 'initial cms load', 'cms medicaid GA 2009 data' );
    
2. Load data into appropriate etl.stage_* tables
3. 
