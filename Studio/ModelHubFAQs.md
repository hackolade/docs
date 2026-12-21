---
description: Answers to frequent questions about Hackolade Model Hub, and how it compares to server-based data modeling repositories and catalogs.
seoTitle: Hackolade Model Hub FAQ
image: lib/Hub Studio Desktop Browser Architecture.png
---
# Model Hub FAQs

The Hackolade Data Model Hub is a model-driven metadata management platform. It is a separate but complementary product of the Studio application. The Frequently Asked Questions below may help you better understand the Hub characteristics and added value.

## Competitive positioning

### Compared to server-based legacy data modeling tools (e.g., Erwin Mart, ER/Studio Team Server, PowerDesigner Portal)?

While traditional modeling server products rely on proprietary, on-premises architectures, Hackolade takes a modern, open approach. The Hackolade repository is Git-native, storing models in transparent, portable JSON format and integrating seamlessly with GitHub, GitLab, Bitbucket, or Azure DevOps. This enables versioning, branching, audit trails, and collaborative workflows, a functionality typically managed manually or rigidly in legacy tools.

The Hub further enhances collaboration with advanced search, filtering, browsing, lineage, and impact analysis within a browser-friendly, DevOps-aligned environment.

Compared to SaaS-only tools like SqlDBM or Vertabelo, Hackolade offers a hybrid model. You retain full control over your models and data, without being locked into a vendor’s cloud or constrained by limited customization options.

Hackolade's schema design support across relational, dimensional, NoSQL and semi-structured databases is more extensive than that of any legacy tool, offering flexibility for modern data architectures.

## Compared to business-facing metadata management platforms like Collibra or DataHub?

Hackolade doesn’t aim to replace these enterprise-grade data governance tools but complements them by addressing critical blind spots both upstream and downstream.

Upstream, Hackolade empowers teams to be proactive. Rather than just retroactively harvesting metadata from systems already in production, metadata which are often flawed or outdated, Hackolade Studio allows you to design models collaboratively before deployment. This prevents costly design mistakes and ensures early stakeholder alignment.

Downstream, Hackolade serves the needs of technical teams where business-facing platforms fall short. Hackolade Studio produces machine-readable artifacts like DDLs and schema definitions, enabling direct deployment. Something most governance tools simply can’t do.

Through integrations with major metadata platforms, Hackolade bridges business and technical silos, ensuring consistency and traceability across the full data lifecycle.

The Hub offers mid-market organizations an accessible entry point into structured metadata collaboration, without the overhead of a full-blown enterprise data governance solution.

## Compared to technical catalogs (Databricks, AWS Glue, Iceberg, Snowflake) and schema registries (Confluent, EventBridge, EventHub) or API repositories (Swagger, Apollo)?

Technology-specific catalogs and registries serve their native platforms well, but that’s precisely their limitation. In today’s polyglot data environments, each becomes a silo, making metadata governance fragmented and inconsistent.

Hackolade bridges those silos. It aggregates metadata across diverse technologies - databases, schemas, APIs, and registries - into a unified, model-driven collaboration hub. Rather than replacing these technical catalogs, Hackolade enhances them by centralizing visibility, standardizing documentation, and enabling cross-platform lineage and impact analysis.

Hackolade also facilitates API-first and schema-first design workflows, ensuring alignment between upstream data modeling and downstream system implementations.

## Compared to semantic metrics layer tools or the integrated catalogs in BI platforms like Qlik, Looker, Tableau, Power BI, Cube.dev, or AtScale?

Semantic layers and BI tool catalogs are designed to serve business analysts by abstracting complex data into user-friendly terms, metrics, and dimensions for reporting and visualization. They are optimized for consumption of data, not design or governance of data structures themselves.

Hackolade addresses an earlier stage in the data lifecycle. It provides a model-driven foundation for defining, documenting, and evolving data structures -- before they are consumed by BI tools. Rather than focusing on metric definitions or visualization metadata, Hackolade ensures that the underlying data models are well-structured, version-controlled, and aligned with both technical and business requirements.

Where semantic layers operate on top of existing datasets, Hackolade helps shape those datasets from the beginning, supporting proactive data design, stakeholder collaboration, and integration with source systems, APIs, and schema registries.

Hackolade complements semantic layers by upstreaming data governance and enabling a consistent, technically sound foundation for downstream analytics and reporting tools.

## Technical concerns

### Is the Hub a SaaS product?

Definitely not. Software-as-a-Service is a popular solution deployment approach. Users don't need to install anything on their machines to access the service - it all runs in the browser. No need to upgrade either. The application always runs the latest version.

This may be seen as a huge improvement over the previous setup of on-premises applications, or applications run in a cloud Infrastructure-as-a-Service setup. SaaS applications shift the responsibility to install, monitor, upgrade, backup, and operate the application from the customer to the provider.

But for most SaaS solutions, this means that the provider stores all the data. The main drawbacks include vendor lock-in due to the data residency, confidentiality, security, and integration complexity. Most SaaS solutions store your data in the provider's database and process it on their servers. While there are standards, certifications, and insurance coverage for SaaS operations, how can customers be 100% sure that their data is in the right hands? That the provider treats it with the same care that you would?

It seems that there would be no perfect solution - just a choice of the least bad compromise, according to each organization's priorities.

Instead, Hackolade delivers the Model Hub in a Docker image which is very easy to deploy. The image contains all the necessary pieces to retrieve data models from your Git repositories, and place them in an Oracle 26 ai or PostgreSQL 17+ database instance that you self-host (on-rem, public cloud, or hybrid.) The Model Hub Docker image can be easily and frequently updated and deployed so that you always run the latest version of our software in your browser. You keep 100% percent control of your data. The only traffic coming out of your network is when users validate the license key.

![Hub Studio Desktop Browser Architecture](<lib/Hub Studio Desktop Browser Architecture.png>)

Hackolade has always developed solutions taking into account a security-first principle and constraint: no data should ever come out of the customer network. Processing is done strictly client-side in your browser. At Hackolade, we do not operate any database. We don't collect, process, or store any data from any customers.

Your data models never leave your control. They are maintained and saved in your Git repository. If you use the Model Hub, they are replicated into your Hub database, entirely operated by you, but in a low-maintenance autonomous manner. Consult this [Model Hub architecture page](ModelHubtechnicalarchitecture.md) for more details.

### Is it possible to run the Hub on other databases than Oracle or PostgreSQL? For example: Couchbase, ElasticSearch, MongoDB, or SQL Server?

The technical requirements for the Hub are numerous, ambitious, and strict. A thorough evaluation of all the database vendors was conducted prior to development of the Hub.

No offense to the excellent vendors (which we support in many ways), but currently we only support PostgreSQL v17 or later, and Oracle 26ai Autonomous JSON

### Are there concerns of version compatibility between the Studio and the Hub?

No. Hackolade Studio has ensured backward-and forward compatibility since v1. Our persistence of models in JSON files ensures that a user with an older version of the software can open a model saved with a more recent version of the software. And vice-versa. The same is true for the Hub. The models are stored in a document database in their original JSON format. It does not matter with which version each model was saved, it is ingested as-is in the database, and indexed according to its content so it is easily browsable and searchable in the Hub.

## Functional concerns

### Is the Hub database able to handle data models for other targets than RDBMS?

All data models are persisted in JSON format for all targets supported by Hackolade Studio: SQL and NoSQL databases, REST and GraphQL APIs, storage and data exchange formats. In the Hub database, data models are stored as raw JSON documents, leveraging the PostgreSQL and Oracle 26ai capability to natively handle the JSON format. You may see examples in the demo playground at [https://hub.hackolade.com](<https://hub.hackolade.com> "target=\"_blank\"")

### Is it possible to view the ERD for a model or part of it?

This is a function where Hackolade Studio excels. On each screen of the Hub, a button (blue, up top) allows to open the data model in Studio (browser or desktop, according to the user preference). Whether the data model opens in Studio in read-only or editable mode depends on the type of license (Viewer, Workgroup, or Ultimate). Saving changes depends also on the user's rights on the repo. For changes to be committed and pushed to the repo (then be visible in the Hub), it may be required to create a branch and submit a change request.

If you have no access to the Git repository of the data model, Hackolade Studio can open a read-only copy from the Hub instead, as described in [Open a shared data model from the Model Hub](OpendatamodelfromModelHub.md).

### Can users make changes to models in the Hub database?

Not directly in the Hub, but easily in the Studio. The philosophy and architecture of the Hub is to be model-driven. The Hub is entirely in read-only mode for users. The "master" for your data models is your Git repository. The Hub database is only a replication of the selected repository or repositories. This also means, from a data integrity point of view, that there is zero risk of conflicting information or of destroying the database. The database can be reconstructed at any time based on your repo(s).

If the user wants to change information in the Hub, the change must be executed in the data model using Studio, then committed/pushed to the repository. This also ensures traceability and history of changes.

### What if a model changes in the Git repository?

When setting the Hub, the administrator points it to one ore more Git repositories and replicates the default branch of each repository. Any time a model is merged into the default branch, a webhook alerts the Hub to replicate the model in its database. In seconds, the Hub database is updated with the latest version of the data model in that branch. The information is immediately accessible in the Hub.

### The Hub does not seem to be up-to-date with the latest changes to the repository?

In the unlikely event that the hub database missed a webhook notification from the repository, an administrator can press a button to catch up and replicate the Hub database.

### Is it possible to view in the Hub an intermediary or in-progress version of a model?

This is done by leveraging a Studio feature: from any branch of commit, you can [share a model link URL](SharemodellinkURL.md). Note that this viewing capability is limited to the Studio application. In other words, a model version is not replicated or visible into the Hub until merged in the main/master branch (or the branch selected by the administrator as the source for the Hub.)

### Is it possible to prevent a model and/or folder of models from being replicated into the Hub?

Yes. If no longer needed, you could of course delete the model from the repo. You may also want to retain a model, but not publish it to the Hub. It is super simple to create a .hubignore text file in the root of the root of repo, listing the model(s) and/or folders.

### I want to harvest metadata from a new source. Can I do that from the Hub?

Harvesting metadata from a source is an action called [reverse-engineering](Reverseengineeranexistinginstanc.md) in Hackolade Studio. The resulting model must be saved and pushed to the repo before it can be seen in the Hub through the automatic replication. Different terms are used, all more or less describing the same process: harvest, extract, discover, crawl, ingest, infer, reverse-engineer...

**Note** that in Hub terminology, "replication" is the word used to describe the copying of data models into the Hub database, while the word "harvesting" may be used in other products.

### I want to regularly harvest metadata from a source. How should I proceed?

Again, this is a function of Hackolade Studio. With the [Command-Line Interface](CommandLineInterface.md) and [orchestration of CLI commands](IntegratetheCLIwithDevOpsCICDpip.md), it is possible to reverse-engineer a source based on a schedule or trigger, then compare-and-merge into a model. When that model is committed and pushed to the repo, the automatic replication is triggered, and the model becomes available for viewing in the Hub.

### Is it possible to view or forward-engineer from the Hub: DDLs, scripts, schemas and other artifacts?

These functions are just one click away, by opening the model in Studio, from any screen of the Hub for any part of the model.

### Do user-defined properties, configured and used in Studio models, appear in the Hub?

Yes, absolutely. All properties of objects in Hackolade Studio models do appear in the Hub, whether out-of-the-box or custom properties. Out-of-the-box properties include business and technical names. Notifications via badges and/or pop-ups may be part of this feature.

### Can assets in the Hub be tagged with user-defined tags?

This feature is foreseen but has not yet been developed. It is TBA.

### Does the Hub include a glossary?

Yes, a glossary feature exists in Studio. When entities and attributes are bound in a Hackolade Studio data model to terms in one or more glossaries, the information is made visible in the Hub.

### Is it possible for threaded conversations to take place around any object of a data model?

This feature is foreseen, to facilitate collaboration and conversations around any part of a data model.

### Does the Hub send user notifications via email?

This is not currently foreseen.

## Licensing concerns

### Why is it required to have a license key to access the Hub?

Hackolade Studio and the Data Model Hub are well integrated, each adding much value to users. They are complementary, and there is no functionality overlap. While you can use Studio without the Hub, the reverse is not possible. We made it easy to add a Hub option to the Viewer, Workgroup, or Ultimate editions of Studio. For authors, only the Workgroup or Ultimate editions can be supplemented with the Hub option. The option is NOT available for the Community, Trial, Personal, or Professional editions.

In addition to IP address restrictions (cfr below) and the Identity Provider integrations, the license key ensures that only authorized users are allowed to access the Hub. [Who can open your Model Hub](<https://hackolade.com/help/Authentication1.html#Who%20can%20open%20your%20Model%20Hub>) describes what a user needs to open your Model Hub.

### Can I share my license key across the Studio and Hub applications?

Provided that you have the appropriate license - Viewer+Hub or Workgroup+Hub or Ultimate+Hub - the same license key is automatically used across both products. If you have validated the license key in either Studio Browser or Hub, you are automatically validated for the other. [Open the Model Hub for the first time](<https://hackolade.com/help/ModelHublicensevalidation.html#Open%20Model%20Hub%20as%20a%20user%20for%20the%20first%20time>) gives the steps in the Model Hub.

If you have originally validated your license key in the Desktop, a small manipulation is required, due to web browser security. The process is described in detail in [Reuse in the browser your license key already validated in the desktop](<https://hackolade.com/help/Softwareregistration.html#Reuse%20in%20the%20Browser%20your%20license%20key%20already%20validated%20in%20the%20Desktop>).

### Our license key is floating. Will it also work with the Hub?

Yes, floating (a.k.a. concurrent) license keys also function with the Hub. Just remember that tabs of either the Studio or the Hub all count for the reservation of a seat. To release your seat so it can be used by someone else in your organization, you must exit all tabs of both the Hub and Studio. The order in which you close the tabs does not matter. Only the last one being closed releases the seat.

## Authentication and authorization concerns

### What profiles or roles are possible?

The Hub is read-only for all users, as per the architecture detailed above. To start, it is necessary to distinguish 2 main roles: an administrator role to perform technical instance actions, and a general access role.

The administrator role allows one or more designated users to be able to carry technical tasks, as described in this page (link TBA). Other users, whether with a Viewer, Workgroup, or Ultimate edition license, have general access to the Hub, provided that they have the proper license key and have been given access by an administrator. [Who can open your Model Hub](<https://hackolade.com/help/Authentication1.html#Who%20can%20open%20your%20Model%20Hub>) describes how that access is given in your identity provider.

### Can the Hub integrate with LDAP, Microsoft Entra ID, Okta, or an other Identity Provider?

Model Hub currently integrates with [Microsoft Entra ID](IntegratingwithAzureEntraID.md) and [Okta](IntegratingwithOkta.md).

### Does the Hub support Multiple Factor Authentication?

Multi-Factor Authentication (2FA or MFA) functionality is in the scope of the Identity Provider. If enabled there for the IdP integrated with the Hub, then indeed the Hub will support MFA.

### Can the Hub be configured so it is only accessible from specific IP addresses?

Customers can configure this in their proxy setup.

### Is it possible to provide further access granularity?

It is foreseen to allow license key-enforced access control.

## Reporting

TBA
