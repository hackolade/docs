---
description: Turn off AI in Hackolade Studio, or restrict the AI providers, the custom base URL, AI model updates, and AI conversations, with the deployment policy.
seoTitle: Restrict AI in the deployment policy
---
# Restrict AI in the deployment policy

The deployment policy is a text file named `hackolade-deployment-policy.toml`, which is installed with Hackolade Studio, and may already be used by your organization for [other behavior setting](Deploymentpolicy.md) purposes.

As an IT administrator, you can add a few lines to this file to turn off AI features, to restrict the AI providers and the custom base URL that users are otherwise allowed to choose, to disable the check for AI model catalog updates, and to disable storage of AI conversations.

[Control AI use in your organization](ControlAIuseinyourorganization.md) describes the restrictions process.

Deploy Hackolade Studio v9.1.1 or later, because older versions ignore some or all of these settings, including `canUseAi`.

On Windows, the deployment policy file is stored in the folder where the application was installed, by default `C:\Program Files\Hackolade`, and you may need administrator rights to save your edits. For macOS and Linux, read [Policy file location](<https://hackolade.com/help/Deploymentpolicy.html#Policy%20file%20location>).

> [!CAUTION]
> Users can remove the restrictions if they have the right to edit files in the folder where the application was installed.

## AI settings of the deployment policy

The deployment policy can contain the following AI settings. Each setting is optional, and is described in its own section:

<table>
<colgroup><col style="width:36%"><col style="width:27%"><col style="width:13%"><col style="width:24%"></colgroup>
<thead>
<tr>
<th>Purpose</th>
<th>Setting</th>
<th>Default value</th>
<th>Other values</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Turn%20off%20AI">Turn off AI</a></td>
<td><code>canUseAi</code></td>
<td><code>true</code></td>
<td><code>false</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Allow%20only%20some%20AI%20providers">Allow only some AI providers</a></td>
<td><code>allowedAiProviders</code></td>
<td>all</td>
<td>The names of the providers, for example <code>["openAi", "anthropic"]</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Forbid%20custom%20Base%20URLs">Forbid custom Base URLs</a></td>
<td><code>canUseCustomAiEndpoints</code></td>
<td><code>true</code></td>
<td><code>false</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Disable%20check%20for%20AI%20model%20catalog%20updates">Disable check for AI model catalog updates</a></td>
<td><code>canCheckForAiModelUpdates</code></td>
<td><code>true</code></td>
<td><code>false</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Disable%20storage%20of%20AI%20conversations">Disable storage of AI conversations</a></td>
<td><code>canSaveAiConversations</code></td>
<td><code>true</code></td>
<td><code>false</code></td>
</tr>
</tbody>
</table>

## Edit and deploy the deployment policy

You edit the file on one machine, check the result, and copy the file to the other machines where Hackolade Studio is installed:

1. Open `hackolade-deployment-policy.toml` in a text editor.
2. At the end of the file, add the lines of the restrictions you need. See below for additional details.
3. Save the file, then restart Hackolade Studio.
4. Check the result, as described in the section of each setting.
5. Copy the file to the installation folder of Hackolade Studio on the other machines. Users get the restrictions the next time they start Hackolade Studio.

> [!WARNING]
> When Hackolade Studio is updated to a new version, this deployment policy file is replaced by our default version which contains no settings.  As a result, your previously configured restrictions would be overwritten and would no longer apply. You must broadcast your deployment policy file again with each new version of Hackolade Studio.

> [!TIP]
> So that users are not prompted to update Hackolade Studio, you may also [disallow application updates](<https://hackolade.com/help/Deploymentpolicy.html#Disallow%20application%20updates>).

> [!IMPORTANT]
> The deployment policy is written in [TOML](<https://toml.io/en/> "target=\"_blank\""), not in JSON like other configuration files of Hackolade Studio. Each setting is one line, in the form `name = value`, without braces and without a comma at the end of the line.

Follow these rules when you create the policy lines:

- Write the name of each setting exactly as on this page.
- Write each setting only once.
- Write `true` and `false` in lowercase and without quotes.
- Write a text, such as a provider name, between double quotes.
- Start a comment with `#`.

Hackolade Studio ignores a setting whose name is wrong, and displays no error or warning message. For example, if you forget the last `s` of `allowedAiProviders`, every provider remains available.

If the result is not what you expect, read [Troubleshoot AI restrictions](TroubleshootAIrestrictions.md) to find the cause.

## Turn off AI

Without this setting, the [AI-assisted data modeling](AI-assisteddatamodeling.md) features are available to every user whose license includes them. To turn them off, add this line:

```text
canUseAi = false
```

With this line, Hackolade Studio sends no AI request, and hides these elements:

- the **AI** menu;
- the sparkling icon in the toolbar;
- the **Assist me** entry in the context menu of the model objects;
- the **Generate with AI** link and the sparkling icons in the Properties Pane.

Users can't open the AI chat panel or the **Manage AI Connections** dialog, so they can't configure AI either. You don't need the other AI settings when AI is turned off.

To check the result, look at the menu bar. The **AI** menu is not shown.

## Allow only some AI providers

Without this setting, users can choose any provider that Hackolade Studio supports, for example:

```text
allowedAiProviders = ["openAi", "anthropic"]
```

> [!IMPORTANT]
> As soon as the deployment policy contains `allowedAiProviders`, users can't choose any provider that is not in it. Users also can't choose the providers for which a later version of Hackolade Studio would add support, until the provider's name is added to the deployment policy, then broadcast again.

Write the provider names as in this table:

| Provider | Name in the deployment policy |
| --- | --- |
| Anthropic (Claude) | `anthropic` |
| Mistral AI | `mistral` |
| OpenAI (GPT) | `openAi` |
| SpaceXAI (Grok) | `grok` |

You may create different deployment policy files for different roles, or even for a single user, to allow different providers.

To check the result, choose **AI > Manage AI Connections** and click **New connection**. The **Provider** list shows only OpenAI and Anthropic.

A connection that a user previously created to another provider remains in their list, so that they can remove it, but they can't use it. Hackolade Studio then shows the message "Your organization doesn't allow the AI provider or the base URL of ...".

## Forbid custom Base URLs

Without this setting, a user can type the address of any server in a connection, as a custom base URL, and AI requests then go to that server instead of the provider's own service.

```text
canUseCustomAiEndpoints = false
```

With this line, users cannot use a gateway run by your own organization either.

To check the result, choose **AI > Manage AI Connections** and click **New connection**. The **Use a custom base URL** link is not shown.

A connection that a user previously created with a custom base URL cannot be used, and Hackolade Studio shows the message "Your organization doesn't allow a custom base URL. Please remove it from this connection."

## Disable check for AI model catalog updates

Each version of Hackolade Studio contains a catalog of compatible AI models. By default Hackolade Studio fetches an [updated AI model catalog](<https://hackolade.com/versionInfo/model-catalog-v1.json> "target=\"_blank\"") that Hackolade periodically publishes at hackolade.com, the first time the user works with [AI-assisted data modeling](AI-assisteddatamodeling.md) after each start. That way, users get access to new models without having to upgrade Hackolade Studio to a new version.

Your organization may choose to disable this periodic check by adding this line:

```text
canCheckForAiModelUpdates = false
```

To check the result, look for `canCheckForAiModelUpdates` in the `Policy` entry of the application log.

Users would get new families of models only when a new version of Hackolade Studio is deployed. With an offline license, or on a computer that has never reached hackolade.com, the models of the installed version are used, even without this line.

## Disable storage of AI conversations

Without this setting, Hackolade Studio saves the conversations of the [AI chat panel](AIchatpanel.md) on the user's computer, encrypted, so that users can find them in the [AI chat history](AIchathistory.md). To stop storing conversations, add this line:

```text
canSaveAiConversations = false
```

To check the result, open a Polyglot model, choose **AI > Ask Your Data Modeling Assistant...**, and check that the list of conversations is not shown.

A conversation is then lost when the user closes Hackolade Studio. Users can still start a new conversation with the **New chat** icon (**+**), but they can't rename a conversation. The conversations saved previously remain on the machine, but users can no longer see them.

## Complete AI deployment policy example

A deployment policy file could contain these lines:

```text
# Only these AI providers
allowedAiProviders = ["openAi", "anthropic"]

# No custom base URL
canUseCustomAiEndpoints = false

# Only the AI models of the installed version
canCheckForAiModelUpdates = false
```
