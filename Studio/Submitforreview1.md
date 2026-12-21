---
description: Submit a change request for data model changes saved to a remote GitHub, GitLab, or Azure DevOps repository, from Hackolade Studio, without a local clone.
seoTitle: Submit for review from a remote repository
image: lib/Workgroup remote submit for review.png
---
# Submit for review

When working directly with a remote repository, there is no need to first clone the repo locally.

And you may submit your changes to a data model for review in change requests (a.k.a. pull requests or merge requests) directly in Hackolade Studio screens. You may still use the web-based screen of your provider, but doing it all inside Hackolade Studio is more convenient.  This feature works the same way in both the browser app and in the desktop app.

> [!NOTE]
> Currently, you can submit change requests on a remote repository hosted on GitHub (github.com), GitHub Enterprise Server, GitLab (gitlab.com), a self-hosted GitLab instance, or Azure DevOps Repos. Bitbucket Cloud and Bitbucket Data Center are not supported yet for remote repositories: use a [local clone](Submitforreview.md) for those, or the web screens of the provider.

> [!IMPORTANT]
> You first need a connection to your Git provider. See [Connect to a Git provider](ConnecttoaGitprovider.md), then the page of your Git provider for its specific steps: [GitHub](GitHub.md), [GitLab](GitLab.md), or [Azure DevOps Repos](AzureDevOpsRepos.md).

## Prepare your changes in a branch

A change request is a submission to a reviewer to merge a source branch into a target branch. With a remote repository, you create the source branch when you save the data model:

1. Open the data model from the repository with [Open From](OpenmodelfromGitrepo.md).
2. Make your changes.
3. Save them to a new branch of the same repository with [Save To](SavemodeltoGitrepo.md).

In the **Save to remote repository** dialog, enter a commit message, select **Create a new branch for this commit** and give the branch a name. Choose **Commit to the current branch** instead when you add changes to a branch you already created:

![Save to remote repository dialog with a commit message and the option to create a new branch for this commit](<lib/Workgroup remote save to new branch.png>)

You can save several times to the same branch: the change request includes all the commits of that branch. If you want separate reviews for separate changes, save each group of changes to its own branch.

## Submit a change request

In the Repository context, select your Git provider in the **Source** drop-down and the repository in the **Repository** drop-down, as explained in [Working directly with a remote repo](<https://hackolade.com/help/Workingdirectlywitharemoterepo.html#Select%20a%20remote%20repository%20in%20the%20Repository%20context>). Then click **Submit for review** in the left menu.

You must choose the source branch in the **Request branch** drop-down. When a data model from this repository is open, Hackolade Studio selects the branch you last saved it to, or the branch you opened it from.

Then:

- check the target branch in the **To be merged into** drop-down, set by default to the default branch of the repository;
- provide a **title**, a short description of the changes;
- optionally, provide a more detailed **description**, in Markdown;
- select one or more **reviewers** and, optionally, one or more **assignees**.

When the repository is a [fork](Workingwithforks.md) on GitHub or GitLab, the change request goes to the parent repository by default, and you may select the fork itself instead. With Azure DevOps Repos, the change request stays in the fork.

With Azure DevOps Repos, the list of reviewers is named **Required Reviewers**, you type part of a name to find a user, and there are no assignees.

With GitLab, the form also shows **Delete branch once merged** and **Squash commits**. Hackolade Studio presets them from the merge request settings of the GitLab project. When the GitLab project is set to always squash commits, **Squash commits** is selected and you cannot change it. When it is set to never squash them, the option is hidden.

Hackolade Studio lists the commits of the source branch that are not in the target branch yet. If the target branch already has all of them, or if a change request is already open for these two branches, Hackolade Studio tells you so instead. Click **Review changes...** to check your own changes in the [compare view](Compareandmergemodels.md) before you submit them.

![Submit for review of a remote GitHub repository, with the request branch, the target branch, a title, a description and one commit to be merged](<lib/Workgroup remote submit for review.png>)

Click **Open pull request** to submit the change request. Hackolade Studio then shows its detail screen, described in [Review change requests](Reviewchangerequests1.md). Click the link on the right, such as **Open in GitHub** or **Open in GitLab Server**, to see it on the provider's website.

> [!TIP]
> [Save and commit your changes](SavemodeltoGitrepo.md) to the remote repository before you open the change request. Changes that are only in the data model open in Hackolade Studio are not part of the change request.

## Follow your change requests

Click **Check pull requests > My pull requests** in the left menu to see the change requests you submitted:

![My pull requests list with the change request that adds the preferred language to customers](<lib/Workgroup remote my pull requests.png>)

Click a title to see the feedback of the reviewers. The detail screen is described in [Review change requests](Reviewchangerequests1.md).

To process the feedback, make the adjustments in the data model and save them to the same branch with [Save To](SavemodeltoGitrepo.md). The new commits are added to the open change request automatically.
