# Spark Property Market Analysis

This project explores large-scale analysis of the Australian property market using
Apache Spark, focusing on data processing, transformation, and performance
comparison across different Spark abstractions.

The work demonstrates how the same analytical questions can be approached using
RDDs, DataFrames, and Spark SQL, highlighting the trade-offs between flexibility,
expressiveness, and execution efficiency.

## Project Overview
The goal of this project is to derive meaningful insights from historical property
transaction data by leveraging distributed data processing techniques.

Key areas of focus include:
- Scalable data ingestion and cleaning
- Feature transformation and normalization
- Aggregation and trend analysis
- Performance comparison between Spark APIs

The analysis is implemented in PySpark and designed to run efficiently on a
multi-core local environment.

## Dataset
The dataset consists of historical property transaction records, enriched with
auxiliary metadata such as council information, zoning, and property purpose
mappings.

The data exhibits typical big data characteristics:
- Large volume of transaction records
- Multiple structured and semi-structured sources (CSV, JSON)
- Temporal and categorical dimensions

## Implemented Approaches

### RDD-Based Processing
- Loaded and cleaned raw datasets using Spark RDDs
- Applied custom partitioning and transformations
- Implemented aggregations for:
  - Monthly sales volume
  - Property counts by council
- Used UDFs for date transformation and formatting

### DataFrame & Spark SQL Analysis
- Performed schema-aware loading with explicit data types
- Unified heterogeneous units (e.g. hectares, acres, sqm)
- Normalized property purpose categories
- Computed:
  - Top value-gaining properties across multiple sales
  - Seasonal price trends over time
  - Correlation analysis between price and other attributes

### Performance Comparison
- Implemented equivalent complex queries using:
  - RDDs
  - DataFrames
  - Spark SQL
- Measured execution time and observed performance differences
- Evaluated ease of implementation and optimization potential
  across abstractions

## Key Insights
- DataFrames and Spark SQL provide significant productivity and performance
  advantages for complex analytical queries
- RDDs offer fine-grained control but require more verbose logic
- Proper partitioning and schema design materially impact execution time
- Real-world data cleaning and normalization dominate analytical effort

## Tech Stack
- Python
- Apache Spark (PySpark)
- Spark RDD, DataFrame, and SQL APIs
- Jupyter Notebook