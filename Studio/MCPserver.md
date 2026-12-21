---
description: Configure the Hackolade Model Hub MCP server so AI assistants such as Claude or Copilot can query your data models.
seoTitle: Model Hub MCP server for AI assistants
image: lib/Hub standalone connect to Claude dialog.png
---
# MCP server

For most AI assistant applications, instructions for configuring the MCP server are documented in the Hackolade Model Hub application. Users can access these instructions by opening the hamburger menu ☰, then clicking on *Connect AI assistants with MCP*.

Administrators are still required to perform some configuration when authentication is enabled. There is one exception: Microsoft 365 Copilot's configuration requires a deeper configuration, described below.

## What the MCP server provides

Model Hub gives people central access to the data models stored in your Git repositories: they search, browse and understand them, while the data models themselves are edited in Hackolade Studio. The MCP server allows for AI assistants and agents to search and read the data models synchronized in Model Hub, so their answers are based on your actual data models.

> [!TIP]
> Ask your questions in plain language: the AI assistant calls the right tools for you. For example:
>
> - Which data models in Model Hub have an email attribute?
> - Explain the main entities of the Sales data model and how they relate to each other.
> - Using the Sales data model, write a SQL query that lists each customer with their orders of the last 30 days.

Behind the scenes, the AI assistant uses two tools. Some assistants show their names, or ask your permission, when they call them:

| Tool | What it does |
| --- | --- |
| `hub_search` | Finds data models, containers, entities, attributes, glossaries and glossary terms whose name or technical name, or the name of a linked glossary term, contains one of the keywords, as the [Model Hub search bar](<https://hackolade.com/help/ModelHubuserinterface.html#Search%20bar>) does. Words between double quotes are searched as an exact phrase. Use precise keywords for the best results. |
| `hub_query_assistant_context` | Returns the structure of one data model: its target and version, its entities with their technical name, container and description, their top-level attributes (name, technical name, data type, primary key, required, description) without nested attributes, and the relationships between the entities. The AI assistant relies on it to write queries in the dialect of the target. |

When you describe a data model by name, the AI assistant first calls `hub_search` to find it and get its identifier, then `hub_query_assistant_context` to get its structure.

## Authentication configuration

> [!NOTE]
> For the Standalone version, please ignore this section and go directly to the AI Assistant integration section below.

The same authentication configured to access the Model Hub application can be used to log users in to the MCP server.

To achieve this, a new redirect URL needs to be added to the configured authentication provider. The URL to add depends on the AI assistant application you're targeting.

The following is a list of applications with their redirect URL:

<table style="width:75%">
<colgroup><col style="width:17%"><col style="width:28%"><col style="width:55%"></colgroup>
<thead>
<tr>
<th>Assistant</th>
<th>Redirect URL</th>
<th>Notes</th>
</tr>
</thead>
<tbody>
<tr>
<td>Claude Desktop</td>
<td>https://claude.ai/api/mcp/auth\_callback</td>
<td></td>
</tr>
<tr>
<td>Cursor</td>
<td>cursor://anysphere.cursor-mcp/oauth/callback</td>
<td></td>
</tr>
<tr>
<td>VS Code</td>
<td>http://127.0.0.1</td>
<td>VSCode starts a server on a random port on the host machine to perform the login.</td>
</tr>
<tr>
<td>Copilot Studio</td>
<td>https://\&lt;model-hub-domain-name&gt;/api/v1/mcp</td>
<td>see infos below</td>
</tr>
</tbody>
</table>

> [!NOTE]
> When configuring these redirect URIs in Azure Entra ID, make sure to add them for the **Mobile and desktop applications** platform

## AI Assistant integration

Besides the functionality described in [Model Hub user interface](ModelHubuserinterface.md), Model Hub provides the ability to connect an AI assistant to your library of data model files via an embedded MCP (Model Context Protocol) server.

> [!NOTE]
> Each AI assistant chat client uses a different architecture. With the production version of Model Hub, we can easily integrate through APIs. With the Standalone personal client, which runs locally in Electron, OpenAI ChatGPT and Copilot are not supported yet, except Copilot for VS Code (see below).

To get the instructions tailored to the GenAI chat client of your choice, click on the option *Connect AI assistants with MCP* from the hamburger menu.

![Hub standalone menu](<lib/Hub standalone menu.png>)

Then select the appropriate AI assistant. With Cursor and Copilot for VS Code, you just need to click the button and the configuration will be applied. With Claude, you will need to follow instructions and copy/paste the configuration.

![Hub standalone connect to Claude dialog](<lib/Hub standalone connect to Claude dialog.png>)

Each AI assistant client has a different way of setting up an MCP server. And you might already have some MCP servers defined.

Follow the on-screen instructions.

### Claude

In the Claude chat or code client, go to Settings, then Developer, and click the Edit Config button:

![Hub standalone Claude create MCP server](<lib/Hub standalone Claude create MCP server.png>)

This will open up your OS Explorer/Finder in the correct location. You must edit the file claude_desktop_config.json and insert the appropriate lines copied from the Model Hub dialog above. Make sure to not overwrite or corrupt existing configuration. Make sure that the config is proper JSON.

![Hub standalone Claude MCP server config](<lib/Hub standalone Claude MCP server config.png>)

After saving your edited config file, make sure that the Hackolade Model Hub is running so the MCP server is accessible

Make sure to close Claude and restart it. On Windows, it often happens that closing the Claude client does not actually stop all processes. You may need to go to the Windows Task Manager and end the Claude task.

Unfortunately, a bug in Claude give a false error:

![Hub standalone Claude MCP false error](<lib/Hub standalone Claude MCP false error.png>)

You may ignore it and close the message.

![Hub standalone Claude Developer settings MCP](<lib/Hub standalone Claude Developer settings MCP.png>)

However, if you get these 3 messages, it means that the Model Hub has not been started and hence the MCP server is not accessible...

![Hub standalone Claude MCP not reachable error](<lib/Hub standalone Claude MCP not reachable error.png>)

### Copilot in VS Code

Copilot is not a model provider. It is a client product (a coding assistant, or Microsoft's assistant/agent ecosystem) that *consumes* models from those providers. Microsoft 365 Copilot itself can use models from OAzure OpenAI, OpenAI, and others.

> [!WARNING]
> The Copilot chat client is incompatible with our Model Hub standalone trial MCP server. It does however work just fine with the production version of Model Hub. To test with Copilot, you must use it inside VS Code.

**Prerequisite:** you must have VS Code installed running on your machine, and the Model Hub must be running.

Click on the button Add to VS Code:

![Hub standalone connect to Copilot dialog](<lib/Hub standalone connect to Copilot dialog.png>)

Clicking the button will start VS Code and bring you to this screen where you must click the Install button:

![Hub Copilot MCP server installation](<lib/Hub Copilot MCP server installation.png>)

Once the MCP Server connection is installed, you can check that it is running by pressing Ctrl + Shift + P, then Run **`MCP: List Servers`** and make sure that the Hackolade-Hub server is running

![Hub Copilot MCP server running](<lib/Hub Copilot MCP server running.png>)

If you don't already have a chat pane on the right press Ctrl + Alt + I\
![Hub Copilot MCP server chat](<lib/Hub Copilot MCP server chat.png>)

The first time you run a chat with the Model Hub MCP server, you will be asked for permission:\
![Hub Copilot MCP server permissions](<lib/Hub Copilot MCP server permissions.png>)

### Microsoft 365 Copilot

To configure the MCP server to Copilot, you need to be able to create agents in [Copilot Studio](<https://copilotstudio.microsoft.com/> "target=\"_blank\"").

Follow these steps to complete the configuration of the MCP server

- Open on the *Agents* menu, then click on *Create blank agent*
- Give the agent a name like *Hackolade Model Hub agent*
- Go to tools, then click on *+ Add a tool*
- In the modal that opens, select *Add new MCP*
- Fill the form
  - Server name: *hackolade-model-hub*
  - Server description: Use the MCP tools provided by the Hackolade model Hub application
  - Server URL: *https://\\\<model-hub-domain-name>/api/v1/mcp*
  - Authentication: Select *OAuth 2.0* then *Dynamic discovery* as a type
  - Click on *Create*

The form should look like the following

## Discuss with your Model Hub

You are now ready to have a conversation with your library of models.

Here are some examples to inspire you. Possibilities are endless...

```text
Using the Hackolade Model Hub MCP server, list available models

Give me an explanatory overview in words of model xyz

Build a SQL query to list customers and thei contact info
```

etc.
