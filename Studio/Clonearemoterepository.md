---
description: Clone a remote Git repository from your Git provider or from its URL into a local folder, preferably one not synchronized with OneDrive or other cloud storage.
seoTitle: Clone a remote Git repository in Hackolade Studio
image: lib/Workgroup clone.png
---
# Clone a remote repository

You may skip this page if you already have a local copy of the remote repository.

If you don't have one yet, clone the repository first, from the desktop app of Hackolade Studio. There are two ways:

- [from the URL of the repository](<https://hackolade.com/help/Clonearemoterepository.html#Clone%20from%20a%20URL>), if you already have it;
- [from the list of repositories of your Git provider](<https://hackolade.com/help/Clonearemoterepository.html#Clone%20from%20your%20Git%20provider>), if you don't have the URL at hand.

You find the URL of a repository on the website of your Git provider, on the page of that repository. With the list of your Git provider, Hackolade Studio shows the repositories of your account, so you don't need to look for the URL.

> [!IMPORTANT]
> We strongly suggest to **avoid** cloning your repo in a folder which is synchronized with the cloud (OneDrive, Google Drive, iCloud, Dropbox, etc...) The sync mechanism may cause perverse performance effects and sometimes conflicts with the Git processes.

## Clone from a URL

You may clone any remote repository from its URL, with any Git provider.

To clone from a URL:

1. Open the Repository context, for example with **Repository > Open Repository Context** or Ctrl+G (Cmd+G on macOS). You may also click its icon in the Context bar on the left, or move up or down in the Context bar with Ctrl+Up or Ctrl+Down (Cmd+Up or Cmd+Down on macOS).
2. In the **Source** drop-down of the top bar, select *URL*.
3. Provide the URL of the repository. HTTPS and SSH URLs are both supported.
4. Click **Clone**.
5. Select or create an empty local folder for the clone, anywhere on your computer. If the folder is not empty, Hackolade Studio shows an error message.
6. Provide the requested credentials if needed. Read more in [Git authentication](Authentication.md).

The top bar with *URL* selected as the source looks like this:

![Repository context with URL selected as the source, the repository URL field, and the Clone button](<lib/Workgroup clone.png>)

Hackolade Studio clones the repository into that folder, then opens the local clone:

![Workgroup explore files](<lib/Workgroup explore files.png>)

## Clone from your Git provider

When Hackolade Studio has a [connection to your Git provider](ConnecttoaGitprovider.md), it lists the repositories of your account, so you don't need to look for their URL.

To clone a repository from your Git provider:

1. In the Repository context, select your Git provider in the **Source** drop-down.
2. Select the repository in the **Repository** drop-down. You may type part of its name to filter the list.
3. Click **Clone with HTTPS**. To clone with SSH, click the arrow of that button, then **Clone with SSH**.
4. Select or create an empty local folder for the clone.

The **Clone with HTTPS** button and its menu look like this:

![Clone with HTTPS button next to the Repository drop-down, with its menu open on Clone with SSH and Browse](<lib/Workgroup remote repository clone button.png>)

Hackolade Studio clones the repository into that folder and opens the local clone, as for a clone from a URL.

This works with GitHub, GitHub Enterprise Server, GitLab, self-hosted GitLab, and Azure DevOps Repos. Bitbucket is not supported yet in this list, so [clone its repositories from their URL](<https://hackolade.com/help/Clonearemoterepository.html#Clone%20from%20a%20URL>) instead.

If you only want to open or review a data model, you don't need a clone. Click **Browse** in the menu of the same button to [work directly with the remote repository](Workingdirectlywitharemoterepo.md).
