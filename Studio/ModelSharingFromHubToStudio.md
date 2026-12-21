---
description: Let Hackolade Studio open shared data models from the Model Hub copy when users have no access to the Git provider.
seoTitle: Model sharing from the Model Hub to Hackolade Studio
image: lib/Hub Model sharing.png
---
# Model sharing

Hackolade Studio allows to create [shared data model links](SharemodellinkURL.md) that can be communicated via email, Jira / Confluence, a portal, EA tools, data dictionaries, Excel, documents, etc. to socialize and democratize data models.  Models typically open in Hackolade Studio running in the browser, with no need to deploy the application on the user's machine.

Data models are typically stored in Git repositories: GitHub, GitLab, Bitbucket, and Azure DevOps Repos. As a result, users clicking on the hyperlink must have a Git provider account, and proper credentials, to open the model file.

For a business analyst or a data steward who only occasionally reads data models, your organization may have to pay for and manage an extra Git provider seat.  That may not be practical just to consult a data model.

The [Hackolade Model Hub](HackoladeModelHub.md) database is constantly updated with a copy of every data model of the default branch of the repositories it replicates. When you have no access to the Git provider repo, Hackolade Studio offers to open the Model Hub copy instead without the need for a Git provider account.

> [!WARNING]
> With model sharing on, Git permissions no longer limit who can read a replicated data model in Hackolade Studio. Users without access to the repository, or without a connection to its Git provider, can still read the data model. Turn it on only if everyone who can reach your Model Hub may read all replicated data models.

## Turn on model sharing

In the Admin panel, go to **System** > **Model sharing**, turn on **Serve models to Studio**, and click **Save**:

![Model sharing page of the Model Hub Admin panel, with the Serve models to Studio switch on](<lib/Hub Model sharing.png>)

When you turn it off, Hackolade Studio no longer offers **Open from Model Hub (read-only)**, and users need access to the Git provider again to open a shared data model link.

## Which data models the Model Hub can serve

The Model Hub serves a data model only when the link points to a data model file it replicates, on the default branch of the repository. For a data model it does not have, add the repository in **Model Sync** > **Repositories** and wait for the next synchronization.
