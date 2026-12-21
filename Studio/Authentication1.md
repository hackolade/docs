---
description: Enable authentication of Hackolade Model Hub users with Microsoft Entra ID or Okta, protecting the UI, the Admin panel and the MCP server.
seoTitle: Model Hub authentication with Entra ID or Okta
---
# Authentication

You should enable authentication so users sign in with your organization’s identity provider. The same configuration protects the Model Hub UI, the Admin panel, and the MCP server.

Supported identity providers:

- [Azure Entra ID](IntegratingwithAzureEntraID.md)
- [Okta](IntegratingwithOkta.md)

Administrators need an IdP role/group that maps to Model Hub admin access (for example Hub.Admin). Configure that in your IdP, then enable authentication in Admin panel → Authentication.

If you use AI assistants with MCP after authentication is enabled, also add the redirect URIs described in [MCP server](MCPserver.md).

## Who can open your Model Hub

A user license key defines that a person is entitled to a Model Hub seat, but it does not limit who can open your Model Hub. To open it, a user needs **<u>all</u>** of the following:

- a license key that includes the Model Hub option, validated in their browser, as described in [Open the Model Hub for the first time](<https://hackolade.com/help/ModelHublicensevalidation.html#Open%20Model%20Hub%20as%20a%20user%20for%20the%20first%20time>)
- the right to sign in with your identity provider, once authentication is enabled
- network access to your hostname

> [!CAUTION]
> Until authentication is enabled, anyone who can reach your hostname would be allowed to open the Admin panel, without any license key. With a license key that includes the Model Hub option, they could also open the Model Hub.

Your identity team decides who may sign in, in your identity provider:

- With Microsoft Entra ID, set **Assignment required?** to **Yes** in the properties of the Model Hub enterprise application. Then assign the Model Hub User role to the users or groups who may open the Model Hub, and the Model Hub Admin role to its administrators. With **Assignment required?** set to **No**, every user of your Entra ID tenant can sign in. [Integrating with Azure Entra ID](<https://hackolade.com/help/IntegratingwithAzureEntraID.html#5.%20Give%20users%20access%20to%20the%20admin%20UI>) gives the steps.
- With Okta, only the users of the groups assigned to the Model Hub application can sign in. [Integrating with Okta](<https://hackolade.com/help/IntegratingwithOkta.html#4.%20Assign%20the%20groups%20to%20the%20application>) gives the steps.

Your infrastructure team can also limit who reaches your hostname, for example to your organization's network and VPN, or to some IP addresses in your reverse proxy or load balancer. This is one of the [decisions to make before the installation](<https://hackolade.com/help/ModelHubprerequisites.html#5.%20Decisions%20to%20make%20before%20the%20installation>).

> [!WARNING]
> Every user who can open the Model Hub can see the data models of all the repositories connected to it.

To change a data model, a user also needs access to its Git repository and a Workgroup or Ultimate license, as described in [Open a shared data model from the Model Hub](OpendatamodelfromModelHub.md).
