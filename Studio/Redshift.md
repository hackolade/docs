---
description: Model Amazon Redshift clusters, schemas, tables, keys, distribution styles and data types in Hackolade Studio.
seoTitle: Amazon Redshift data modeling with Hackolade Studio
image: lib/Redshift workspace.png
---
# Redshift

Amazon Redshift is a data warehouse product as part of Amazon Web Services. It is built on top of technology from massive parallel processing (MPP) to handle large scale data sets and database migrations. Redshift is a columnar database better suited for analytics, and thus a more appropriate platform for a data warehouse. When data is loaded into a Redshift table, Redshift distributes the rows of the table across nodes according to the table's distribution style.

Amazon Redshift is based on PostgreSQL, but they have a number of very important differences. Amazon Redshift is specifically designed for online analytic processing (OLAP) and business intelligence (BI) applications, which require complex queries against large datasets. Amazon Redshift does not support tablespaces, table partitioning, inheritance, and certain constraints. Redshift doesn't support indexes. Instead, each table has a sort key, which determines how rows are ordered when the data is loaded. Redshift doesn't enforce primary key, foreign key, or uniqueness constraints, although primary keys and foreign keys are used as planning hints and they should be declared if ETL process or some other process in applications to enforce their integrity.

To perform data modeling for Redshift with Hackolade, you must first download the Redshift [plugin](DownloadadditionalDBtargetplugin.md).

Hackolade was specially adapted to support the data modeling of Redshift, including schemas, tables and views, plus the generation of DDL Create Table syntax. In particular, Hackolade has the unique ability to model complex semi-structured objects stored in columns of the [SUPER data type](<https://docs.aws.amazon.com/redshift/latest/dg/ingest-super.html> "target=\"_blank\""). The reverse-engineering function, if it detects JSON documents in a column with the SUPER data type, will sample records and infer the schema to supplement the DDL table definitions. The application closely follows the Redshift terminology and storage structure.

The data model in the picture below results from the data modeling of the [sample TICKIT data](<https://docs.aws.amazon.com/redshift/latest/gsg/rs-gsg-create-sample-db.html> "target=\"_blank\""):\
![Redshift workspace](<lib/Redshift workspace.png>)

## Clusters and databases

An Amazon Redshift cluster consists of nodes. Each cluster has a leader node and one or more compute nodes, the configuration of which should be done through the Redshift console. Within a cluster, the console prompts for the creation of a database. The console implies that only a single database can be created per cluster. While it is possible to create multiple databases in a single cluster, a Hackolade model corresponds to a single Redshift cluster/database. If you have more additional databases inside a cluster, you should create a Hackolade model per database.

## Schemas

A database contains one or more named schemas. Each schema in a database contains tables and other kinds of named objects. By default, a database has a single schema, which is named PUBLIC. You can use schemas to group database objects under a common name. Schemas cannot be nested.

## Tables

As you plan your database, certain key table design decisions heavily influence overall query performance. These design choices also have a significant effect on storage requirements, which in turn affects query performance by reducing the number of I/O operations and minimizing the memory required to process queries.In [these pages](<https://docs.aws.amazon.com/redshift/latest/dg/c_designing-tables-best-practices.html> "target=\"_blank\""), you can find a summary of the most important design decisions and presents best practices for optimizing query performance.

## Unique, Primary, and Foreign Keys, and Not Null

As mentioned, Redshift doesn't support indexes. Redshift also doesn't enforce primary key, foreign key, or uniqueness constraints, though primary keys and foreign keys should be declared to be used as planning hints, and for better comprehension of the data model. The NOT NULL parameter is enforced.

## Distribution style and keys

The goal in selecting a table distribution style is to minimize the impact of the redistribution step by locating the data where it needs to be before the query is run. Some suggestions are made in the [Amazon Redshift best practices for distribution keys](<https://docs.aws.amazon.com/redshift/latest/dg/c_best-practices-best-dist-key.html> "target=\"_blank\""):

- distribute the fact table and one dimension table on their common columns
- choose the largest dimension based on the size of the filtered dataset
- choose a column with high cardinality in the filtered result set
- change some dimension tables to use ALL distribution

or specify `AUTO` for the distribution style to have Amazon Redshift choose the appropriate distribution style,

## Data types

Each value that Amazon Redshift stores or retrieves has a data type with a fixed set of associated properties. Data types are declared when tables are created. A data type constrains the set of values that a column or argument can contain. The following table lists the data types that you can use in Amazon Redshift tables.

![Redshift data types table](<lib/Redshift data types table.png>)

With the flexible semi-structured SUPER data type, currently only available in preview, Redshift can receive and ingest schemaless JSON into a SUPER value. The SUPER column requires no schema modifications while ingesting the irregular structures of schemaless JSON. The native format used for the SUPER data type is a binary format that requires lesser space than the JSON value in its textual form. This enables faster ingestion and runtime processing of SUPER values at query time.

Composite data types (multiple) are not supported by Redshift, except inside JSON documents in the SUPER data type. Hackolade has the unique ability to detect JSON and infer the schema during reverse-engineering.

## (Materialized) Views

A *materialized view* contains a precomputed result set, based on an SQL query over one or more base tables. This is to avoid processing complex queries on large tables that can be expensive in terms of system resources and the time it takes to compute the results, as they perform multiple-table joins and aggregations on tables that contain billions of rows.

A view allows the result of a query to be accessed as if it were a table. The query is specified in the CREATE VIEW statement. Views serve a variety of purposes, including combining, segregating, and protecting data.

Hackolade supports Redshift (materialized) views, via a SELECT of columns of the underlying base table, to present the data of the base table with a different primary key for different access patterns.

## Functions and Procedures

You can create a custom scalar user-defined function (UDF) using either a SQL SELECT clause or a Python program. The new function is stored in the database and is available for any user with sufficient privileges to run.

Stored procedures are commonly used to encapsulate logic for data transformation, data validation, and business-specific logic. By combining multiple SQL steps into a stored procedure, you can reduce round trips between your applications and the database.

Both User-Defined Functions and Stored Procedures can be defined within Hackolade and forward-engineered to Redshift.

## Forward-Engineering

Hackolade dynamically generates the DDL script to create schemas, tables, columns and their data types, for the structure created with the application.

The script can also be exported to the file system via the menu Tools > Forward-Engineering, or via the [Command-Line Interface](CommandLineInterface.md).

![Redshift DDL forward-engineering](<lib/Redshift DDL forward-engineering.png>)

A button lets the user apply to a selected instance the script to create schemas, tables and views.

If you store JSON within SUPER columns, Hackolade allows for the schema design of those documents. However, the corresponding JSON structure is **not** forward-engineered in the DDL script, but is useful for developers, analysts and designers.

## Reverse-Engineering

The connection is established using a connection using AWS IAM credentials:\
![Glue connection settings](<lib/Glue connection settings.png>)

or through the [credentials file](<https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html> "target=\"_blank\"") of the AWSCLI.

The Hackolade process for reverse-engineering of Amazon Redshift databases includes the execution of DDL DESCRIBE statements to discover schemas, tables, columns and their data types. If JSON is detected in SUPER columns, Hackolade performs statistical sampling of records followed by probabilistic inference of the JSON document schema.

After you connect, you can selectively fetch just the tables and views of the schemas you need, so that connecting stays fast, even on a large database, as explained in [Fetch the tables of a schema](<https://hackolade.com/help/ConnecttoAmazonRedshift.html#Fetch%20the%20tables%20of%20a%20schema>).

For more information on Amazon Redshift in general, please consult the [website](<https://aws.amazon.com/redshift/> "target=\"_blank\"").
