---
description: Open and save Hackolade Studio data models directly in a remote Git repository, from the desktop or the browser, without a local clone.
seoTitle: Working directly with a remote Git repository
image: lib/Workgroup Git direct remote repo.png
---
# Working directly with a remote repo

Take a look at [this video](<https://community.hackolade.com/slides/slide/secure-browser-based-collaboration-68> "target=\"_blank\"") illustrating how easy it is to collaborate, using Hackolade Studio.

[Secure Browser Based Collaboration](<https://youtu.be/wO8A554HLpw> "video")

This simple access is available both in the desktop and browser deployments.

For occasional access, or to consult data models in read-only mode, you may access the central storage directly. You may also create or modify a data model in read-write mode, but you lose some benefits of the distributed nature of Git, such as advanced features, grouping changes to several files in sets, more flexible collaboration, offline access, and multiple backups.

![Workgroup Git direct remote repo](<lib/Workgroup Git direct remote repo.png>)

You may nevertheless:

- [open a data model](OpenmodelfromGitrepo.md) directly from a Git repository, after connecting to it, then browsing and searching for the data model;
- click a [shared data model link URL](SharemodellinkURL.md);
- [save a data model](SavemodeltoGitrepo.md), new or modified, to a Git repository;
- [submit changes for review](Submitforreview1.md) and [review change requests](Reviewchangerequests1.md) from the Repository context.

You or your organization must have purchased the Workgroup Edition, or the Workgroup upgrade option to the Professional Edition. This feature is not available in the Community, Personal, or Professional Editions. If you don't have the Workgroup Edition yet, you may contact us at [sales@hackolade.com](mailto:sales@hackolade.com?subject=Interested%20in%20Workgroup%20Edition).

With a Viewer Edition license seat, you may still view a data model in read-only mode, whether you open it with **File > Open From...** or with a shared data model link URL.

## Select a remote repository in the Repository context

In the Repository context, the **Source** drop-down at the top lists your Git providers next to the usual sources. In the desktop app, you find *This computer* and *URL* first, for local clones, then the Git providers you are connected to. In the browser app, only Git providers are listed, since the browser cannot work with a local clone.

> [!NOTE]
> Currently, you can select a remote repository hosted on GitHub (github.com), GitHub Enterprise Server, GitLab (gitlab.com), a self-hosted GitLab instance, or Azure DevOps Repos. Bitbucket Cloud and Bitbucket Data Center are not supported yet for remote repositories. If you have a connection to one of them, the **Source** drop-down lists it with the **Soon** label, and you cannot select it.

If you have no connection yet, click **Manage repository connections** at the bottom of the drop-down to create one. See [Connect to a Git provider](ConnecttoaGitprovider.md), then the page of your Git provider: [GitHub](GitHub.md), [GitLab](GitLab.md), or [Azure DevOps Repos](AzureDevOpsRepos.md). In the browser app, your GitHub Enterprise Server instance or self-hosted GitLab instance must accept requests from Hackolade Studio. This is generally the default; if the connection is rejected, see [Configure CORS headers](ConfigureCORSheaders.md).

To open a remote repository:

1. In the **Source** drop-down, select your Git provider: *GitHub* for github.com, *GitLab* for gitlab.com, *Azure DevOps* for Azure DevOps Repos, or *GitHub Server* or *GitLab Server* followed by the host name of your instance.
2. In the **Repository** drop-down, select the repository. You may type part of its name to filter the list:

![Repository drop-down filtered on the word workgroup, with the matching GitHub repositories](<lib/Workgroup remote repository dropdown.png>)

With GitLab, the **Repository** drop-down shows each project after its group and subgroups (or your user name), for example `retail/sales/customer-models`. With Azure DevOps Repos, it shows each repository after its organization and project, for example `retail/Sales/customer-models`.

Hackolade Studio opens the list of change requests of the repository:

![Repository context with a remote GitHub repository selected, its reduced left menu and the list of all pull requests](<lib/Workgroup remote repository selected.png>)

The connection to your Git provider is shown at the right of the top bar: click it to open the connection in the *Manage Repository Connections* dialog, for example to replace an expired token. While the connection is not valid, the **Repository** drop-down is hidden.

In the browser app, the **Browse** button is next to the **Repository** drop-down. In the desktop app, that button shows **Clone with HTTPS**, and its arrow opens a menu with **Clone with SSH** and **Browse**:

![Clone with HTTPS button next to the Repository drop-down, with its menu open on Clone with SSH and Browse](<lib/Workgroup remote repository clone button.png>)

Click **Browse** to open a data model of the selected repository. It opens the [Open From](OpenmodelfromGitrepo.md) screen on the default branch of that repository. **File > Open From...** also starts in the selected repository. You may still open a data model from another repository there, and the repository selected in the Repository context stays the same.

To work on a local copy of the selected repository, see [Clone a remote repository](<https://hackolade.com/help/Clonearemoterepository.html#Clone%20from%20your%20Git%20provider>).

The globe icon at the bottom of the left menu opens the repository on the website of your Git provider, in your browser.

## Features available with a remote repository

With a remote repository, Hackolade Studio does everything through the APIs of your Git provider, without Git commands. Some features are not available, and others are reached from elsewhere. The left menu of the Repository context and the **Repository** menu of the menu bar follow the source you select: as soon as you select a Git provider, and always in the browser app, they show the entries for a remote repository.

<table>
<colgroup><col style="width:19%"><col style="width:45%"><col style="width:36%"></colgroup>
<thead>
<tr>
<th>Feature</th>
<th>Local clone (desktop app)</th>
<th>Remote repository (browser and desktop apps)</th>
</tr>
</thead>
<tbody>
<tr>
<td>Open a data model of the repository</td>
<td><strong>File &gt; Open </strong>or <a href="Explorerepository.md">Explore repository</a> in the left menu</td>
<td><strong>File &gt; Open From...</strong> (<a href="OpenmodelfromGitrepo.md">Open model from Git repo</a>)</td>
</tr>
<tr>
<td>Save your changes to the repository</td>
<td><a href="Commitlocalchanges.md">Commit local changes</a>, <a href="Pullremotecommits.md">Pull remote commits</a> and <a href="Pushlocalcommits.md">Push local commits</a>, in the left menu or the <strong>Repository</strong> menu</td>
<td><strong>File &gt; Save To...</strong> (<a href="SavemodeltoGitrepo.md">Save model to Git repo</a>)</td>
</tr>
<tr>
<td>Solve conflicts</td>
<td><a href="Solveconflicts.md">Solve conflicts</a> in the left menu</td>
<td>When you save the data model (<a href="Solveconflicts1.md">Solve conflicts</a>)</td>
</tr>
<tr>
<td>Submit for review</td>
<td><a href="Submitforreview.md">Submit for review</a> in the left menu or the <strong>Repository</strong> menu</td>
<td><a href="Submitforreview1.md">Submit for review</a> in the left menu or the <strong>Repository</strong> menu</td>
</tr>
<tr>
<td>Check and review change requests</td>
<td><a href="Reviewchangerequests.md">Check pull requests</a> in the left menu</td>
<td><a href="Reviewchangerequests1.md">Check pull requests</a> in the left menu</td>
</tr>
<tr>
<td>Update an outdated change request</td>
<td><strong>Update</strong>, conflicts included</td>
<td><strong>Update</strong> (<strong>Rebase</strong> with GitLab), only when there are no conflicts</td>
</tr>
<tr>
<td>History, tags and stashes</td>
<td><a href="Explorehistory.md">History</a>, <a href="Exploretags.md">Tags</a> and <a href="Explorestashedchanges.md">Stashes</a> in the left menu</td>
<td>Not available</td>
</tr>
<tr>
<td>Other actions, such as merging branches</td>
<td><a href="Otheractions.md">Other actions</a> in the left menu</td>
<td>Not available</td>
</tr>
</tbody>
</table>

**Other actions** stays in the left menu for a remote repository, but shows a message instead of the actions. In the desktop app, it invites you to clone the repository to get access to more features, with the same **Clone with HTTPS** button. In the browser app, it invites you to use the desktop app.
