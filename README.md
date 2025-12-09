*Azure Data Factory – Metadata-Driven Data Ingestion*

*Project Overview*

This project implements a metadata-driven Azure Data Factory pipeline to ingest Excel files from Azure Data Lake Storage Gen2 into a SQL Database table with a unified schema.

*Source Data Organization*

All source files are stored in a single ADLS Gen2 container (global) under source-specific folders such as Amazon, Flipkart, and LocalStore. Each Excel file contains the same business data (customer ID, customer name, customer city, etc.), but the column names differ across sources.

*Configuration-Driven Orchestration*

A SQL configuration table controls the ingestion process. The pipeline first uses a Script Activity to select all active configuration records. The result set is passed to a ForEach activity, where each iteration represents one source system.

*Dynamic Column Standardization*

Inside the ForEach activity, a Copy Activity dynamically reads files from the configured container and folder and loads the data into a single SQL table. Column name differences between sources are resolved using metadata-driven column mappings stored in the configuration table. During ingestion, source-specific column names are mapped to a standardized target schema.

*Scalable Pipeline Design*

No source-specific logic is hardcoded in the pipeline. New sources or schema variations can be onboarded by updating the configuration table without modifying the ADF pipeline.

*Summary*

This design reflects a scalable, maintainable, and enterprise-ready data ingestion pattern using Azure Data Factory.
