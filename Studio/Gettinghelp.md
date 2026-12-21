---
description: "Support options for Hackolade Studio: eLearning, online manual with Ask AI, helpdesk tickets, response times and SLA."
seoTitle: Getting help with Hackolade Studio
image: lib/Zendesk signin.png
---
# Getting help

The different options currently available are:

- [eLearning platform](https://community.hackolade.com/slides/all) with self-paced tutorials
- Read the online [manual](<http://hackolade.com/help> "target=\"_blank\"") and use the search box to find a topic. In the search box, you may invoke `Ask AI`, a conversational search feature that turns your natural-language question into a synthesized answer based on the documentation pages. It combines retrieval/search with an LLM, rather than only returning keyword-matched links.
- Watch these short [videos](<http://hackolade.com/videos.html> "target=\"_blank\"")
- Send an [email](mailto:helpdesk@hackolade.com) to open a ticket with our helpdesk at [helpdesk@hackolade.com](mailto:helpdesk@hackolade.com?subject=Hackolade%20Studio%20question)

Alternatively, you can create a notebook in Google's [NotebookLM](<https://notebooklm.google.com/> "target=\"_blank\""), and include these 3 sources:\
[https://hackolade.com](https://hackolade.com)\
[https://hackolade.com/help](https://hackolade.com/help)\
[https://community.hackolade.com/slides/all](https://community.hackolade.com/slides/all)\
then you may ask any Hackolade-related questions.

## When opening a ticket

When you contact our helpdesk, please include as much relevant context as possible in your initial message rather than holding back information until later. Providing details about your goal, environment, recent changes, error messages, and what you have already tried allows us to understand your situation quickly and accurately.

When key context is missing, we often need to ask several follow-up questions, which slows down the process and can lead to misunderstandings or incomplete solutions. Sharing the full picture upfront helps us diagnose the issue faster, avoid unnecessary back-and-forth, and get you to a solution more efficiently.

At Hackolade, we release a new version of the software every single week with new enhancements. Prior to opening a ticket, it is best to be running a recent, if not current version of the software.

Please share precise and complete information in order to speed up troubleshooting and resolution:

- **context:** briefly describe what you’re trying to do, your environment (OS, software version), and whether the issue affects all users or specific ones.
- **steps to reproduce:** list the different steps leading to the error message, and ideally provide the data model file. If necessary, you may mask information in the model file with File > Save Obfuscated As…
- **current behavior:** describe what happened. In most case, it is useful to provide screenshots or a short movie capture.
- **expected behavior:** explain what result or output you would expect for the operation. In some cases, it may help to illustrate with a mockup.
- **additional information :** provide other details that might help with troubleshooting and a speedy response to your request.
- **log files:** information from the application logs can be immensely helpful for our development team to diagnose and resolve the issue, ideally captured immediately after the issue occurred.

### Log files location

#### Studio desktop

Some of our log files get reset with every restart of the application.  And some log files get reset with each new process, such as forward- or reverse-engineering attempt.

> [!IMPORTANT]
> Make sure to capture log files right after an error occurred, i.e. before retrying or restarting the application.

Log files can be found in **Help > Access Application Logs** or, without opening the application, at:

- **Windows:** in the C:\\Users\\%username%\\AppData\\Roaming\\HackoladeLogs directory
- **Mac/Linux:** in the Users/$USER/Documents/HackoladeLogs folder.

You may zip your log files prior to sending them to our helpdesk.

#### Studio in the browser

With Studio in the browser, the log files are stored in the *site data* of the browser.

> [!IMPORTANT]
> Download them right after the issue occurred, before you reload the page or close the tab.

1. Choose **Help** > **Download Application Logs**.\
   You can also open the Health Check screen with **Help** > **Health Check**, or with the icon in the lower left-hand corner of the screen, and click **Get logs** in the **Troubleshooting** tile.
2. The browser saves a file named `HackoladeLogs.zip`, usually in your **Downloads** folder. Some browsers first ask where to save it.
3. Attach `HackoladeLogs.zip` to your email or ticket to our helpdesk.

When an error message appears, its **Download log file** button downloads the log file of the operation that failed.

If Studio does not load, or if you cannot reach the **Help** menu, send the messages of the browser console instead. Studio writes the same messages there as in the log files, and the browser adds its own errors, such as failed network requests.

> [!IMPORTANT]
> Do not reload the page before you save the messages, because the browser clears the console when the page reloads.

1. Open the developer tools of the browser: press **F12** on Windows and Linux, or **Cmd+Option+I** on a Mac. In Safari, you must first turn on the developer tools in **Settings** > **Advanced** > **Show features for web developers**.
2. Click the **Console** tab.
3. Save the messages to a text file. If your browser cannot save them, take a screenshot of the console instead.
   - In Chrome and Edge, right-click in the console and choose **Save as...** in the menu.
   - In Firefox, right-click in the console and choose **Save all Messages to File** in the menu.
4. Attach the file to your email or ticket to our helpdesk.

#### Model Hub standalone personal trial

In the [standalone personal trial](Standalonepersonaltrial.md) of the Model Hub, choose **Help** > **Access Application Logs** to open the folder of the log files. Without opening the application, the log files can be found at:

- **Windows:** in the C:\\Users\\%username%\\AppData\\Roaming\\HackoladeHubLogs\\logs directory
- **Mac/Linux:** in the Users/$USER/Documents/HackoladeHubLogs/logs folder.

When an error page appears, its **Access application logs** button opens the same folder. Zip the files of the folder and attach the zip file to your email or ticket to our helpdesk.

#### Model Hub server

For a Model Hub installed on your own servers or in your cloud, your Model Hub administrator must download the log files from the admin panel: open the **Logs** page, in the **System** section of the sidebar, and click **Download all**. If the Model Hub does not start at all, the administrator can access the logs on the server instead. [Collect the logs](<https://hackolade.com/help/ModelHubinstallationtroubleshooting.html#Collect%20the%20logs>) describes both ways, and the other information to send.

## When responding to a helpdesk email

In the email sent by our Zendesk helpdesk solution, the communication starts with the line "##- Please type your reply **above** this line -##".\
It is important to avoid replying with inline comments below that line! If you type anything below that line, our helpdesk operator will not see your inline comments.\
This line serves as a separator so that only your new comments are captured in the Zendesk operator screen. To ensure we get your feedback, please type your comments above that line.

## The XY problem

When you open a ticket with our helpdesk, it may also be helpful to take into consideration the following...

The [XY problem](<https://en.wikipedia.org/wiki/XY_problem> "target=\"_blank\"") arises when someone attempts to solve problem X, and uses solution Y in an attempt to solve problem X, then also faces challenges with solution Y. Instead of seeking help for problem X, they request support for solution Y, obscuring the root cause and leading to miscommunication, wasted time, and suboptimal solutions.

The XY problem is further described at [xyproblem.info](<https://xyproblem.info/> "target=\"_blank\""): In particular, it describes what to do about it:

- Always include information about a broader picture along with any attempted solution.
- If someone asks for more information, do provide details.
- If there are other solutions you've already ruled out, share why you've ruled them out. This gives more information about your requirements.

The kind of answers you will get to your technical questions depends as much on the way you ask the questions as on the difficulty of developing the answer.

## Support response times and Service Level Agreement

Hackolade provides maintenance and support for its products according to the following Maximum Response Times and Maximum Resolution Times. The Maximum Response Time and Maximum Resolution Times identified below are calculated using standard business hours and days:

<table style="width:100%">
<colgroup><col style="width:18%"><col style="width:15%"><col style="width:15%"><col style="width:52%"></colgroup>
<thead>
<tr>
<th>Ticket Priority</th>
<th>Maximum Response Time</th>
<th>Maximum Resolution Time</th>
<th>Definition</th>
</tr>
</thead>
<tbody>
<tr>
<td>1 – Urgent</td>
<td>15 minutes</td>
<td>4 Hours</td>
<td>Critical business impact on organization, production line down</td>
</tr>
<tr>
<td>2 – High</td>
<td>1 Hour</td>
<td>8 Hours</td>
<td>Major business impact on organization, large number of users affected, no workaround available</td>
</tr>
<tr>
<td>3 – Medium</td>
<td>2 Days</td>
<td>2 Weeks</td>
<td>Moderate business impact on organization, single user affected, workaround available</td>
</tr>
<tr>
<td>4 – Low</td>
<td>8 Days</td>
<td>4 Weeks</td>
<td>Low business impact on organization</td>
</tr>
<tr>
<td>5 – Project</td>
<td></td>
<td></td>
<td>Timeframe to be decided through coordination between the Project Manager and development, based on resources available, requirements and time estimates.</td>
</tr>
</tbody>
</table>

## Tracking your organization's helpdesk tickets

For large customers of Hackolade, it might be useful for a person to be able to have a consolidated view of all the tickets of their organization. Hackolade uses the helpdesk solution by [Zendesk.](<https://www.zendesk.com/> "target=\"_blank\"") You would be tracking your org tickets following these [instructions](<https://urldefense.com/v3/__https:/support.zendesk.com/hc/en-us/articles/4408846805530-Submitting-and-tracking-requests-in-the-help-center-Customer-Portal*topic_vgd_mqd_yy__;Iw!!MjXRb4uW6x5k!Go5HRJbg8MJP-igoFe9N2EEP040b9SP7Iz-nVw3hH-GF1l8sptTcmzZlP5JDbq4Jhj8JEMTX9Ejh9b7DZ5Gp5JtAeYrW0Ue2$> "target=\"_blank\""). Please follow the steps below:

- ask our helpdesk to create an organization in our Zendesk platform and provide the domain name or names that should be included. Also include the email addresses of each user who should have the rights to view all their org's tickets (as opposed to the default which is that a viewer can only see their own tickets.)
- each user who needs to view this portal will need to sign up on [https://hackolade.zendesk.com/hc/en-us/signin](<https://hackolade.zendesk.com/hc/en-us/signin> "target=\"_blank\"") then click on the Signup link

![Zendesk signin](<lib/Zendesk signin.png>)

then fill out the form:\
![Zendesk signup form](<lib/Zendesk signup form.png>)

Once signed up, go to [https://hackolade.zendesk.com/hc/en-us/requests](<https://hackolade.zendesk.com/hc/en-us/requests> "target=\"_blank\"") (you may want to bookmark this link...) and identify yourself if necessary. Then click in the box with your name, and choose My activities:\
![Zendesk Choose My activities](<lib/Zendesk Choose My activities.png>)

Depending on the rights you have been given, you should see just your requests and those for which you were Cc'd, or also your organization requests:

![Zendesk My activities](<lib/Zendesk My activities.png>)
