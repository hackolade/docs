---
description: Turn off AI in Hackolade Studio, or restrict the AI providers, the custom base URL, AI model updates, and AI conversations in your organization.
seoTitle: Control AI use in your organization
---
# Control AI use in your organization

With the Ultimate Edition of Hackolade Studio, a user can ask an AI system to create or modify a data model. By default, each user can freely pick an AI provider and one of its models. Your organization may restrict that choice to the providers it approved, or turn off AI for its users.

Your organization can set these restrictions for each installation of Hackolade Studio. The IT administrator sets these restrictions in the [deployment policy](Deploymentpolicy.md), a text file installed with Hackolade Studio. Users don't have to configure anything, and they cannot change the restrictions from the application, unless they have the rights to edit in the installation folder.

## AI settings of the deployment policy

The IT administrator creates each restriction as one line of the deployment policy, `hackolade-deployment-policy.toml`, in the installation folder of Hackolade Studio on each machine. The following table lists the purpose of each setting:

<table>
<colgroup><col style="width:70%"><col style="width:30%"></colgroup>
<thead>
<tr>
<th>Purpose</th>
<th>Setting</th>
</tr>
</thead>
<tbody>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Turn%20off%20AI">Turn off AI</a></td>
<td><code>canUseAi</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Allow%20only%20some%20AI%20providers">Allow only some AI providers</a></td>
<td><code>allowedAiProviders</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Forbid%20custom%20Base%20URLs">Forbid a custom base URL</a>, so that requests go to the providers' own services only</td>
<td><code>canUseCustomAiEndpoints</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Disable%20check%20for%20AI%20model%20catalog%20updates">Disable check for AI model catalog updates</a></td>
<td><code>canCheckForAiModelUpdates</code></td>
</tr>
<tr>
<td><a href="https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Disable%20storage%20of%20AI%20conversations">Disable storage of AI conversations</a></td>
<td><code>canSaveAiConversations</code></td>
</tr>
</tbody>
</table>

The IT administrator can maintain separate deployment policies for different roles, or even for a single user. Users get the changes when the IT administrator copies the deployment policy file to each machine, and the users restart Hackolade Studio. At each update of the Hackolade Studio version, the file is replaced by our default version, without settings, so the IT administrator must deploy their file again.

## Set up the restrictions

Several people usually take part in setting these restrictions, in this order:

1. The security or AI governance team decides which restrictions to set, as described in [Establish reasonable restrictions](<https://hackolade.com/help/ControlAIuseinyourorganization.html#Establish%20reasonable%20restrictions>).
2. The IT administrator adds the restrictions to the deployment policy, checks the result on one local machine, then broadcasts the file to every machine where Hackolade Studio is installed, as described in [Restrict AI in the deployment policy](RestrictAIinthedeploymentpolicy.md). The file must be broadcast again with each new version of Hackolade Studio.
3. When a user encounters issues using the AI-Assisted Data Modeling features, the support team looks for the cause, as described in [Troubleshoot AI restrictions](TroubleshootAIrestrictions.md).

In a smaller organization, one person may fulfill multiple roles. Users who create data models may review the impact of restrictions in the page [If your AI use has been restricted](<https://hackolade.com/help/ManageAIconnections.html#If%20your%20AI%20use%20has%20been%20restricted>).

## Establish reasonable restrictions

Hackolade Studio sends AI requests from the user's machine directly to the selected AI provider, using an API key. Hackolade does not receive or process any traffic, prompt, or response. A request contains the user's prompt, plus the necessary parts of the data model for the AI solution to work with.

Consider the following questions as you assemble the possible restrictions:

- **May your users work with AI in Hackolade Studio?** Without such restriction, the AI features would be available to every user who creates a connection to a provider, and as long as that their license allows them to. You can turn them off, and the other questions are then not relevant.
- **Which providers may receive your data models?** Without a restriction, users can choose any provider that Hackolade Studio supports. You can specify approved providers.
- **May requests go to a server other than the provider's?** Without a restriction, a user can type the address of any server in a connection, as a custom base URL. You can forbid it, so that requests only go to the provider's own service. Users then can't use a gateway run by your own organization either, because you currently can't allow only your own gateway.
- **May users get new AI models between two versions of Hackolade Studio?** Without a restriction, users can choose any of the models that Hackolade Studio offers for a provider, updated as new models are released. You can keep the AI models of the installed version, so that users get new families of models only when you deploy a new version of Hackolade Studio. Note that providers deprecate models fairly quickly, so attempting to access a deprecated model may result in failure.
- **May conversations with the AI system be kept on users' machines?** Without a restriction, conversations are stored, encrypted. You can disable this function. The conversations saved before you established the restriction remain on the machine, but users can no longer access them.

Give your answers to your IT administrator, who can implement the rules in the deployment policy, and broadcast the deployment policy file.

## Known limitations

Take these limitations into account when you decide the restrictions:

- Versions of Hackolade Studio before v9.1.1 ignore some or all of these restrictions, including `canUseAi`, and show no message. Deploy version v9.1.1 or later on every machine.
- You set the restrictions for Hackolade Studio only. Users can still reach the AI providers from a browser or from other applications.
- A user who has the right to edit the files of the installed application can remove the restrictions. To block an AI provider for certain, also block its address on your network.
- The restrictions have no effect on API keys. The person who manages your API keys creates and removes them, and manages the budget, at the provider.
