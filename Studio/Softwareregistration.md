---
description: Get, validate and release a Hackolade Studio license key, from the website or the application, online or offline.
seoTitle: Hackolade Studio license key registration
image: lib/License Status - request license key.png
---
# Software registration

***If you're using an older version of Hackolade Studio (v7.0.0 up to v8.13.8), consult*** [Previous Software Validation dialog](PreviousSoftwareValidationdialog.md) ***for the previous screenshots and process.***

After downloading Hackolade Studio Desktop, you need to obtain and validate an activation key before you can use the application, except for the Community Edition.

You can initiate the process of getting an activation key either from the website, or from inside the application. Once you have an activation key, it needs to be validated from the application.

> [!IMPORTANT]
> Your license key is a valuable asset and should be treated with care. Just like you would reclaim a laptop when someone leaves, you should do the same for our license keys. If you change computers or a user leaves the organization, take a moment to release the license key on the old PC before retiring it, so your license key can be validated again on a new machine. Many customers add to the exit checklist of team members the action of releasing the license key. All details are in [Transfer a license to a new computer](Transferalicensetoanewcomputer.md).

> [!IMPORTANT]
> The following domains must be whitelisted: [https://hackolade.com](<https://hackolade.com> "target=\"_blank\"") for version information, such as the check for application and plugin updates, and [https://quicklicensemanager.com](<https://quicklicensemanager.com/> "target=\"_blank\"") and its backup server [https://qlmdr.com](<https://qlmdr.com> "target=\"_blank\"") for license activation and validation.
>
> To install and update plugins from the Plugin Manager, also whitelist the GitHub domains where the plugins are hosted: `github.com`, `api.github.com`, `codeload.github.com` and `*.githubusercontent.com`. GitHub is not used for licensing. When plugins are preinstalled, and a [deployment policy](Deploymentpolicy.md) turns off plugin installation, Hackolade Studio does not need GitHub: if a request to GitHub is blocked, Studio continues with the installed plugins, and no message is shown. Access to GitHub remains needed if your data models are stored in Git repositories on GitHub.
>
> Also whitelist [https://hub.docker.com/u/hackolade](<https://hub.docker.com/u/hackolade> "target=\"_blank\"") for Docker CLI and Model Hub.

> [!WARNING]
> If you have an HTTP proxy server on your network, you may have to manually set in the application the proxy parameters. You will find more information on the [Network Proxy page](Networkproxy.md). In particular, in environments with proxies using SSL inspection (Zscaler, BlueCoat, etc.) it is critical that Hackolade Studio be whitelisted to connect properly with SSL/TLS protocols.

**Useful info when managing licenses for multiple users:** read [Managing multiple license keys and seats](Managingmultiplelicensekeysandse.md) if you're a license administrator and want to track who's using Hackolade licenses.

## Get a software license key

Starting with v7.0.0, the Community Edition no longer requires a license key. For the Community Edition, the experience is 100% friction-less: no license key, no sign up, no login. Just download the software and start to use use it. If you want to avoid seeing the License Status screen each time you start the application. Just click on the Continue for Free button in the Community Edition card.

![License validation - multiple trial license keys not accepted](<lib/License validation - multiple trial license keys not accepted.png>)

For obvious reasons, it is not possible to accumulate multiple 14-day free trial keys. Once your key has expired, you may take a subscription for the Edition of your choice, or choose to use the Community Edition for free. If you need more time, you may send an email to [helpdesk@hackolade.com](mailto:helpdesk@hackolade.com?subject=Request%20to%20extend%20validity%20of%20trial%20key), explaining the evaluation plans and timeline for your organization.

### from the website

Go to the [pricing page](<http://hackolade.com/pricing.html> "target=\"_blank\"") and choose the version you prefer (see [Editions](Editions.md) for more info). You will be directed to the Hackolade Store where you'll be guided through the checkout process. A license key will be generated and provided on screen and via email. You will need this key to access the application. Go to the validation step below for instructions.

### from the application

When you start Hackolade Studio, if there is no valid license key present, you are presented with this License Status screen, also available by clicking the key icon at the bottom of the context bar in the lower left-hand corner, or by going to Help > License Status:

![License Status - request license key](<lib/License Status - request license key.png>)

Choose your Edition and subscription plan. You will be directed to the Hackolade Store in your browser where you'll be guided through the checkout process. A license key will be generated and sent to you via email. You will need this license key to access the application.

## Validate your license key

If you have not downloaded Hackolade yet, please do so from the [download page](<http://hackolade.com/download.html> "target=\"_blank\"").

![License Status - validate license key](<lib/License Status - validate license key.png>)

Paste the license key received by email, or provided by your administrator. The license key has a format of multiple 5-character segment like XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX-XXXXX. Note that the dashes ("-") are cosmetic and optional. A proper license key with no dashes validates equally well.

The Identifier field is pre-populated with information fetched from your Operating System. This Identifier is important in the management of license keys.

Click the Validate button.

You must be connected to the Internet for the validation of your license key with Hackolade's license server. In some rare cases when your machine must be isolated from the Internet, you may use the offline validation process described below.

If the license key is successfully validated, the following message will briefly appear at the top of your screen.\
![License Status - license key validated](<lib/License Status - license key validated.png>)

The License Status screen can be accessed at any time by clicking the key icon at the bottom of the context bar in the lower left-hand corner, or by going to Help > License Status:

![License Status - status screen](<lib/License Status - status screen.png>)

## Release the license key from one computer to move to another

If you need to move your license key to another computer, you first need to release it on the machine where it is currently validated.

To release it, go to the option Help > License Status then click the Release key button.

As of this moment, you can no longer use Hackolade Studio on the original computer, unless you you re-register it, or switch back to the Community Edition.

Go to the other computer where you want to use Hackolade Studio and validate your license key using the instructions above 'Validate your license key'

## Offline validation

We strongly advise against the offline activation of license seats for individual users. This feature is there in case of bastion instances of the CLI running in Docker. When used by individuals, it makes license management nearly impossible because it is nearly impossible to identify which machine uses which seats. Meaning that it is impossible to leverage 2 very real use cases:

1. Moving a seat from one machine to another, as illustrated in [Transfer a license to a new computer](Transferalicensetoanewcomputer.md)
2. And simply for an administrator to know which machine is using the application, as illustrated in [Managing multiple license keys and seats](Managingmultiplelicensekeysandse.md).

> [!IMPORTANT]
> Offline validation will NOT work for subscriptions or for floating (concurrent) licenses. This section is only for 14-day trial, and individual workstation licenses.

If the application cannot reach the Internet, the following dialog is displayed:

![Offline license activation - connection failu](<lib/Offline license activation - connection failu.png>)

If the machine does have access to the Internet, it is possible that a proxy setting is preventing the application from properly connecting, and you should follow the steps described in [Network proxy](Networkproxy.md).

There are legitimate reasons for the machine to be disconnected from the Internet, in which case you should follow the steps below.

By clicking on the link or the Send button, you will be directed in your browser to this page (or you should copy the URL so it could be used on a different computer with Internet access), with the fields pre-filled:\
![Offline license activation - web screen](<lib/Offline license activation - web screen.png>)

To manually access the above, you may also use the [offline activation web page](<https://quicklicensemanager.com/hackolade/QlmCustomerSite/qlmwebactivation.aspx> "target=\"_blank\"").

When you click the activate button, an XML file will be downloaded to your PC. With the application, choose the path and filename of the downloaded file:

![Offline license activation - choose file](<lib/Offline license activation - choose file.png>)

And the application should get activated. Do not modify anything in the downloaded file, or the activation will fail.

## Floating licenses

Floating licenses (a.k.a. *concurrent* licenses) work differently than workstation licenses. With floating licenses, Hackolade's cloud-based licensing server tracks the number of simultaneous users for a given floating license key. If the number of simultaneous users reaches the maximum number of seats for the license key, anyone who subsequently tries to start the software is denied access.

The application may be installed on a large number of computers, each with the same validated license key, but a maximum number of users are allowed at the same time, according to the number of seats purchased for that floating license key. For example, an organization has acquired a single floating license key for 20 seats. The application and validated license key are installed on 250 PCs. At any given time, only a maximum of 20 users will be allowed to use the application. If a 21st user attempts to open the application, access will be denied until a previous user exits the application and frees up a seat.

With ***individual workstation*** licenses, the license key is entered and validated by our Hackolade cloud-based licensing server when the application is first accessed. After that validation, the application no longer needs to access the licensing server. To be complete, each time the maintenance or the subscription expires, the application will again communicate with the licensing server to check if the contract has been renewed.

For **floating** licenses, the licensing server is contacted multiple times: each time the application is started, plus each time the application is exited. Assuming that the license key has been validated once for an application instance, each time the application is started, the licensing server is contacted to verify the availability of a seat. If a seat is available, it gets reserved on the licensing server with the unique UUID of the PC, and access is granted. If no seat is available, access is denied. Any seat granted when opening the application gets released upon exiting the application.

Offline use of the application is possible but requires to start the application so a seat can be granted **before** going offline, provided that a seat is indeed available. The seat will remain assigned until the application is exited while online.

> [!NOTE]
> In particular with floating licenses, it is strongly suggested to read and apply [Managing multiple license keys and seats](Managingmultiplelicensekeysandse.md) so a license administrator can track who's using Hackolade licenses and seats.

## Licenses on Virtual Machines (or physical computer accessed via RDP or equivalent)

As long as you validate and use Hackolade Studio with the same combination of host machine, remote machine, and login, there should be no issue. If any of these 3 parameters is different, access is blocked. In a VM environment, it is critical that the VM instance is persistent to ensure the stability of the 3-parameter combination.

> [!IMPORTANT]
> Installing Hackolade on a central computer (whether on a PC or a server, whether the machine is virtual or physical, and whether on premises or in the Cloud) does **not** change the terms of our [License Agreement](Licenseagreement.md). Specifically, that license metric is per "per seat", and that a license must be obtained for each device on or from which the Product is used or accessed. When the Product is accessed remotely across using Terminal Server, Remote Desktop, Windows App, virtual machine, Citrix, or an equivalent method, a separate Product license is required to be assigned to each device from which the application is accessed, i.e. not the virtual machine on which the Product is installed.

> [!IMPORTANT]
> Before you delete a user login on a VM, or delete an entire VM, make sure to release the Hackolade key(s) via Help > Software Key Validation > Release. This is the only way for you to free up the seats of that user, and make it available for another one.

**Reminder:** when installing Hackolade on a VM to share among multiple users, it is important to realize that licensing is not attached to just the machine, but to the combination of the machine where Hackolade is installed, a client workstation identification for the PC accessing the application, and the user login. As per the [EULA](Licenseagreement.md): "A license must be obtained for each device on or from which the Product is used or accessed."

Example: having 4 Hackolade users on a single VM is the equivalent of having 4 individual PCs running Hackolade from a licensing point of view: you need 4 license seats to be validated.

### VM configuration

> [!NOTE]
> It is critical that the VM setup is such that you access a **persistent** VM instance of the application. Non-persistent instances will cause license issues. See [Persistent VDI vs non-persistent VDI](<https://www.parallels.com/blogs/ras/persistent-vdi-vs-non-persistent/> "target=\"_blank\"") for a good discussion of persistent vs non-persistent (or stateless) VDI.

![Persistent vs non-persistent VDI](<lib/Persistent vs non-persistent VDI.png>)

Hackolade licensing is enforced through registration on our license server of a combination of unique identifiers, including the UUID of the computer where Hackolade is installed, a client workstation identification for the PC accessing the application, and the user login. Each unknown combination reserves one seat on our license server, until you reach the total number of seats purchased for the submitted license key.

While typically Windows installation does not require admin rights, if the directory where the software is to be installed requires admin rights, you may need the intervention of an administrator with elevated rights to execute the installation. The Hackolade installation should be made for "all users" of the central computer, if given the choice. Please refer to the section above for instructions on the installation process.

Once the software is installed centrally, each user login should be able to access its own instance of the application. Each user login on the central computer will be required to go through software key validation, following the steps outlined in [Validate your license key](<https://hackolade.com/help/Softwareregistration.html#Validate%20your%20license%20key>).

Given the way license seats are counted, it is important that identifiers remain stable. If your IT department configured VM infrastructure differently, it may be required for your IT department to adjust parameters in order to achieve stability.

#### Citrix

`ENABLE_DYNAMIC_CLIENT_NAME` should be left to `YES`\
Allows client name to be the same as the computer name. When you change the computer name, the client name changes too.\
• Yes (default) – Allows the client name to be the same as the computer name. Example, CitrixWorkspaceApp.exe `ENABLE_DYNAMIC_CLIENT_NAME=Yes`.\
• No - Does not allow the client name to be the same as the computer name. You must specify a value for the `CLIENT_NAME` property. Example, CitrixWorkspaceApp.exe `ENABLE_DYNAMIC_CLIENT_NAME=No`

Additional resources:\
[https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#identify-a-user-device](<https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#identify-a-user-device> "target=\"_blank\"")\
[https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#dynamic-client-name](<https://docs.citrix.com/en-us/receiver/windows/4-9/install/cfg-command-line.html#dynamic-client-name> "target=\"_blank\"")

#### VMWare

As per this VMWare [article, setup should generally be OK](<https://web.archive.org/web/20190819180754/https://pubs.vmware.com/workstation-9/index.jsp?topic=%2Fcom.vmware.ws.using.doc%2FGUID-533B2C4F-7BD5-41EB-8392-2B9FE687AE50.html> "target=\"_blank\""): "Each virtual machine has a universal unique identifier (UUID). The UUID is generated when you initially power on the virtual machine... Suspending and resuming a virtual machine does not trigger the process that generates a UUID... If you do not move or copy the virtual machine to another location, the UUID remains constant."

If it is not the case, maybe instructions in the [VMware Horizon documentation on virtual desktops](<https://docs.vmware.com/en/VMware-Horizon/2012/virtual-desktops/GUID-E12713D5-3530-422F-B265-B0F3FDD2041E.html> "target=\"_blank\"") will help your IT department configure appropriately.

## Reuse in the Browser your license key already validated in the Desktop

Remember that the Desktop deployment of Hackolade Studio remains the flagship product that includes all the features, depending on the license key. The Browser deployment is provided for convenience, particularly useful for read-only viewers, but, as explained in [Security-first browser deployment](Security-firstbrowserdeployment.md) and [Editions](Editions.md), not all the features are possible from the browser.

If you use both the browser and desktop deployments of Hackolade Studio on the same machine, it would be annoying if 2 license seats were necessary... Same user on the same machine, it seems logical that only a single license seat would be required. We recognize that, but finding a solution was technically quite challenging. This mutualization of the license key validation is possible starting with v8.3.2 and allows to reuse in the Browser the license key already validated in the Desktop for the same machine plus user combination (don't try it on virtual machines across different users ;-)...). This synchronization is NOT possible if your Desktop version is lower than v8.3.2.

> [!IMPORTANT]
> The synchronization of the license validation must be performed in a specific sequence. The license must be validated first in the Desktop, then synchronized from the Browser. If you originally validated the license in the Browser, and you decide that you now want to use the Desktop, then you must first release the license in the browser, then validate it in the Desktop, then synchronize from the Browser.

For security purposes, browsers are not allowed easy access to local drive resources without repeatedly asking for permission. This constraint prevents us from accessing the license information, originally created with the Desktop, directly from the Browser. A special process is therefore required.

> [!IMPORTANT]
> The synchronization only works for the default browser of your operation system. If you have multiple browsers on your machine, the synchronization will fail if started from another browser than your default browser. It also cannot be started from an incognito instance of your browser, or the license information will be lost as soon as you close the tab.

### License key reuse process

Assuming that you validated your license key with the Desktop, go to [https://studio.hackolade.com](<https://studio.hackolade.com> "target=\"_blank\"") to access the browser deployment of Hackolade Studio. Then go to Help > License Status, or click on the key icon in the lower left-hand corner of the screen.

The license screen should look similar to this image:

![Browser - 1 - License key reuse](<lib/Browser - 1 - License key reuse.png>)

Click the radio button "Yes" to the question "Do you already have a validated license key in Hackolade Studio Desktop?" Of course, we assume that you do indeed have Hackolade Studio Desktop installed on your machine, in version v8.3.2 or above, and with a validated license key.

The dialog changes to this screen, so you can click the button "Reuse license key from desktop app":

![Browser - 2 - License key reuse](<lib/Browser - 2 - License key reuse.png>)

When you click the button, a new browser tab opens with the following message:\
![Browser - 3 - License key reuse](<lib/Browser - 3 - License key reuse.png>)

Click the button "Open Hackolade", and the system starts Hackolade Studio Desktop to fetch the license key information.

If all goes well, the additional tab should flash this message before disappearing:\
![Browser - 4 - License key reuse](<lib/Browser - 4 - License key reuse.png>)

then return to the Welcome screen of the application. If you access again the License Status screen, you should see something like this, where the license key and license metadata is identical to that in your Desktop application:\
![Browser - 5 - License key reuse](<lib/Browser - 5 - License key reuse.png>)

### Troubleshooting

If no license key was validated in the Desktop, you will get this message:\
![Browser - 6 - License key reuse](<lib/Browser - 6 - License key reuse.png>)

If you get the message below, it is probably because the Desktop application could not be found on your machine, or that your Desktop version is not at least v8.3.2:\
![Browser - 7 - License key reuse](<lib/Browser - 7 - License key reuse.png>)

If you get this message, it is probably because you did not start the process from your default browser:

![Browser - 8 - License key reuse](<lib/Browser - 8 - License key reuse.png>)

## Obfuscate license key

Some organization wish to hide the license key from users so users cannot share the license key with others, or take it with them when they leave the organization. It is possible to validate the license key while hiding a significant portion from viewing on screen and in log files. But it requires for IT departments to execute, from a remote location, commands on the machine of a user (or user login on a VM) where the application has been installed (but the license key not yet validated.)

This capability is available for Hackolade Studio desktop deployments, Studio browser deployments, as well as for deployments combining desktop and browser on the same machine.

### Obfuscate license key in desktop deployment

Our [Command-Line Interface](CommandLineInterface.md) is required for this step. Your IT department needs to execute remotely on the user's machine (or user login in the case of a VM) the following command:

```bat
start /wait hackolade validateKey --key=<license key> --identifier=<computer identifier> --hideLicense=true
```

If the identifier contains spaces, it must be surrounded by double quotes (").

The license key appears in the License Status screen and relevant log files, but with the last section characters replaced by xxxxxx, thereby rendering useless the attempt to copy and paste the license key on another machine as our license server will reject the activation attempt.

### Obfuscate license key in browser deployment

Your IT department needs to execute remotely on the user's machine (or user login in the case of a VM) the following browser URL:

```text
start "" "https://studio.hackolade.com/init?key=<KEY>&uid=<identifier>&hideLicense=true"
```

> [!NOTE]
> The empty `""` is important when the URL is quoted, because `start` treats the first quoted argument as the window title. Possible spaces in the identifier are automatically encoded.

The license key appears in the License Status screen and relevant log files, but with the last section characters replaced by xxxxxx, thereby rendering useless the attempt to copy and paste the license key on another machine as our license server will reject the activation attempt.

On Mac, use the open "\<url>” command. And on Linux, use the xdg-open` command.`

### Obfuscate license key in combined desktop and browser deployment

For users requiring both Studio desktop and Studio Browser, you do not want to use more seats than the one for the Studio desktop.

Users must use the manual process described [above in this page](<https://hackolade.com/help/Softwareregistration.html#Reuse%20in%20the%20Browser%20your%20license%20key%20already%20validated%20in%20the%20Desktop>).

You might be tempted to reverse-engineer the logic and pass a command like below:

https://studio.hackolade.com/open-desktop?desktop_url_path=get-license&origin=https%3A%2F%2Fstudio.hackolade.com&token=\<uuid token>

But this will not work unless you are able to click on the browser security dialog:\
![Browser - 3 - License key reuse](<lib/Browser - 3 - License key reuse.png>)

So it is most likely preferable to just instruct the user to perform the manual sync as described above.
