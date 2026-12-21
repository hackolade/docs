---
description: Open a shared data model in Hackolade Studio from a read-only copy in the Model Hub, without an account at your Git provider.
seoTitle: Open a shared data model from the Model Hub
---
# Open a shared data model from the Model Hub

Hackolade Studio allows to create [shared data model links](SharemodellinkURL.md) to socialize and democratize data models, and communicated via email, Jira / Confluence, a portal, EA tools, data dictionaries, Excel, documents, etc.  Models typically open in Hackolade Studio running in the browser, with no need to deploy the application on the user's machine.

Data models are stored in Git repositories: GitHub, GitLab, Bitbucket, and Azure DevOps Repos. As a result, users clicking on the hyperlink must have a Git provider account, and proper credentials, to open the model file.

For a subject matter expert, a business analyst, or a data steward who only occasionally reads data models, your organization would have to pay for and manage an extra Git provider seat.  That may not be practical just to consult a data model.

If you have the [Hackolade Model Hub](HackoladeModelHub.md), its database is constantly updated with a copy of every data model of the default branch of the repositories it replicates. When you have no access to the Git provider repo, Hackolade Studio offers to open the Model Hub copy instead without the need for a Git provider account.

## A data model opened from the Model Hub is read-only

A banner at the top of the window reminds you that you are viewing a read-only copy from the Model Hub, and that you cannot save changes. To change the data model, open it from the Git provider with access to the repository and a Workgroup or Ultimate license.

> [!NOTE]
> The Model Hub keeps only the latest version of the default branch. If the link points to another branch, Hackolade Studio warns you and offers **Open from default branch (read-only)** to open the version of the default branch instead. The banner then reminds you that it is not the version the link points to. If the Model Hub does not have the data model, you can open it only from the Git provider.

## Who benefits from opening data models from the Model Hub

This feature is for people who consult data models, and have no Git repo provider account:

- **Viewer users**, such as business analysts, data stewards or architects, who read data models but never change them. They do not need an account at the Git provider.
- **Authors with a Workgroup or Ultimate license** who want to consult a data model from a repository they do not work in. They can open it without asking for access to that repository.

Your organization can then give Git accounts only to the people who change data models.

## What you need

To open a data model from the Model Hub, you need:

- A license that includes the Model Hub option: Viewer, Workgroup or Ultimate. The [Model Hub FAQs](<https://hackolade.com/help/ModelHubFAQs.html#Licensing%20concerns>) explain these licenses.
- The repository of the data model that is replicated in the Model Hub, and the data model was pushed to its default branch. The Model Hub replicates only the default branch of each repository.
- Your Model Hub administrator has [allowed the Model Hub to serve data models](<https://hackolade.com/help/ModelSharingFromHubToStudio.html#Turn%20on%20model%20sharing>) to Hackolade Studio. This option is off by default. Without it, Hackolade Studio does not offer the copy of the Model Hub.
- Access to the Model Hub, given by your Model Hub administrator.

Each time Hackolade Studio opens a data model from the Model Hub, it opens a browser page to sign you in to the Model Hub.

## How Hackolade Studio opens the data model

When you click a data model link, or **Open in Studio browser** or **Open in Studio desktop** in the Model Hub, Hackolade Studio shows the **Opening a Model from URL** dialog. If you have a [connection to the Git provider](ConnecttoaGitprovider.md), click **Open** to get the data model from the Git provider, as usual. In Hackolade Studio desktop, the data model opens from the Git provider without the dialog.

If you have no connection to the Git provider, or if Hackolade Studio cannot open the data model from there, the dialog offers the copy of the Model Hub:

- Click **Open from Model Hub (read-only)** to consult the copy of the Model Hub.
- Click **Manage repository connections** instead to configure or fix your connection, and open the data model from the Git provider. To change the data model, you need this connection and a Workgroup or Ultimate license.
