---
stoplight-id: 8izvhbrdgjp3c
---

# Purpose-built App Deep Dive





## Objectives

This page describes all of the functionality made available through *Purpose-built App* plugins. It will help you:

1. **Learn** the details of *Purpose-built App* plugins
2. **Modify** your existing *Purpose-built App* plugin to add more functionality

<!-- theme: warning -->

> ***Purpose-built Apps* are still in Early Access**
>
> Over the coming months, the format for configuring *Purpose-built Apps* will change slightly in ways that may break your app. The changes will be relatively small, but they could impact your app. If you are planning to release your app in the near term, please take the [developer relations survey](https://qxm.co1.qualtrics.com/jfe/form/SV_aXH0MQvJLxp7Wg6) so a Qualtrics representative can make these changes go as smoothly as possible for you.

## Prerequisites

Before continuing with this guide, we recommend that you review and complete these:

* [**Purpose-built App Quickstart**](./qui-purpose-built-app.md)

If you want to create a custom tab to display in your *Purpose-built App* plugin, you should also review:

* [**Custom Block Quickstart**](../custom-block/qui-custom-block.md)

## What is a *Purpose-built App*?

*Purpose-built App* plugins enable you to combine Qualtrics features and custom functionality into a cohesive and simplified user experience.

Some Qualtrics users only require subsets of the Qualtrics platform to do their jobs. You can create *Purpose-built App* Plugins for them to reduce friction, increase efficiency, and even provide custom functionality with a tailored and user-centered experience.

For example, here's a picture of a *Purpose-built App* that was made to help users look at feedback on a dashboard and resolve tickets.

![Example Purpose-built App](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/themeType.png?raw=true)

## Supported Features

### Display Qualtrics pages

You can display Qualtrics pages in your *Purpose-built App* by setting up a `content` tab in your. To do so, you need to configure a tab to have the URLs for the page you want to show. For example, here's a config that will display the ticketing page:

<!--
title: Ticketing tab (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
  "tabs": [
    {
      "nameKey": "tabName",
      "type": "content",
      "id": "home",
      "iconName": "TicketsIcon",
      "href": "/tickets/app",
      "themeType": "green",
      "activeForGlobalWrapperConfigTypes": [
        {
          "contextType": "Tickets"
        }
      ],
      "URLAllowList": ["/tickets/app*"],
      "requirements": {
        "AccountPermissions": []
      },
      "order": 1
    }]
  }
}
```

Which will produce a tab that looks something like this:

![Example tab](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/AppWithTickets.png?raw=true)

To display a Qualtrics page, the field `type` must be set to `content`, and the `id` field must be unique across all of your tabs. The `id` will display in the URL when user's visit the tab, so it should be a short, friendly string.

The most important fields in that configuration are `href` and `URLAllowList`. The `href` field is a regular expression that specifies the path of the Qualtrics page you want to display. That is the page that will be displayed when a user clicks on the tab. In the example above, The `URLAllowList` field specifies the URL patterns that will be allowed to appear inside the tab.

<!-- theme: warning -->

> **`URLAllowList` should not overlap**
>
> Your *Purpose-built App* may end up with several tabs that display Qualtrics pages. It is important that the paths provided across your tabs do not overlap. For example, if you have a tab that displays the `/tickets/app` page, then you should not have a tab that displays the `/tickets/app/create` page.
> If you have overlapping URLs, then a user may try to click a link to a page your app supports, but the *Purpose-built App* will not know which tab to display the page in if it could be one of several tabs.

### Display Custom Blocks

[*Custom Blocks*](../custom-block/ove-custom-block.md) are custom pages that allow you to make any page you'd like. The [Quickstart guide](./qui-purpose-built-app.md) includes a step by step guide that shows you how to create a *Custom Block* and display it in your *Purpose-built App*.

There are only a couple of fields that you need to configure to display a *Custom Block* in your *Purpose-built App*. The `type` field must be set to `purposeBuiltAppTabPlugin`, and the `pluginId` field must be the plugin ID of the *Custom Block* plugin. You create this config inside of the tabs array of your *Purpose-built App* plugin config, and it will look something like this:

<!--
title: Example custom tab configuration (config.json)
lineNumbers: true
-->

```json
{
  "type": "purposeBuiltAppTabPlugin",
  "pluginId": "PLUG_1b649f3f-160a-444c-b2cc-f21209cb2898",
  "iconName": "LightBulbIcon",
  "themeType": "blue",
  "order": 2
}
```

A configuration like that should result in a tab that looks something like this:

![Example tab](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/CustomTab.png?raw=true)

### Navigation With Custom Blocks

You may want to add links in your *Custom Block* plugin that navigate the user to another tab within your *Purpose-built App*. To do this, use the `changePbaTab` function from the Custom Block SDK:

```javascript
// In your Custom Block's React component. `client` is automatically passed into your component via props.
client.changePbaTab('some-other-tab');
```

The argument for this function is a tab ID as a string. To switch to a tab defined in your *Purpose-built App's* `config.json` file, the argument should match the destination tab's `id` property ([see Tab Properties](api-purpose-built-app.md#tab-properties)). To switch to another *Custom Block* tab, the argument should match the `pluginId` of the destination *Custom Block* tab.

### Customize the look and feel

There are several ways to customize the way your *Purpose-built App* looks.

#### Tab icons

You must choose an icon to display for each of your tabs. You do that by setting the `iconName` field inside the tab object. You can select from this list of icons:

| Icon Name           | Icon                                                                                                                                                    |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `AgentCoachingIcon` | ![Agent coaching icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-agentcoaching.svg?raw=true)               |
| `BookIcon`          | ![Book icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-book.svg?raw=true)               |
| `ClipboardIcon`     | ![Clipboard icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-clipboard.svg?raw=true)     |
| `CollectionIcon`    | ![Collection icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-collection.svg?raw=true)   |
| `ConversationIcon`  | ![Conversation icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-feedback.svg?raw=true)   |
| `DashboardIcon`     | ![Dashboard icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-insights.svg?raw=true)      |
| `Employee360Icon`   | ![Employee 360 icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-360.svg?raw=true)        |
| `FeedbackIcon`      | ![Feedback icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-satisfaction.svg?raw=true)   |
| `GlobeLanguageIcon` | ![Globe language icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-globe.svg?raw=true)    |
| `HeartIcon`         | ![Heart icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-pulse.svg?raw=true)             |
| `HomeIcon`          | ![Home icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-home.svg?raw=true)               |
| `LightBulbIcon`     | ![Light bulb icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-ideas.svg?raw=true)        |
| `MailIcon`          | ![Mail icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-messages.svg?raw=true)           |
| `RecognitionIcon`   | ![Recognition icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-rewards.svg?raw=true)     |
| `SearchHomeIcon`    | ![Search home icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-search.svg?raw=true)      |
| `SpeedometerIcon`   | ![Speedometer icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-performance.svg?raw=true) |
| `TicketsIcon`       | ![Tickets icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-tickets.svg?raw=true)         |
| `VideoIcon`         | ![Video icon](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/tabIcons/app-icon-color-video.svg?raw=true)             |

#### Theme type

You can add color to tabs using `themeType`. It applies a colorful gradient to the background. For example, this picture shows the `themeType` set to `"blue"`:

![Theme type example](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/themeType.png?raw=true)

Valid values for the theme type are:

* `"blue"`
* `"green"`
* `"greenblue"`
* `"purple"`
* `"yellow"`

#### Ordering

The `order` field exists in two places. At the top level of the `metadata` object in your *config.json* file, the `order` field determines which order the app appears in when users are selecting their app.

![App chooser](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/AppChooser.png?raw=true)

The `order` field can also be set on the individual tab objects that are inside the `tabs` array to determine which order the tabs on the left hand side of your app will appear in. If you don't set this field, then the tabs will appear in the order they appear in the `tabs` array.

For example, your *config.json* file may look something like this once you've set the order.

<!--
title: order configuration (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
    "order": 5,
    "tabs": [
      {
        ...
        "order": 2
      },
      {
        ...
        "order": 1
      }]
  }
}
```

### Global Wrapper Menu

If the *Purpose-built App* contains a tab which displays a Qualtrics page, the tab can be configured to hide items on the Global Wrapper's tier-two navigation menu.

![Global Wrapper Menu](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/GlobalWrapperNavMenu.png?raw=true)

To hide these menus, configure the `globalWrapperConfig` field within your tab. `globalWrapperConfig.tabsListType` field may have a value of `blockList` or `allowList` to respectively hide the menu items in `tabsList` or hide menu items not in the list.

For example, the following tab configuration would hide the "Workflows" menu in the first tab.

<!--
title: Example globalWrapperConfig tab configuration (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
    "order": 5,
    "tabs": [
      {
        ...
        "globalWrapperConfig": {
          "tabsListType": "blockList",
          "tabsList": ["SurveyProject.TriggersSection"]
        }
      }]
  }
}
```

The following tab names may be used in `tabsList`.

| Tab Name                                                  | Tab Name Text                                                                                  |
| --------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `SurveyProject.DistributeSection`                         | Distributions                                                                                  |
| `SurveyProject.EditSection`                               | Survey                                                                                         |
| `SurveyProject.PaginatedReportsSection`                   | Reports                                                                                        |
| `SurveyProject.ResponsesSection.CrosstabsIqSection`       | Data & Analysis -> Crosstabs iQ                                                                |
| `SurveyProject.ResponsesSection.PredictIqSection`         | Data & Analysis -> Predict iQ                                                                  |
| `SurveyProject.ResponsesSection.ResponseWeightingSection` | Data & Analysis -> Weighting                                                                   |
| `SurveyProject.ResponsesSection.StatwingSection`          | Data & Analysis -> Stats iQ                                                                    |
| `SurveyProject.ResponsesSection.TextToolsSection`         | Data & Analysis -> Text iQ                                                                     |
| `SurveyProject.ResponsesSection.VideoEditorSection`       | Data & Analysis -> Audio & Video                                                               |
| `SurveyProject.ResponsesSection.ViewResponses`            | Data & Analysis -> Data                                                                        |
|                                                           | Data & Analysis (All of the responses section sub-tabs must be hidden to hide Data & Analysis) |
| `SurveyProject.ResultsSection`                            | Results                                                                                        |
| `SurveyProject.TriggersSection`                           | Workflows                                                                                      |

### Allow users to configure the *Purpose-built App*

Some aspects of your *Purpose-built App* can be configured by an admin in the brand that's using it. They can choose to change the name of the app, add announcements or contact email addresses and more. If you choose to let admins configure the app in these ways, you have to add the `configurationSettings` object to your *config.json* file. Once you do that, it will appear in this UI that admins have access to:

![Apps list page](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/AppConfigurationPage.png?raw=true)

Your config will look something like this:

<!--
title: Example custom tab configuration (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
    "configurationSetting": {
      "configurable": true,
      "allowTabNameCustomization": true,
      "defaultEnabledState": false,
      "previewOptions": {
        "previewElements": [
          {
            "type": "announcement",
            "announcementComponent": "DashboardAnnouncement"
          },
          {
            "type": "basicPreviewElement",
            "previewComponent": "DashboardUpperPanel"
          }
        ]
      }
    }
  }
}
```

The `allowTabNameCustomization` property controls whether users can customize the names of tabs in the app. When set to `false`, tab names will be locked to their default values and the following field won't appear. This is useful when you want to maintain consistent tab naming across all instances of your app.

![Preview](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/pba/ConfigurableTabName.png)

The `previewOptions` object determines what will show up in the preview section of the configuration page. Full details on the available options can be found [here](./api-purpose-built-app.md#configuration-settings)

![Preview](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/ConfigurationPreview.png?raw=true)

#### Tab specific configuration

There is also a `configurationSettings` object that can be put inside of each tab in your app. Right now, it only allows admins to disable a tab for their users. In the near future, it will also be able to allow admins to choose specific Qualtrics resources (e.g. dashboards) to be displayed on the tab.

Here's an example of what `configurationSettings` could look like inside of a tab:

<!--
title: Example custom tab configuration (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
    "tabs"[
      {
        ...
        "configurable": true,
        "tabTitle": {"value": "tab title"},
        "tabDescription": {"value": "tab description"}
      }
    ]
}
```

A configurable tab looks like this to the admin doing the configuration:

![Tab configuration](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/ConfigurableTab.png?raw=true)

### Translate

If you would like your *Purpose-built App* to be available in multiple languages, you can translate the user visible fields. Here are all the fields you'll need to translate:

| Field                                              | How to translate                                                                                                                                                                     |
| -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **App name**                                       | The name of your *Purpose-built App* is the same as the plugin name. Translate it using the `name` property in the plugin translation file.                                          |
| **Tab names**                                      | The text shown on each of the tabs is determined by the `nameKey` property inside of each tab. The `nameKey` needs to match an entry in your plugin translation files.               |
| **Tab names on the App Configuration page**        | These can be translated by setting the `configurationSettings.tabTitle.key` property inside of the tab configuration. It must match an entry in the plugin translations files.       |
| **Tab descriptions on the App Configuration page** | These can be translated by setting the `configurationSettings.tabDescription.key` property inside of the tab configuration. It must match an entry in the plugin translations files. |
| **Custom Block strings**                           | Any strings that appear inside of Custom Blocks must be translated in your [Custom Block plugin](../custom-block/ove-custom-block.md).                                               |

### Restrict access

All extensions with *Purpose-built App* plugins automatically have two permissions created for them. One allows users to use the app and the other allows them to configure it on the App Configuration page. For most use cases, this is enough to control access to the app. However, there are a couple extra mechanisms for controlling access that you could also choose to use.

#### Multi-instance apps

You can make it possible for brands to have multiple configurations of your *Purpose-built App*. This is mostly useful for large organizations that would like certain divisions to have separate branding and display different data. For your app to allow multiple configurations, you need to add this to your `configurationSettings` at the top level of your configuration:

<!--
title: Example multi-instance configuration (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
    "configurationSetting": {
      "configurable": true,
      "multiInstanceConfiguration": {
        "authType": "roleService"
      }
      ...
    }
  }
}
```

Then, admins will be able to create new instances (or configurations) from the App Configuration page.

![Create app](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/CreateApp.png?raw=true)

Since organizations can now have more than one instance of the app, the permissions related to your extension are not enough to restrict access to individual instances. The admins using your app will have to use roles to determine who will have access in their organization. You can find documentation on that process [here](https://www.qualtrics.com/support/vocalize/user-admin-cx/managing-dashboard-users-cx/).

#### Requirements

You can define a `requirements` object in your configuration or on specific tabs to further restrict who should have access to them. A configuration that does so looks like this:

<!--
title: Example multi-instance configuration (config.json)
lineNumbers: true
-->

```json
{
  ...
  "metadata": {
    ...
    "requirements": {
      "AccountPermissions": ["useVocalize"],
      "BrandPermissions": ["useCXActionPlanning"]
    },
    "tabs": [
      {
        ...
        "requirements": {
          "AccountPermissions": ["useVocalize"],
          "BrandPermissions": ["useCXActionPlanning"]
        },
      }
    ]
  }
}
```

<!-- theme: warning -->

> **Picking requirements**
>
> Most *Purpose-built Apps* do NOT need to use the requirements object.
>
> Access to the app should be controlled by the privileges associated with the extension or by setting it up as a [multi-instance app](#multi-instance-apps).
>
> If you need to restrict access to individual tabs to particular users, then you may want to use a `requirements` objects on those tabs. To do so, please [reach out to a Qualtrics representative](https://qxm.co1.qualtrics.com/jfe/form/SV_aXH0MQvJLxp7Wg6) who will help you find the right permissions to add to your configuration. Even this is often unnecessary, because the Qualtrics pages you can include in `content` tabs have empty states for users that do not have access to them.


