---
description: Connect Hackolade Studio to an Amazon Redshift cluster or serverless workgroup with AWS access keys and region, for reverse-engineering.
seoTitle: Connect to Amazon Redshift (cluster or serverless)
image: lib/Redshift connection settings.png
---
# Connect to Amazon Redshift

To access an Amazon Redshift database, you should obtain the proper credentials from your administrator. In particular you'll need to know your Access Key, Secret Access Key, and the Region for the instance.

## Cluster instance

Give a meaningful name to the connection:\
![Redshift connection settings](<lib/Redshift connection settings.png>)\
You also must specify the cluster identifier and database name.

Then go to the Authentication tab, and paste the Access Key ID received from your administrator, and Secret Access Key for your IAM. Finally, select the appropriate region where your Redshift cluster is located.

![Redshift authentication](<lib/Redshift authentication.png>)

If you wish to handle AWS authentication through the [credentials file](<https://docs.aws.amazon.com/cli/latest/userguide/cli-configure-files.html> "target=\"_blank\""), you may leave blank the Access Key ID and Secret Access Key fields, knowing that Hackolade Studio supplies credentials following the recommendations described in [Setting credentials in Node.js](<https://docs.aws.amazon.com/sdk-for-javascript/v2/developer-guide/setting-credentials-node.html> "target=\"_blank\""). Or use a temporary [session token](<https://docs.aws.amazon.com/IAM/latest/UserGuide/id_credentials_temp_use-resources.html> "target=\"_blank\"").

## Serverless

With serverless Redshift; you must specify the workgroup as well as the database name:\
![Redshift - serverless connection settings](<lib/Redshift - serverless connection settings.png>)

Authentication is similar to the cluster instance above.

## Fetch the tables of a schema

On a large Redshift database, listing every table and view of every schema can take time and puts load on the Redshift Data API. After you connect, the **Table selection** dialog lists the schemas of the database, without their tables and views. You can selectively fetch only the tables and views of the schemas you need.

Each schema has a **Fetch tables** button next to its name:

![Redshift Table selection dialog with a Fetch tables button next to each schema](<lib/Redshift fetch tables.png>)

To select tables and views to reverse-engineer:

1. in the **Table selection** dialog, click **Fetch tables** next to each schema you need;
2. select the tables and views to reverse-engineer, and click **Submit**.

When the database has only one schema, the dialog lists its tables and views directly, without a **Fetch tables** button.

In the **Table selection** dialog, the name of each view ends with the `(v)` suffix. Clear the **Include views** check box to hide the views.

When no table or view is listed under a schema after you click **Fetch tables**, either the schema is empty, or it is an external schema, which contains external tables only. To reverse-engineer these tables from a DDL file, see [Known limitations](<https://hackolade.com/help/ConnecttoAmazonRedshift.html#Known%20limitations>).

## Known limitations

Currently, Hackolade Studio does not reverse-engineer the tables of Amazon Redshift Spectrum external schemas (AWS Glue Data Catalog or Hive metastore) from a database connection.

Hackolade Studio reverse-engineers external tables from a DDL file, however. To add them to your data model:

1. In Amazon Redshift, run [SHOW EXTERNAL TABLE](<https://docs.aws.amazon.com/redshift/latest/dg/r_SHOW_EXTERNAL_TABLE.html> "target=\"_blank\"") for each external table you need, and save the `CREATE EXTERNAL TABLE` statements it returns in a `.sql` file.
2. Choose **Tools > Reverse-Engineering > Data Definition Language file**, and select this file, as explained in [SQL DDL](SQLDDL.md).

This workaround applies to the external tables that `CREATE EXTERNAL TABLE` defines. It does not apply to Apache Iceberg tables.
