## Data pipeline development workflow

### 1. Data Source Analysis
- Identify and document data sources and formats
- Analyze data quality and completeness issues
- Define data lineage and dependencies
- Establish data refresh schedules and SLAs
- Document data schema and business rules

### 2. Pipeline Architecture
- Design ETL/ELT workflow with clear stages
- Choose appropriate tools (Airflow, Prefect, or custom)
- Plan data validation and quality checks
- Design error handling and retry strategies
- Set up data monitoring and alerting

### 3. Data Processing Implementation
- Create data extraction functions for each source
- Implement data transformation logic with pandas
- Add data validation and quality checks
- Configure parallel processing for large datasets
- Implement incremental processing patterns

### 4. Storage and Output
- Design target data schema and indexing
- Implement data loading with proper error handling
- Set up data versioning and backup strategies
- Configure output formats and delivery methods
- Add data catalog and documentation

### 5. Orchestration Setup
- Create workflow DAGs with proper dependencies
- Configure scheduling and trigger conditions
- Implement task retries and failure handling
- Set up workflow monitoring and alerting
- Add manual trigger and backfill capabilities

### 6. Monitoring and Maintenance
- Implement data quality monitoring
- Set up performance monitoring and optimization
- Create operational dashboards and reports
- Establish data governance and access controls
- Plan capacity and scaling requirements