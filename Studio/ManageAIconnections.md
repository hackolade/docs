---
description: Connect Hackolade Studio to Anthropic, Mistral AI, OpenAI or SpaceXAI with an API key, or to a gateway or self-hosted model with a custom Base URL.
seoTitle: Manage AI connections in Hackolade Studio
image: lib/AI - Manage connections.png
---
# Manage AI connections

The **Manage AI Connections** dialog lets you configure and manage connections to AI providers for use with Hackolade Studio. Each connection defines the provider, authentication credentials, and optionally a custom endpoint through which AI requests are sent.

![AI assistant menu](<lib/AI menu.png>)

You can create multiple connections, including several connections to the same AI provider using different API keys or endpoints.

<img src="lib/AI - Manage connections.png" alt="Add and edit AI provider connections" width="524">

## Create a new connection

Click **New connection** in the left panel to configure a connection.

**Connection name:** Enter a descriptive name to identify the connection. This name appears in the list of available connections. You can choose any name that helps distinguish between providers, accounts, environments, or configurations.

**Provider:** Select an AI provider from the dropdown list. Currently, Hackolade Studio supports four providers:

- Anthropic (Claude)
- Mistral AI
- OpenAI (GPT)
- SpaceXAI (Grok)

Additional providers will be introduced progressively, with priorities determined by customer requests. The dropdown list already shows some of them, greyed out with the **Soon** label: they cannot be selected yet. If your preferred provider is not listed, click **Contact us!** below the **Provider** field to prepare an email, or contact our Helpdesk at [helpdesk@hackolade.com](mailto:helpdesk@hackolade.com?subject=Support%20for%20additional%20AI%20provider) to submit a request.

**API Key:** Enter the API key associated with your account at the selected provider. Click **Generate** to access the provider's website and obtain an API key if you do not already have one. API keys are typically obtained separately from consumer AI subscriptions and may require an account with API billing enabled. You may also have to get this API key from your administrator.

**Base URL (optional):** By default, Hackolade Studio connects directly to the selected provider's online API service. Click **Use a custom base URL** to specify an alternative endpoint.

A custom base URL can be used to connect through an enterprise API gateway, a proxy, or a compatible self-hosted AI model endpoint instead of the provider's default online service. This is particularly useful for organizations that deploy AI models within their own infrastructure or require API traffic to pass through an internal gateway.

The custom endpoint must expose an API compatible with the protocol expected for the selected provider. Simply specifying a different URL does not guarantee compatibility with arbitrary AI model servers.

Leave the Base URL field empty to use the provider's default endpoint.

Once the required fields have been completed, click **Connect** to establish the connection.

Hackolade Studio first tests the connection with the provider. If the test fails, the message returned by the provider is displayed below the fields, for example when the API key is refused, or when a rate limit or the budget of your account is reached. Click the copy icon next to the message to copy it, for example to send it to your administrator.

When you create your first connection, the model recommended for this provider is selected in the [AI chat panel](<https://hackolade.com/help/AIchatpanel.html#Select%20an%20AI%20model>).

## Manage multiple connections

The left panel displays all previously configured AI connections.

You can configure the **same provider multiple times**, each with its own connection name, API key, and optional Base URL. For example, you might maintain separate OpenAI connections for development and production, use different API keys for individual teams, or configure both a public AI service and an internally hosted endpoint.

Connections can be arranged in your preferred order. Use the **drag handle (☰)** to the right of each connection name to drag it up or down in the list.

This makes it easy to organize connections according to your preferred providers or most frequently used configurations.

## Edit an existing connection

To modify an existing connection, select it from the list in the left panel. Its configuration is displayed, read-only, in the main area of the dialog.

Click **Edit** to update the connection settings, such as its name, API key, or custom Base URL, then click **Connect** to test and save the changes, or **Cancel** to keep the previous settings. The provider of an existing connection cannot be changed: create a new connection instead. This allows you to rotate API keys, switch between endpoints, or adjust connection configurations without creating a new connection.

## Remove a connection

To remove a connection that is no longer needed, select it from the left panel and click the Disconnect button. Confirm the removal when prompted.

<img src="lib/AI connection disconnect confirmation.png" alt="AI connection disconnect confirmation dialog" width="368">

Removing a connection deletes its configuration from Hackolade Studio but does not revoke the API key at the provider. If the key should no longer be used, revoke it separately through the provider's administration interface.

## Available providers and models

Each version of Hackolade Studio supports a set of AI providers, visible in the **Provider** list, and contains a list of AI models, with the families of models and the models that each provider was offering when the version was built. New providers and models can be added with new versions of Hackolade Studio.

But AI providers release new models every few weeks, and retire older ones. Hackolade therefore publishes an [updated list of AI models](<https://hackolade.com/versionInfo/model-catalog-v1.json> "target=\"_blank\"") at hackolade.com, so that you can get the new models without needing to install a new version of Hackolade Studio.

The first time you work with the [AI-assisted data modeling features](AI-assisteddatamodeling.md) after a restart of the application, Hackolade Studio accesses the updated list, and refreshes its internal storage when it is more recent. That local copy is used when hackolade.com can't be reached. No user intervention is needed to fetch these updates.

For each connection, the model selector of the [AI chat panel](<https://hackolade.com/help/AIchatpanel.html#Select%20an%20AI%20model>) displays the models of the families in that list that the provider offers for your API key, with the two most recent versions of each family. When a provider releases a new version of a family that is already in the list, you may use it when the provider makes it available, and Hackolade publishes it in the updated list.

With an offline license, or when your organization turns off these updates in the [deployment policy](<https://hackolade.com/help/RestrictAIinthedeploymentpolicy.html#Disable%20check%20for%20AI%20model%20catalog%20updates>), Hackolade Studio uses only the list of your version. Your organization can also restrict the providers and the custom base URL that you can use, as described in the next section.

## If your AI use has been restricted

Your organization may have [restricted your use of AI](ControlAIuseinyourorganization.md) in Hackolade Studio. The impact is as follows:

- if your organization turned off AI, the **AI** menu and the other AI features are hidden, and you can't create or manage AI connections;
- the **Provider** list shows only the providers your organization allows;
- the **Use a custom base URL** link may be hidden.

Connections you created before your organization set these restrictions remain in the list, but you may no longer be able to use some of them. You may encounter the following messages:

- **"Your organization doesn't allow the AI provider or the base URL of ..."**, with the name of your connection: select the connection in **Manage AI Connections** and look at its **Base URL**:
  - If it has one, click **Edit**, empty the **Base URL** field, and click **Connect**. If the API key came with that address, you may also need a key from the provider.
  - If there was no base URL, or if the message stays, the provider is not allowed. Create a connection to a provider of the **Provider** list.
- **"Your organization doesn't offer the AI provider of this connection."** or **"Your organization doesn't allow a custom base URL. Please remove it from this connection."**: do the same as for the previous message.
- **"Your organization doesn't offer any of the AI providers available yet."**: you can't solve this yourself. Send the message to your administrator.
- **"Hackolade Studio couldn't read your organization's AI settings, so no AI provider can be used. Please contact your administrator."**: you can't solve this yourself. Send the message to your administrator.

If you are the administrator, read [Control AI use in your organization](ControlAIuseinyourorganization.md) to set these restrictions or to help a user.

## Self-hosted models and enterprise gateways

Organizations are not limited to connecting directly to public AI services. By configuring a custom Base URL, they can route AI requests to an endpoint hosted within their own infrastructure or managed through an enterprise gateway.

This enables organizations to integrate Hackolade Studio with their existing AI infrastructure while maintaining control over endpoint selection, authentication, and network routing.

Compatibility depends on the API exposed by the endpoint and the provider selected in the connection configuration.
