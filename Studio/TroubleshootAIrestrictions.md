---
description: Find why a user can't use AI in Hackolade Studio when your organization restricts AI in the deployment policy, from the message or the log.
seoTitle: Troubleshoot AI restrictions
---
# Troubleshoot AI restrictions

When your organization restricts AI in the deployment policy of Hackolade Studio, a user may be unable to use [AI-assisted data modeling](AI-assisteddatamodeling.md) features because the deployment policy turns off AI features or contains a mistake, or because a connection that the user created earlier is no longer allowed. As a member of the support team, you want to find the cause from the message that the user reports, or in the application log. [Control AI use in your organization](ControlAIuseinyourorganization.md) describes the restrictions and who sets them. Users can solve some of these problems alone, as described in [If your AI use has been restricted](<https://hackolade.com/help/ManageAIconnections.html#If%20your%20AI%20use%20has%20been%20restricted>).

First ask the user to restart Hackolade Studio, because Hackolade Studio reads the deployment policy only when starting. If the problem persists, find in the next sections how to handle each problem.

## The AI menu is not shown

The user doesn't find the **AI** menu, the sparkling icon in the toolbar, or the **Assist me** entry in the context menus, and there is no message. There are two possible causes:

- The version of Hackolade Studio is older than v9.0.0, which the user can check in **Help > About Hackolade Studio**. The user needs a more recent version.
- The deployment policy turns off AI with the `canUseAi` setting.

In the second case, if the user should have access to AI features, the IT administrator must remove the `canUseAi` line from the deployment policy, or changes it to `canUseAi = true`, without quotes.

## The provider or the Base URL is not allowed

The user may see one of these messages:

- "Your organization doesn't allow the AI provider or the base URL of ...", followed by the name of the connection, in the AI chat panel.
- "Your organization doesn't offer the AI provider of this connection."
- "Your organization doesn't allow a custom base URL. Please remove it from this connection."

The last two messages appear when the user clicks **Connect** in the **Manage AI Connections** dialog, or sends a message. Each message has one of these causes:

- With the first or the second message, the provider of the connection is not approved. The connection must be to an approved provider. If the provider should be approved, the IT administrator checks `allowedAiProviders` in the deployment policy.
- With the first or the third message, the connection has a custom base URL, which your organization doesn't allow. The user edits the connection and empties the **Base URL** field. An API key that came with that address may not work at the provider, and the user then needs another key from the person who manages the API keys.

## No AI provider is offered

The user sees the message "Your organization doesn't offer any of the AI providers available yet." in the **Manage AI Connections** dialog. This message appears when no name in `allowedAiProviders` matches a provider, often because a name is misspelled, for example `openia` instead of `openAi`. Uppercase and lowercase letters make no difference. The application log lists such names in an entry titled `Unknown AI providers in allowedAiProviders of the deployment policy`. The IT administrator corrects the names in the deployment policy.

## The AI settings can't be read

The user sees the message "Hackolade Studio couldn't read your organization's AI settings, so no AI provider can be used. Please contact your administrator."

This message appears when the deployment policy file contains a mistake, for example a missing quote or a setting appearing multiple times. In the [application log](<https://hackolade.com/help/TroubleshootAIrestrictions.html#Look%20in%20the%20application%20log>), the `Policy` entry says `failed`, and the next line gives the line and column of the mistake. The IT administrator corrects the deployment policy and copies it again to the computers, and the user restarts Hackolade Studio.

## A model is missing

The user doesn't find a model in the model selector of the AI chat panel. If the user had chosen that model before, the conversation shows the message "... is not available. Switched to ...", with the names of the two models. A model can be missing for these reasons:

- The model belongs to a family that the installed version of Hackolade Studio doesn't know, and the computer doesn't read Hackolade's updated list of AI models, for example because the deployment policy contains `canCheckForAiModelUpdates = false`.
- The family of the model has two more recent versions. Hackolade Studio offers only the two most recent versions of each family.
- The user's API key gives no access to the model. The person who manages the API keys checks the key at the provider.

## Restrictions have no effect

In the user's [application log](<https://hackolade.com/help/TroubleshootAIrestrictions.html#Look%20in%20the%20application%20log>), check the version of Hackolade Studio and the `Policy` entry. Then ask the IT administrator to correct what is wrong:

- The version of Hackolade Studio must be v9.1.1 or later. An older version ignores some or all of the restrictions.
- The deployment policy must be in the folder of Hackolade Studio, by default `C:\Program Files\Hackolade` on Windows. For macOS and Linux, read [Policy file location](<https://hackolade.com/help/Deploymentpolicy.html#Policy%20file%20location>).
- The names of the settings in the deployment policy must be correct. Hackolade Studio ignores a misspelled setting.
- The values `true` and `false` must be written in lowercase and without quotes.
- The `Policy` entry must not say `failed`. If it does, the file contains a mistake, for example `canUseAi = False`, and Hackolade Studio ignores all the settings of the file. The **AI** menu is then still shown, but no AI provider can be used, as described in [The AI settings can't be read](<https://hackolade.com/help/TroubleshootAIrestrictions.html#The%20AI%20settings%20can't%20be%20read>).
- The deployment policy file must still contain the restrictions. When Hackolade Studio is updated to a new version, your customized file is replaced by our default file, which contains no settings.

## Look in the application log

The log contains the cause of most of these problems. Hackolade Studio empties the log each time it starts, so ask the user to reproduce the problem, then to choose **Help > Access Application Logs** and send the file `Hackolade.log`. Read these parts of the log:

- The `Policy` entry shows the settings that were read when Hackolade Studio started. `Policy: null` means that there is no deployment policy in the folder of Hackolade Studio. `Policy: {}` means that the file contains no settings, often because it was replaced when Hackolade Studio was updated. If the entry says `failed`, the next line gives the line and column of the mistake.
- After the user chooses **AI > Ask Your Data Modeling Assistant...**, the log also lists the names in `allowedAiProviders` that match no provider.
