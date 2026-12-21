---
description: Use a deployment policy file to disallow Hackolade Studio application updates, plugin updates or plugin installations on users' machines.
seoTitle: Deployment policy for Hackolade Studio updates
---
# Deployment policy

At Hackolade, we want to let customers benefit from newly developed features as soon as they are developed and tested. As we say: "application code only comes to life when it’s deployed to production and used by real users.” or "what’s the point of building a feature if it’s destined to gather dust in a drawer?" ;-) This is why we release a new version of the application every single week of the year.

But some large customers don't want users to be able to upgrade, and prefer to deploy our desktop app with a specific configuration whereby they turn off the checks for application and plugin updates. The main drawback is that users are not aware of the availability of newly developed enhancements, resulting in customers not taking advantage of the heavy investments that Hackolade makes in continuously enhancing the application.

## Deployment policy file

A deployment policy file allows configuration by the customer.

The policy allows you to selectively turn off the checks for application and plugin updates. As a result, users would not get prompted to update the application and/or the plugins at startup. It also allows you to turn off the installation of plugins and the saving of AI conversations, and to limit the AI providers and models that users can use.

The deployment policy file name is

```text
hackolade-deployment-policy.toml
```

### Policy file format

The application looks for the presence and content the deployment policy file every time the application starts, we apply the configuration, and adjust the application behavior accordingly.

We have chosen [TOML](<https://en.wikipedia.org/wiki/TOML> "target=\"_blank\"") for the format of our policy file.

- it has a formal open source [specification](<https://toml.io/en/v1.0.0> "target=\"_blank\"");
- it allows comments (contrary to JSON for example);
- it supports data types;
- it can be parsed using [smol-toml](<https://github.com/squirrelchat/smol-toml#readme> "target=\"_blank\""), a small dependency-free library that is fully compliant with the latest version of the TOML specification.

### Disallow application updates

By default, the check for application updates on startup is enabled.

Update checks are disabled if the deployment policy file contains the line:

```text
canCheckForApplicationUpdates = false
```

The default application behavior is altered so that:

- the check for application updates on startup becomes disabled.
- the related configuration parameter becomes hidden in *Tools > Options > General*.
- the related entry becomes hidden in the Help menu.

​

### Disallow plugin updates

By default, the check for plugin updates on startup is enabled.

Update checks are disabled if the deployment policy file contains the line:

```text
canCheckForPluginUpdates = false
```

The default application behavior is altered so that:

- the check for plugin updates on startup becomes disabled.
- the related configuration parameter becomes hidden in *Tools > Options > General*.
- the related entry becomes hidden in the Help menu
- users don't get prompted to install plugins (e.g. when opening a model for a target for which the plugin is not installed).

### Disallow plugin installation

By default, users are allowed to install plugins, provided that they have access to [https://hackolade.com](<https://hackolade.com> "target=\"_blank\"") and to the GitHub domains listed on the [Network proxy](Networkproxy.md) page.

Plugin installation is disabled if the deployment policy file contains the line:

```text
canInstallPlugin = false
```

The default application behavior is altered so that:

- the plugin manager is hidden
- users don't get prompted to install plugins (e.g. when opening a model for a target for which the plugin is not installed).

### Disallow AI conversations

By default, Hackolade Studio Ultimate Edition saves the conversations of the [AI chat panel](AIchatpanel.md) on the user's computer, encrypted, so that users can find them in the [AI chat history](AIchathistory.md).

Saving conversations is disabled if the deployment policy file contains the line:

```text
canSaveAiConversations = false
```

The default application behavior is altered so that:

- conversations are never written to disk. They stay in memory while the application runs, and are lost when the user closes it.
- the list of conversations is hidden in the AI chat panel. The **New chat** icon (**+**) stays, so users can still start a new conversation.
- the pencil that renames a conversation is hidden.

Conversations saved before the line was added stay on the user's computer: they are hidden, not deleted.

### Restrict AI providers and model catalog updates

These lines limit what users can do with the AI features of Hackolade Studio:

```text
allowedAiProviders = ["openAi", "anthropic"]
canUseCustomAiEndpoints = false
canCheckForAiModelUpdates = false
```

- `allowedAiProviders` lists the AI providers users can connect to. Without it, every provider is offered.
- `canUseCustomAiEndpoints = false` prevents users from entering a custom base URL, which is the address of a server other than the provider's. AI requests then go to the providers' own services only.
- `canCheckForAiModelUpdates = false` keeps the AI models of the installed version, instead of reading Hackolade's updated list at hackolade.com.

Make sure to read [Restrict AI in the deployment policy](RestrictAIinthedeploymentpolicy.md) for an example and its effect on users, and [Control AI use in your organization](ControlAIuseinyourorganization.md) for an overview of the restrictions and of the people who set them.

### Disallow Custom Properties Editor

By default, users can open the [Custom Properties Editor](CustomPropertiesEditor.md) with **Help > Custom Properties Editor**, to create and edit custom properties without editing the JSON configuration files.

The Custom Properties Editor is disabled if the deployment policy file contains the line:

```text
canUseCustomPropertiesEditor = false
```

The default application behavior is altered so that the **Custom Properties Editor** entry is hidden in the **Help** menu. Custom properties that are already configured stay in the Properties Pane, and users can still edit the JSON configuration files as described in [User-defined custom properties](Userdefinedcustomproperties.md).

### Policy file location

The file location is different depending on the Operating System:

#### Windows

The deployment policy file is located in the application folder, next to the executable file.

By default the installer places the application in:

```text
C:\Program Files\Hackolade
```

Although this location may be different if the user changes it during installation, or if the IT image is configured to locate it elsewhere.

#### Linux

The deployment policy file is located in the application folder where it was unzipped, next to the executable file.

#### MacOS

On MacOS, the application is installed as one single .app bundle whose content must comply with [a predefined structure](<https://developer.apple.com/library/archive/documentation/CoreFoundation/Conceptual/CFBundles/BundleTypes/BundleTypes.html#//apple_ref/doc/uid/10000123i-CH101-SW1> "target=\"_blank\""). Every file in that package also has a signature (in Contents / \_CodeSignature / CodeResources). The MacOS [Gatekeeper](https://support.apple.com/en-gb/guide/security/sec5599b66df/web) ensures that the files still match their original signature before starting the app. As a result alteration of any file in the package would lead to Gatekeeper refusing to start the application.

The deployment policy file is therefore located in

```text
Hackolade.app/Contents/Plug-Ins
```

## Logging and error handling

In the application log file Hackolade.log, that can be found in Help > Access Application Logs, we keep track of the policy

If the policy file is empty (aka by default), the log contains this entry:

```text
Policy: {}
```

If a custom policy has been defined, the policy is documented, for example:

```text
Policy: {
    "canCheckForApplicationUpdates": false,
    "canCheckForPluginUpdates": false
}
```

Addresses are written without their user name, password and query values, which may hold a key, for example `https://ai.acme.com/hackolade/ai-models.json?sig=***`.

If there is an error (e.g. a parsing error), the entry may contain:

```text
Policy: failed (see below)
Error while parsing the deployment policy: /Users/%username%/.hackolade/hackolade-deployment-policy.toml: Invalid TOML document: each key-value declaration must be followed by an end-of-line, line 12, column 25
```

If the policy file could not be found, the entry may contain:

```text
Policy: null
```
