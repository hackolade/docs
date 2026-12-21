---
description: "Install Hackolade Studio on Windows: verify the download, standard and silent installation, and corporate deployment."
seoTitle: Install Hackolade Studio on Windows
image: lib/Installation error - application running.png
---
# Windows

If you encounter any difficulty downloading or installing, please contact [helpdesk@hackolade.com](mailto:helpdesk@hackolade.com) and we will assist you through it

## Verifying the download

As some users might whether the download is legitimate, two independent verifications are available, and we encourage security teams to use them:

- Checksum: we publish a signed SHA-256 checksum file Hackolade-win64-setup-signed.SHASUM256.txt.asc alongside each installer. Compare it with the value returned by:

in Powershell

```powershell
Get-FileHash .\Hackolade-win64-setup-signed.exe -Algorithm SHA256
```

or at a Windows command prompt by

```bat
certutil -hashfile Hackolade-win64-setup-signed.exe SHA256
```

- Digital signature: right-click the installer, select Properties, then the Digital Signatures tab. The signature must include IntegrIT NV as signer, with a valid certificate chain and a timestamp. Azure Artifact Signing issues a new signing certificate every day, valid for three days only. Windows still accepts the signature after the certificate expires, because the timestamp shows that the file was signed while the certificate was valid.

In PowerShell, you can verify the checksum against the SHA-256 value in the file Hackolade-win64-setup-signed.SHASUM256.txt.asc :

```powershell
$exe = ".\Hackolade-win64-setup-signed.exe"
$asc = ".\Hackolade-win64-setup-signed.SHASUM256.txt.asc"
$expected = ([regex]'[A-Fa-f0-9]{64}').Match((Get-Content $asc -Raw)).Value
$actual   = (Get-FileHash $exe -Algorithm SHA256).Hash
if ($actual -eq $expected) { "MATCH: $actual" } else { "MISMATCH`n expected: $expected`n actual:   $actual" }
```

## Standard installation

The application is shipped as a signed .exe file with an installation wizard automatically placing the app in the proper folder and displaying the License Agreement and Release Notes. Windows installation does not require admin rights *(unless the installation is made to a directory requiring admin rights)* and does not write to the Windows Registry. However, in a corporate environment, you should contact your IT department. They can remotely access your computer and install the software for you. You should comply with the IT policy on non-approved software.

> [!NOTE]
> It is impossible to validate the license key for, or operate the Hackolade Studio software if Windows Group Policies are set to prevent access to the Command Prompt. Please consult [this article](ErrormessagespawnUNKNOWN.md) for additional information.

> [!WARNING]
> Do NOT install Hackolade in the AppData directory. You should select either Program Files, or C:\\Hackolade or some other place where you have Write rights. AppData is for application *data*, not application *programs*.

![Installation error - AppData folder](<lib/Installation error - AppData folder.png>)

> [!IMPORTANT]
> Do NOT install a new version of Hackolade while the application is running. All instances of the application must be closed for the upgrade to proceed properly. Please refer to [Windows access denied error during upgrade](Windowsaccessdeniederrorduringup.md) if you get an error such as this one:

![Installation error - application running](<lib/Installation error - application running.png>)

The installer and `Hackolade.exe` are signed by IntegrIT NV with Azure Artifact Signing, the code signing service of Microsoft. Microsoft verified the identity of IntegrIT NV before it issued certificates to the company. The User Account Control (UAC) prompt displayed below shows IntegrIT NV as the verified publisher.

After downloading the application from our [download page](https://hackolade.com/download.html), double-click on the downloaded .exe file and the wizard will start. You will first see the publisher verification dialog letting you check the authenticity of the download signed by Hackolade's parent company IntegrIT NV.

![Windows install - publisher verification](<lib/Windows install - publisher verification.png>)

The wizard starts with a Welcome page stating the version number about to be installed\
![Windows install - Welcome page](<lib/Windows install - Welcome page.png>)

You need to approve the License Agreement to proceed:\
![Windows install - License Agreement](<lib/Windows install - License Agreement.png>)

A default installation folder is proposed, which may be changed if you wish:\
![Windows install - destination folder](<lib/Windows install - destination folder.png>)

> [!IMPORTANT]
> If you decide to install in a different folder, make sure to use a sub-folder such as /Hackolade (or /HCK or whatever.) The installer always first starts by erasing the content of that folder prior to un-archiving our software and its dependencies into that sub-folder. If you install the software into a folder that already has content, beware that that content will get erased if you do not install in a specific sub-folder.

> [!IMPORTANT]
> Do NOT store data models with the application, as those models would be erased with an upgrade.

> [!WARNING]
> Do NOT install Hackolade in the AppData directory. You should select either Program Files as suggested, or C:\\Hackolade or some other place where you have Write rights. AppData is for application *data*, not application *programs*.

After a couple of additional prompt, the installation process will start. At the end, you will be able to consult the release note, and automatically start the application.

## Ensure that Hackolade Studio has the proper rights on your local drive

Hackolade Studio must be able to write on your local drive: to save data model files, to preserve parameters, to install plugins, etc. While you, as a user may have the rights to folders on your local drive, it is possible that some environments limit the rights of our application. It can be due to virtualization or sandboxing setup or most likely an anti-virus software. In particular, aggressive Windows Defender settings may prevent the application to operate properly, resulting in error messages like these:

![Plugins - Virus Threat Protection error](<lib/Plugins - Virus Threat Protection error.png>)

EPERM: operation not permitted, rename...

![Anti-virus EPERM error](<lib/Anti-virus EPERM error.png>)\
EBUSY; resource busy or locked, open...

![Anti-virus EBUSY error](<lib/Anti-virus EBUSY error.png>)

If your anti-virus is Windows Defender, you, or your IT department, can create an exclusion in Windows Defender. Follow these steps:\
**Open Windows Security:**

- Press the **Windows key + I** to open Settings.
- Select "Privacy & Security."
- Click on "Windows Security" in the left sidebar.

**Access Virus & Threat Protection Settings:**

- In the Windows Security window, click on "Virus & threat protection."

![Plugins - Virus Threat Protection](<lib/Plugins - Virus Threat Protection.png>)

**Manage Settings:**

- Under the "Virus & threat protection settings" section, click on "Manage settings."

![Plugins Windows Defender Manage settings](<lib/Plugins Windows Defender Manage settings.png>)

**Add or Remove Exclusions:**

- Scroll down to the bottom, to the "Exclusions" section.
- Click on "Add or remove exclusions."

![Plugins Windows Defender add exclusion](<lib/Plugins Windows Defender add exclusion.png>)

**Add a Folder Exclusion:**

- Click on "Add an exclusion."
- Choose "Folder" from the drop-down menu.

If you get the message that you don't have the permission to create this exclusion, you will need for your IT Security team to access your machine and allow this operation. Or ask them to perform it for you.

![Plugins - Windows Defender no permission](<lib/Plugins - Windows Defender no permission.png>)

**Specify the Folder Path:**

- Navigate to the folder **C:\\Users\\%username%\\.hackolade** and select it;
- also Navigate to the folder **C:\\Users\\%username%\\AppData\\Roaming** and select it.

![Plugins Windows Defender add folder path](<lib/Plugins Windows Defender add folder path.png>)

**Save Changes:**

- Save your changes.

This exclusion tells Windows Defender not to scan or interfere with files and processes within the specified folder. Hackolade Studio should now have the necessary WRITE or EXECUTE permissions in the specified directory.\
Remember to replace **%username%** in the folder path with the actual username. After making these changes, the application should be able to operate in the specified directory without being blocked by Windows Defender.

## Windows App Control

If your organization uses App Control for Business, formerly Windows Defender Application Control (WDAC), in enforced mode, Windows checks each program file loaded by Hackolade Studio. These files are: the executable, the DLL files, and the native modules (the `.node` files.)

Windows blocks a file if not specifically allowed by the Windows App Control policy. When one of the native modules is blocked, Hackolade Studio cannot properly run some operations, like the license key validation for example. Windows keeps a log of blocked files with event ID 3077 in the Event Viewer, under **Applications and Services Logs** > **Microsoft** > **Windows** > **CodeIntegrity** > **Operational**.

Your IT department needs to implement one rule for the proper operation of Hackolade Studio.

### Allow IntegrIT NV as publisher

`Hackolade.exe` and the installer are signed by IntegrIT NV with Azure Artifact Signing. Create a rule **at the Publisher level** with these values:

| Field | Value |
| --- | --- |
| Issuing certificate | Microsoft ID Verified Code Signing PCA 2021 |
| Publisher | IntegrIT NV |

You may restrict to trust only the certificates that Microsoft issues to IntegrIT NV, by adding the EKU `1.3.6.1.4.1.311.97.486946512.494158411.441116830.860476801` to the rule. Every certificate used to sign Hackolade Studio references this value.

> [!WARNING]
> Do not create the rule at the *Leaf Certificate level*. Azure Artifact Signing issues a new signing certificate every day, so a rule on a single certificate would not allow other versions of Hackolade Studio.

### Versions before v9.1.0

From v9.1.0, the DLL files and the native modules installed with Hackolade Studio are also signed by IntegrIT NV, so the publisher rule will apply, no matter the installation folder. The file `d3dcompiler_47.dll` already contains a Microsoft signature. In earlier versions, only the Hackoalde.exe executable was signed, which made it possible for Windows App Control to block some DLL files and native modules. Upgrade to v9.1.0 or later to avoid having to create other rules for these files.

Your antivirus may also need exclusions for the folders of Hackolade Studio, as described in [Ensure that Hackolade Studio has the proper rights on your local drive](<https://hackolade.com/help/Windows.html#Ensure%20that%20Hackolade%20Studio%20has%20the%20proper%20rights%20on%20your%20local%20drive>).

## Silent installation

**Important license note:** by installing, you accept the [license agreement](Licenseagreement.md) for the application, even if the silent installation does not prompt you.

The installation program also supports silent mode for command-line installations, with the following arguments:

<table style="width:100%">
<colgroup><col style="width:23%"><col style="width:77%"></colgroup>
<tbody>
<tr>
<td><strong>/SILENT</strong></td>
<td>Runs the installer in silent mode (The progress window is displayed)</td>
</tr>
<tr>
<td><strong>/VERYSILENT</strong></td>
<td>Very silent mode. No windows are displayed.</td>
</tr>
<tr>
<td><strong>/SUPPRESSMSGBOXES</strong></td>
<td>Suppress message boxes. Only has an effect when combined with '/SILENT' and '/VERYSILENT'.</td>
</tr>
<tr>
<td><strong>/NOCANCEL</strong></td>
<td>Disables canceling the installation process.</td>
</tr>
<tr>
<td><strong>/DIR="x:\dirname"</strong></td>
<td>Overrides the default install directory.</td>
</tr>
</tbody>
</table>

*Example:*\
Silently install the program, suppress message boxes, and install in a user directory instead of the default.

```bat
Hackolade-win64-setup-signed.exe /VERYSILENT /SUPPRESSMSGBOXES /DIR="C:/Users/%username%/Hackolade"
```

## Corporate deployments - how to prevent checks for application updates?

See more details in [Deployment policy](Deploymentpolicy.md).

## Chocolatey

[Chocolatey](<https://chocolatey.org/> "target=\"_blank\"") is a package installer for Windows. You may read this excellent [overview of Chocolatey](<https://www.codemag.com/article/1901051/Chocolatey-on-Windows> "target=\"_blank\"") if you're not already familiar with it. Chocolatey must be installed and runs exclusively in Powershell.

An official Hackolade Studio package has been submitted for review, which is [available here](<https://community.chocolatey.org/packages/hackolade-studio> "target=\"_blank\"").

When first installing Hackolade Studio, run this Powershell command:

*choco install hackolade-studio --version=\<version>*

where \<version> should be replaced with the version number (without the v prefix) of your choice, typically the latest, as visible on our [download page](<https://hackolade.com/download.html> "target=\"_blank\"").

Later, to upgrade to the latest version, as we release every week, run this command:

*choco upgrade hackolade-studio*

**Important license note:** by installing or upgrading, you accept the [license agreement](Licenseagreement.md) for the application, even if the silent installation does not prompt you.

> [!IMPORTANT]
> You cannot install or upgrade if the application is opened at the same. Make sure to exit all Hackolade Studio instances prior to running the choco commands if you want to avoid this type of error message:

*WARNING: User (you) canceled the installation.*\
*ERROR: Running \["C:\\Users\\%username%\\AppData\\Local\\Temp\\chocolatey\\hackolade-studio\\\<version>\\Hackolade-win64-setup-signed.exe" /VERYSILENT /SUPPRESSMSGBOXES /NORESTART /SP- \] was not successful. Exit code was '5'. Exit code indicates the following: User (you) canceled the installation..*\
*The install of hackolade-studio was NOT successful.*\
*Error while running 'C:\\ProgramData\\chocolatey\\lib\\hackolade-studio\\tools\\chocolateyinstall.ps1'.*\
*See log for details.*\
*Chocolatey installed 0/1 packages. 1 packages failed.*\
*See the log for details (C:\\ProgramData\\chocolatey\\logs\\chocolatey.log).*

## Licenses on Virtual Machines (or physical computer accessed via Remote Desktop Installations \[RDP\] or equivalent)

As long as you validate and use Hackolade Studio with the same combination of host machine, remote machine, and login, there should be no issue. If any of these 3 parameters is different, access is blocked. In a VM environment, it is critical that the VM instance is persistent to ensure the stability of the 3-parameter combination.

> [!IMPORTANT]
> Installing Hackolade on a central computer (whether on a PC or a server, whether the machine is virtual or physical, and whether on premises or in the Cloud) does **not** change the terms of our [License Agreement](Licenseagreement.md). Specifically, that license metric is per "per seat", and that a license must be obtained for each device on or from which the Product is used or accessed. When the Product is accessed remotely across using Terminal Server, Remote Desktop, Windows App, virtual machine, Citrix, or an equivalent method, a separate Product license is required to be assigned to each device from which the application is accessed, i.e. not the virtual machine on which the Product is installed.

> [!IMPORTANT]
> Before you delete a user login on a VM, or delete an entire VM, make sure to release the Hackolade key(s) via Help > Software Key Validation > Release. This is the only way for you to free up the seats of that user, and make it available for another one.

**Reminder:** when installing Hackolade on a VM to share among multiple users, it is important to realize that licensing is not attached to just the machine, but to the combination of the machine where Hackolade is installed, a client workstation identification for the PC accessing the application, and the user login. As per the [EULA](Licenseagreement.md): "A license must be obtained for each device on or from which the Product is used or accessed."

Example: having 4 Hackolade users on a single VM is the equivalent of having 4 individual PCs running Hackolade from a licensing point of view: you need 4 license seats to be validated.

### VM configuration

> [!NOTE]
> It is critical that the VM setup is such that you access a **persistent** VM instance of the application. Non-persistent instances will cause license issues. See [this article](<https://www.parallels.com/blogs/ras/persistent-vdi-vs-non-persistent/> "target=\"_blank\"") for a good discussion of persistent vs non-persistent (or stateless) VDI.

![Persistent vs non-persistent VDI](<lib/Persistent vs non-persistent VDI.png>)

Hackolade licensing is enforced through registration on our license server of a combination of unique identifiers, including the UUID of the computer where Hackolade is installed, a client workstation identification for the PC accessing the application, and the user login. Each unknown combination reserves one seat on our license server, until you reach the total number of seats purchased for the submitted license key.

While typically Windows installation does not require admin rights, if the directory where the software is to be installed requires admin rights, you may need the intervention of an administrator with elevated rights to execute the installation. The Hackolade installation should be made for "all users" of the central computer, if given the choice. Please refer to the section above for instructions on the installation process.

Once the software is installed centrally, each user login should be able to access its own instance of the application. Each user login on the central computer will be required to go through software key validation, following the steps outlined in [Software registration](Softwareregistration.md).

Given the way license seats are counted, it is important that identifiers remain stable. If your IT department configured VM infrastructure differently, it may be required for your IT department to adjust parameters in order to achieve stability.

#### Citrix

ENABLE_DYNAMIC_CLIENT_NAME should be left to YES\
Allows client name to be the same as the computer name. When you change the computer name, the client name changes too.\
• Yes (default) – Allows the client name to be the same as the computer name. Example, CitrixWorkspaceApp.exe ENABLE_DYNAMIC_CLIENT_NAME=Yes.\
• No - Does not allow the client name to be the same as the computer name. You must specify a value for the CLIENT_NAME property. Example, CitrixWorkspaceApp.exe ENABLE_DYNAMIC_CLIENT_NAME=No

Additional resources:\
[https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#identify-a-user-device](<https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#identify-a-user-device> "target=\"_blank\"")\
[https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#dynamic-client-name](<https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#dynamic-client-name> "target=\"_blank\"")

#### VMWare

As per this VMWare [article, setup should generally be OK](<https://web.archive.org/web/20190819180754/https://pubs.vmware.com/workstation-9/index.jsp?topic=%2Fcom.vmware.ws.using.doc%2FGUID-533B2C4F-7BD5-41EB-8392-2B9FE687AE50.html> "target=\"_blank\""): "Each virtual machine has a universal unique identifier (UUID). The UUID is generated when you initially power on the virtual machine... Suspending and resuming a virtual machine does not trigger the process that generates a UUID... If you do not move or copy the virtual machine to another location, the UUID remains constant."

If it is not the case, maybe instructions in [this article](<https://docs.vmware.com/en/VMware-Horizon/2012/virtual-desktops/GUID-E12713D5-3530-422F-B265-B0F3FDD2041E.html> "target=\"_blank\"") will help your IT department configure appropriately
