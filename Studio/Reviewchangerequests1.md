---
description: Review, approve, update, and merge change requests on a remote GitHub, GitLab, or Azure DevOps repository from Hackolade Studio, without a local clone.
seoTitle: Review change requests from a remote repository
image: lib/Workgroup remote change request details.png
---
# Review change requests

When working directly with a remote repository, there is no need to first clone the repo locally.

And you may review change requests (a.k.a. pull requests or merge requests) directly in Hackolade Studio screens. You may still use the web-based screen of your provider, but doing it all inside Hackolade Studio is more convenient.  This feature works the same way in both the browser app and in the desktop app.

> [!NOTE]
> Currently, you can review change requests on a remote repository hosted on GitHub (github.com), GitHub Enterprise Server, GitLab (gitlab.com), a self-hosted GitLab instance, or Azure DevOps Repos. Bitbucket Cloud and Bitbucket Data Center are not supported yet for remote repositories: use a [local clone](Reviewchangerequests.md) for those, or the web screens of the provider.

> [!IMPORTANT]
> You first need a connection to your Git provider. See [Connect to a Git provider](ConnecttoaGitprovider.md), then the page of your Git provider for its specific steps: [GitHub](GitHub.md), [GitLab](GitLab.md), or [Azure DevOps Repos](AzureDevOpsRepos.md).

## Open the list of change requests

In the Repository context, select your Git provider in the **Source** drop-down, then the repository in the **Repository** drop-down, as explained in [Working directly with a remote repo](<https://hackolade.com/help/Workingdirectlywitharemoterepo.html#Select%20a%20remote%20repository%20in%20the%20Repository%20context>). Hackolade Studio opens **Check pull requests > All pull requests**, the list of change requests of that repository.

The left menu provides the following list:

- **My pull requests**: the change requests you opened;
- **My assignments**: the change requests assigned to you;
- **My reviews**: the change requests where you are a reviewer;
- **All pull requests**: every change request of the repository.

The buttons at the top of each list show the open change requests (by default), the closed change requests, or all of them. With GitLab and Azure DevOps Repos, an additional button shows the merged change requests. These buttons use the terminology of your Git provider, for example *Active*, *Abandoned*, and *Completed* with Azure DevOps Repos.

## Review the changes of a change request

Click the title of a change request to open its detail screen with: title, status, author, source and target branches, and the timeline of commits and comments. In this example, the change request is not up-to-date, so the **Update** action is displayed above **Review changes...** and **Merge**:

![Detail screen of a change request on a remote GitHub repository, with the Update action, Review changes and Merge](<lib/Workgroup remote change request details.png>)

Click **Review changes...** to see what the changes in the data model. Hackolade Studio gets both versions of the data model from your Git provider and shows them side-by-side in the [compare view](Compareandmergemodels.md) dialog.

## Comment, approve, or close

From the detail screen, you may:

- leave a comment;
- solicit an adjustment from the author (**Reject** with Azure DevOps Repos; not available with GitLab, where you leave a comment instead);
- approve the change request (with GitLab, click **Revoke approval** to withdraw your approval);
- close it without merging;
- assign yourself, or add reviewers and assignees (Azure DevOps Repos has no assignees).

When you solicit an adjustment, the author will need to make changes in the data model, then save them to the same branch with [Save To](SavemodeltoGitrepo.md). New commits will appear in the timeline of the change request.

## Update an outdated change request

While your colleagues review a change request, other changes can be merged into the target branch. The change request is then no longer up-to-date, as it does not contain the latest version of the data model yet.

In that case, Hackolade Studio displays the **Update** action above the merge action. Click **Update** to bring the latest changes of the target branch into the source branch. For example, if your change request takes the `orders-v2` branch into the `main` branch, **Update** brings the latest changes of `main` into `orders-v2` to bring the latter up-to-date and provide a chance to calmly resolve any conflict that could have appeared. The change request stays open, and `main` does not change until you merge the change request.

With GitLab, the button label is **Rebase** instead of **Update.**

In rare case, the two branches changed the same part of the data model, for example the same attribute renamed in two different ways. This is a conflict, and someone has to decide which version to keep. Hackolade Studio cannot solve conflicts on a remote repository: **Update** and **Merge** are disabled, and a message explains why. To solve them, use the desktop app: [clone the repository](Clonearemoterepository.md), then [solve the conflicts](Solveconflicts.md) and [update the change request](<https://hackolade.com/help/Reviewchangerequests.html#Update%20a%20change%20request>) from the local clone.

## Merge a change request

Once the change request is approved, choose a merge strategy in the drop-down button and click it, as with a local clone. The strategies and when to use each one are explained in [Merge a change request](<https://hackolade.com/help/Reviewchangerequests.html#Merge%20a%20change%20request>). The drop-down offers the strategies of your Git provider:

| Git provider | Merge strategies |
| --- | --- |
| GitHub and GitHub Enterprise Server | **Merge**, **Squash and Merge**, **Rebase and Merge** |
| GitLab | **Merge** only. GitLab squashes the commits when **Squash commits** was selected as you [submitted the change request](Submitforreview1.md) |
| Azure DevOps Repos | **Merge**, **Squash commit**, **Rebase and Fast-forward**, **Semi-linear merge** |

With GitHub and Azure DevOps Repos, you may also select **Delete branch once merged** to remove the source branch after the merge. With GitLab, you set this option when you [submit the change request](Submitforreview1.md).

The merge is done by your Git provider, so the protection rules of the target branch apply, such as the required number of approvals. Merging is not possible while the branches have conflicts.
