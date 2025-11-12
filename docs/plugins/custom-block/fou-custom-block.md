---
stoplight-id: rbbwexexhonrb
---

# Custom Block Deep Dive

*Custom Block* Plugins enable you to customize a blank canvas that integrates Qualtrics features with custom functionality into a tailored and user-centered experience. This UI can be placed in multiple locations across the Qualtrics product, including:

* Global Navigation
* [Purpose-built App Plugin Tabs](../purpose-built-app/ove-purpose-built-app.md) (early access)
* Extensions Admin (early access)
* Custom Project Tool (experimental)



## Objectives

This guide helps you:

1. **Create** a *Custom Block* Plugin in different surfaces across Qualtrics
2. **Learn** more details about developing *Custom Block* Plugins
3. **Configure** a *Custom Block* Plugin to render external content

## Prerequisites

We recommend that you complete the following guides before continuing with this one:

* [Extension Quickstart](../extensions/qui-extensions.md)
* [Custom Block Quickstart](../custom-block/qui-custom-block.md)

## Glossary

This table contains definitions of important terms which are used throughout this guide:

| Term | Description |
| --- | --- |
| `Surface` | The location in the Qualtrics product where a *Custom Block* Plugin is displayed. |

## Custom Block Plugin Surfaces

*Custom Block* Plugins can be placed in multiple locations across the Qualtrics product. This section will explain the different available surfaces and how to configure your *Custom Block* Plugin to be displayed in each.

<!-- theme: warning -->
> **Early Access**
>
> Some surfaces are in an early access state. If you would like to join the **early access** program for any of the *Custom Block* Plugin Surfaces, then please let us know by taking [this survey](https://qxm.co1.qualtrics.com/jfe/form/SV_1CihtOOq0g6IvUW).

### Global Navigation

To view Global Navigation *Custom Block* Plugins, navigate to the `Extensions` tab from the Qualtrics navigation dropdown.

![Extensions Global Context Switcher Location](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_extensions_context_switcher.png)

Lists of all of your Global Navigation *Custom Block* Plugins will then be displayed.

![Global navigation extensions UI](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_global_navigation.png)



### Purpose-built App Tabs (early access)

The tabs in Purpose-built App Plugins can be comprised of *Custom Block* Plugins.  For more details on Purpose-built Apps, see [this guide](../purpose-built-app/qui-purpose-built-app.md) for an overview of Purpose-built App .

Once you have created a Purpose-built App, you can navigate to it from the waffle menu in the top right hand corner of Qualtrics. You may also be prompted to navigate to the Purpose-built App when logging in if you have access to multiple apps.

![Purpose-built Apps Waffle Menu](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_pba_navigation.png)

You may also see screen prompt when logging in:

![Login App Selector](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_pba_login_app_selector.png)

*Custom Block* Plugins that connected to a *Purpose-built App* will be rendered in the UI as a tab:

![Purpose-built Apps Tabs UI](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_pba_tab.png)

### Extensions Admin (early access)

To view *Custom Block* Plugins in the Extension Admin UI, navigate to the *Admin* tab from the Qualtrics navigation dropdown. These custom blocks are only visible to Brand Administrators.

![Extensions Admin Global Context Switcher Location](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_admin_ui_navigation.png)

Upon navigation to an extension with an Extensions Admin *Custom Block* Plugin, you will see a new tab in the UI named after the Extensions Admin *Custom Block* Plugin.

![Extensions Admin Global Context Switcher Location](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_admin_ui.png)







### Changing the Surface for a Custom Block

The easiest way to set the plugin surface is by selecting the desired surface when you create the plugin.

```sh
xmt create plugin -t custom_block -n "my custom block plugin"       
Use the arrow keys to navigate: ↓ ↑ → ← 
? Select the Custom Block surface:
  ▸ Global Navigation
    Purpose-built Apps Tab (early access)
    Extensions Admin (early access)
    Custom Project Tool (experimental)
```

To change the surface after the plugin has been created, you can update the *config.json* file at the top level of the plugin directory. The field that sets the surface is `metadata.tags`.

A custom block plugin can have at most one tag and the value of the tag must be one of the following:

* `globalExtensions`
* `purposeBuiltApp`
* `customProjectTool`
* `extensionsAdmin`

```json
  "metadata": {
      "tags": [
          "globalExtensions"
      ]
  }
```



## Custom Block Plugin Client

We provide the node package [`@qualtrics/custom-block-plugin-client`](https://www.npmjs.com/package/@qualtrics/custom-block-client) that provides an API to interact with the Qualtrics product and Developer Platform Features.

*Custom Block* plugins have access to a subset of the API provided through the [Developer Platform Plugin Client](../../../docs/plugins/tooling/com-plugin-client.md). See the table below for a list of the APIs available to *Custom Block* Plugins:

| API | Description | Plugin Client Command Reference |
| - | - | - |
| `initialize` | Initializes the custom block so it can render within Qualtrics. This is already configured for you when you create a custom block plugin using `xmt create plugin -t custom_block`. | [Plugin Client `initialize`](../tooling/com-plugin-client.md#initialize) |
| `getContext` | Get context about the currently running plugin from Qualtrics. | [Plugin Client `getContext`](../tooling/com-plugin-client.md#getcontext) |
| `getText` | Retrieve localized strings from the Plugin's translation files. | [Plugin Client `getText`](../tooling/com-plugin-client.md#gettext) |
| `fetch` | Make API requests outside of Qualtrics | [Plugin Client `fetch2`](../tooling/com-plugin-client.md#fetch2) |
| `qualtricsApiFetch` | Make API requests to the [Qualtrics Public API](https://api.qualtrics.com) | [Plugin Client `qualtricsApiFetch2`](../tooling/com-plugin-client.md#qualtricsapifetch2) |
| `getConfig` | Retrieve configuration values of an extension. | [Plugin Client `getConfig`](../tooling/com-plugin-client.md#getconfig) |

## Render External Content

To render external content in your *Custom Block* Plugin instead of using the extension SDK build toolkit, you will need to update the configuration files for your extension and plugin.

In this example, we are configuring [www.example.com](www.example.com) as the content to render into the plugin area.

In your plugin’s *config.json*, you will need to add a new top-level property `entrypoint` to specify the URL of the content to render:

```json
  "entrypoint": {
      "root": {
          "url": "https://www.example.com"
      }
  }
```

In your Extension *[manifest.json](../../extensions/features/fou-manifest.md#manifest-properties)*, you will need to specify the domain as allowed in order for the content to be rendered:

```json
  "validDomains": [
      "*.example.com"
  ],
```

After making these changes, your plugin will render the content from [www.example.com](www.example.com) inside Qualtrics!

![Render external content inside custom block example](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/custom_block_plugin/custom_block_entrypoint_example.png)
