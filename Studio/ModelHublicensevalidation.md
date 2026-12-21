---
description: Activate the license of your Model Hub after the installation, and validate your own license key the first time you open the Model Hub.
seoTitle: Hackolade Model Hub license validation
image: lib/Hub end user license status screen.png
---
# Model Hub license validation

The Model Hub uses two kinds of license keys, both provided to your procurement department or Hackolade license administrator when Hackolade processes your original or renewal purchase:

- The **instance license key** lets your Model Hub server work. The Model Hub admin needs validate it once, right after the installation.
- Each user has their own **user license key**: a Viewer, Workgroup or Ultimate license key with the Model Hub option. Each user enters it in their browser the first time they open the Model Hub.

> [!IMPORTANT]
> Instance license keys and user license keys are not interchangeable.  Make sure to use the right key in the right place.

Your **hostname** is the address of your Model Hub, for example `hck.example.com`, as registered with our helpdesk in the [Model Hub prerequisites](<https://hackolade.com/help/ModelHubprerequisites.html#1.%20Register%20your%20hostname%20with%20our%20helpdesk>).

Different use cases are described below.  Follow the corresponding steps. A license key alone does not limit who can open your Model Hub: [Who can open your Model Hub](<https://hackolade.com/help/Authentication1.html#Who%20can%20open%20your%20Model%20Hub>) explains how to do that.

## Activate your Model Hub instance after installation

This section is for the Model Hub administrator. Assuming that you have successfully gone through the [prerequisites](ModelHubprerequisites.md) and [installation steps](Installandstarttheserver.md), check that:

- you have the instance license key, provided when your purchase order was processed. If you do not have it, you should ask your procurement department or the Hackolade license administrator;
- you specified to our helpdesk, and it has confirmed your hostname, for example `https://hck.example.com`, as described in the [Model Hub prerequisites](<https://hackolade.com/help/ModelHubprerequisites.html#1.%20Register%20your%20hostname%20with%20our%20helpdesk>).

To activate the Model Hub:

1. In your browser, go to `https://<your hostname>/admin`, for example `https://hck.example.com/admin`. Use the hostname that you registered with our helpdesk.
2. In the **System** section, click **Backend license**.
3. In **Validation mode**, leave **Online** selected.
4. In **License key**, paste the license key of the instance.
5. In **Identifier**, enter a name for this server, for example `Model Hub production`. The identifier only helps your organization recognize this server in its list of license keys.
6. Click **Validate license**.

> [!IMPORTANT]
> Include `/admin` in the address. If you open `https://hck.example.com` without it, the Model Hub would first ask for *user* license key.

The activation is done when the **Current** section shows your license key, `Hub backend license` in **Edition & features**, and the number of days left in **License status**:

![Backend license page of the Model Hub Admin panel](<lib/Hub instance license status screen.png>)

The Model Hub keeps the license in its database, so you do not need to enter it again after a restart or an [upgrade](UpgradetheModelHub.md). Once a day, the server also checks the license with the Hackolade licensing servers `hackolade.com`, `quicklicensemanager.com`, and `qlmdr.com`. This daily check picks up changes to your license, such as a renewal, so keep those sites reachable from the server. If the server cannot reach them, the Model Hub keeps working with the license it has until that license expires. If your organization does not let the server reach them at all, use [offline activation](<https://hackolade.com/help/ModelHublicensevalidation.html#Activate%20a%20Model%20Hub%20instance%20with%20no%20access%20the%20internet>) instead.

> [!WARNING]
> Until sign-in is configured, anyone who can reach your hostname could open the Admin panel, without any license key. If you have not configured sign-in yet, do it now, as described in [Authentication](Authentication1.md).

To use the Model Hub yourself, you also need your own user license key, as described in [Open the Model Hub for the first time](<https://hackolade.com/help/ModelHublicensevalidation.html#Open%20Model%20Hub%20as%20a%20user%20for%20the%20first%20time>). The license key of the instance does not let a person use the Model Hub or Hackolade Studio.

If the activation fails, [Model Hub installation troubleshooting](<https://hackolade.com/help/ModelHubinstallationtroubleshooting.html#The%20page%20loads,%20but%20the%20license%20check%20fails>) lists what to check, and [If you see one of these messages](<https://hackolade.com/help/ModelHublicensevalidation.html#If%20you%20see%20one%20of%20these%20messages>) explains each message.

## Activate a Model Hub instance with no access the internet

Some organizations do not let their servers reach the internet. Ask your infrastructure team whether the Model Hub server can reach `hackolade.com`, `quicklicensemanager.com`, and `qlmdr.com` over HTTPS. If it cannot, activate the Model Hub with a license file instead. You download that file from a computer that has internet access, such as your own workstation.

To activate the Model Hub with a license file:

1. In your browser, go to `https://<your hostname>/admin`, then click **Backend license** in the **System** section.
2. In **Validation mode**, select **Offline**.
3. Enter the license key of the instance and an identifier, then click **Generate activation link** and transfer it to a PC with internet access.
4. Open the **Activation URL** in a browser that has internet access. Click **Open in new tab**, or click **Copy URL** and paste the address in another browser.
5. On the Hackolade licensing site, activate the key. Your browser downloads a license file in XML format. Do not change anything in this file, or the activation will fail.
6. Back on the **Backend license** page, click **Browse** in **License file (XML)**, and choose the downloaded file.
7. Click **Activate with license file**.

The license file only works on the Model Hub that generated the activation link. If the Model Hub shows "This license file was not issued for this Model Hub server", generate a new activation link on this Model Hub, and download a new file.

You will need to contact [our helpdesk](mailto:helpdesk@hackolade.com?subject=Model%20Hub%20instance%20offline%20validation) in some situation so that they can release the seat of your license key before you can generate a new activation link:

- the computer ID of your Model Hub has changed since a previous activation, for example because your infrastructure team needs to move the Model Hub to a new machine;
- when your license expired, and you renewed it.  The new license file in XML format will include the new expiration date.

## Open Model Hub as a user for the first time

This section is for every user of the Model Hub. Before you start, you need:

- your user license key, from the Hackolade licenses administrator in your organization
- the address of your Model Hub, for example `https://hck.example.com`

If Hackolade Studio Desktop is installed on your computer with a validated license key, follow [Open Model Hub when Hackolade Studio Desktop is on your computer](<https://hackolade.com/help/ModelHublicensevalidation.html#Open%20Model%20Hub%20as%20a%20user%20when%20Hackolade%20Studio%20Desktop%20is%20on%20your%20computer>) instead. That way your license key uses a single seat.

To validate your license key:

1. Open the address of your Model Hub, for example `https://hck.example.com/hub`, in an ordinary browser window, not in a private or guest window. Browsers delete the validation when you close a private window.
2. If your organization has configured sign-in, sign in with your work account.
3. On the page "Hackolade requires a license key", leave **No** selected for **Do you already have a validated license key in Hackolade Studio Desktop?**
4. In **License key**, paste your license key.
5. Click **Validate license key**.

The Model Hub then opens the page that you asked for. Your browser keeps the validation, so you do not validate your key again in this browser. Hackolade Studio in the browser, opened at the same hostname, uses the same validation.

To see your license later, open the menu and click **License status**:

![License page of a Model Hub user](<lib/Hub end user license status screen.png>)

Your browser checks your license key directly with the Hackolade licensing servers `hackolade.com`, `quicklicensemanager.com`, and `qlmdr.com`. Most networks allow this. If the validation fails with a message about the licensing server or a proxy, ask your IT team to whitelist these sites.

With a floating license key, your seat stays in use while any tab of the Model Hub or of Hackolade Studio in the browser is open. Close all these tabs to free your seat for a colleague. The [Model Hub FAQs](<https://hackolade.com/help/ModelHubFAQs.html#Our%20license%20key%20is%20floating.%20Will%20it%20also%20work%20with%20the%20Hub?>) provide more detail.

## Open Model Hub as a user when Hackolade Studio Desktop is on your computer

If Hackolade Studio Desktop is installed on your computer with a validated license key, reuse that validation in the Model Hub. If you paste the same license key in the Model Hub instead, it uses a second seat.

To reuse the license key of Hackolade Studio Desktop:

1. Open the address of your Model Hub in your default browser, the one that your computer uses to open links. Use an ordinary window, not a private or guest window.
2. If your organization has configured sign-in, sign in with your work account.
3. On the page "Hackolade requires a license key", select **Yes** for **Do you already have a validated license key in Hackolade Studio Desktop?**
4. Click **Reuse license key from desktop app**.
5. In the tab that opens, click **Open Hackolade**. Hackolade Studio Desktop starts and sends your license to the browser.

The Model Hub then uses the same seat as Hackolade Studio Desktop. If a message appears instead, [Reuse in the Browser your license key already validated in the Desktop](<https://hackolade.com/help/Softwareregistration.html#Reuse%20in%20the%20Browser%20your%20license%20key%20already%20validated%20in%20the%20Desktop>) explains each one.

## Move your Model Hub user license to another machine

Your license key validation generally remains in the browser. To use your seat on another machine, or before you hand back your computer, you must first release it:

1. In the Model Hub, open the menu and click **License status**.
2. Click **Release key**.

On the other machine, follow [Open the Model Hub for the first time](<https://hackolade.com/help/ModelHublicensevalidation.html#Open%20Model%20Hub%20as%20a%20user%20for%20the%20first%20time>).

## Move you Model Hub instance to another server, or retire it

This section is for the Model Hub administrator. The instance license is stored in the Model Hub database. If your infrastructure team moves the Model Hub to another server and keeps the same database, the license moves with it, and you have nothing to do.

If your infrastructure team gives the Model Hub a new database, or if you retire the Model Hub, release the key first:

1. Go to `https://<your hostname>/admin`, then click **Backend license** in the **System** section.
2. In the **Current** section, click **Release key**.

From then on, your users cannot use this Model Hub. On the new Model Hub, follow [Activate your Model Hub after the installation](<https://hackolade.com/help/ModelHublicensevalidation.html#Activate%20your%20Model%20Hub%20instance%20after%20installation>).

> [!NOTE]
> If you activated the Model Hub with a license file, releasing the key is not enough. Contact [our helpdesk](mailto:helpdesk@hackolade.com?subject=Model%20Hub%20instance%20offline%20validation) so that they free the seat, before you generate an activation link on the new Model Hub.

## Renew a license before it expires

Starting 14 days before the license of the instance expires, a banner at the top of the Model Hub shows the expiration date to every user. You Hackolade license administrator must contact Hackolade to renew the license before that date.

If you activated the Model Hub with a license file and you renew the license after it expired, contact [our helpdesk](mailto:helpdesk@hackolade.com?subject=Model%20Hub%20instance%20offline%20validation) so that they free the seat. Then activate the Model Hub again, as described in [Activate a Model Hub server that cannot reach the internet](<https://hackolade.com/help/ModelHublicensevalidation.html#Activate%20a%20Model%20Hub%20instance%20with%20no%20access%20the%20internet>).

The same applies to user license keys: starting 14 days before your own license key expires, a banner shows its expiration date. Ask the person who manages Hackolade licenses in your organization to renew it.

## If you see one of these messages

Each message below tells you what is wrong, and what to do:

- **"Model Hub is unavailable"**: the license of the instance is missing or no longer valid. Ask the Model Hub administrator to [activate the Model Hub](<https://hackolade.com/help/ModelHublicensevalidation.html#Activate%20your%20Model%20Hub%20instance%20after%20installation>).
- **"This license does not include the Hub backend feature"**: the key entered on the **Backend license** page is not the license key of the instance, for example because it is a user license key. Use the instance license key provided when your purchase order was processed.
- **"The license being used doesn't allow access to the Hub"**: your user license key does not include the Model Hub option. Ask your Hackolade licenses administrator for a key that includes it.
- **"This license file was not issued for this Model Hub server"**: the license file comes from an activation link generated on another Model Hub. Generate a new activation link on this Model Hub, and download a new file, as described in [Activate a Model Hub server that cannot reach the internet](<https://hackolade.com/help/ModelHublicensevalidation.html#Activate%20a%20Model%20Hub%20instance%20with%20no%20access%20the%20internet>).
- **"Failed to reach the licensing server"**, or a message about a proxy: your computer cannot reach `hackolade.com`,  `quicklicensemanager.com`, and `qlmdr.com`. Ask your IT team to allow these two sites.
- **"Your browser seems to be in private (or guest) mode"**: close the window, and open the Model Hub in an ordinary browser window.
