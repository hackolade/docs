---
description: "Configure Hackolade Model Hub in its Admin panel: license key, authentication, Git repositories, MCP server and other settings."
seoTitle: Hackolade Model Hub configuration
---
# Model Hub configuration

After the installation, open the Admin panel in your browser at `https://<your hostname>/admin`, for example `https://hck.example.com/admin`. Include `/admin` in the address: without it, the Model Hub first asks for your own user license key.

Configure the Model Hub in this order:

1. [Authentication](Authentication1.md): sign-in with your identity provider. Configure it first: until then, anyone who reaches your hostname can open the Model Hub and its Admin panel.
2. [The license key of the instance](<https://hackolade.com/help/ModelHublicensevalidation.html#Activate%20your%20Model%20Hub%20instance%20after%20installation>): until it is activated, your users cannot use the Model Hub.
3. [Git repo configuration](Gitrepoconfiguration.md): connect repositories so models sync into the Model Hub.
4. [MCP server](MCPserver.md): optional AI-assistant integration (extra IdP redirect URIs when auth is enabled).

When you are ready for users, each of them validates their own license key the first time they open the Model Hub, as described in [Open the Model Hub for the first time](<https://hackolade.com/help/ModelHublicensevalidation.html#Open%20Model%20Hub%20as%20a%20user%20for%20the%20first%20time>).
