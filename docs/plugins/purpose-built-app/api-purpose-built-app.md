---
stoplight-id: zvzgi3zzopxs0
---

# *Purpose-built App* API Reference

## Introduction

This page provides an exhaustive list of all the configuration options available for *Purpose-built App* plugins. For a guide on how to create a *Purpose-built App* plugin, see [the quickstart guide](../purpose-built-app/qui-purpose-built-app.md). For an explanation of available features, see [the deep dive](../purpose-built-app/fou-purpose-built-app.md).

*Purpose-built App* Plugins are currently in an **early access** state.





<!-- theme: warning -->

> ***Purpose-built Apps* are still in Early Access**
>
> Over the coming months, the format for configuring *Purpose-built Apps* will change slightly in ways that may break your app. The changes will be relatively small, but they could impact your app. If you are planning to release your app in the near term, please take the [developer relations survey](https://qxm.co1.qualtrics.com/jfe/form/SV_aXH0MQvJLxp7Wg6) so a Qualtrics representative can make these changes go as smoothly as possible for you.

## Config Properties

This section has a table with the full list of configuration properties that are specific to *Purpose-built Apps* inside of the *config.json* file of the plugin. All of these properties should be present at the top level inside of the `metadata` property in that file unless stated otherwise.

<!-- theme: warning -->

> **Constant Properties**
>
> The `portalType`, `tags` and `type` properties should not be changed.

| Property                   | Type         | Description                                                                                                                       | Required |
| -------------------------- | ------------ | --------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `type`                     | string       | should always be `"purposeBuiltApp"`                                                                                              | Yes      |
| `tags`                     | string array | must contain `"purposeBuiltApp"`                                                                                                  | Yes      |
| `requirements`             | object       | see [Requirements](#requirements)                                                                                                 | No       |
| `order`                    | number       | The order in which the app should appear. Apps are sorted by this property.                                                       | No       |
| `shouldQualtricsBeVisible` | boolean      | If `false`, the user will not be able to switch from this app to the main Qualtrics experience.                                   | No       |
| `tabs`                     | object       | see [Tabs Properties](#tab-properties)                                                                                            | Yes      |
| `portalData`               | object       | Describes style properties for the whole pba.                                                                                     | No       |
| `portalData.headerColor`   | string       | The color of the header in the app. Available options can be found [here](./fou-purpose-built-app.md#customize-the-look-and-feel) | No       |
| `portalData.logoUrl`       | string       | URL for the logo that can replace the Qualtrics logo in the top left hand corner of the app                                       | No       |
| `configurationSettings`    | object       | see [Configuration Settings](#configuration-settings)                                                                             | No       |

## Configuration Settings

| Property                                               | Type         | Description                                                                                                                                               | Required |
| ------------------------------------------------------ | ------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `configurable`                                         | boolean      | Whether the user can configure the app. If set to `false` no other properties are permitted in the `configurationSettings` object.                        | Yes      |
| `allowTabNameCustomization`                            | boolean      | Whether users can customize the names of tabs in the app. When set to `false`, tab names will be locked to their default values. Defaults to `true`.                        | No      |
| `multiInstanceConfiguration`                           | object       | The configuration for the multi-instance configuration.                                                                                                   | No       |
| `multiInstanceConfiguration.authType`                  | boolean      | The type of authorization that will be used for instances of the app. For now, `"roleService"` is the only available option.                              | Yes      |
| `previewOptions`                                       | object       | Contains all the fields to define how the preview on the configuration page should look.                                                                  | Yes      |
| `previewOptions.breadcrumbType`                        | string       | The type of breadcrumb to display. `DashboardBreadcrumb` is the only valid option right now.                                                              | No       |
| `previewOptions.previewElements`                       | object array | An array of preview elements that should appear in the preview.                                                                                           | Yes      |
| `previewOptions.previewElements.type`                  | string       | The type of preview content to display. It must be `"basicPreviewElement"` or `"announcement"`.                                                           | Yes      |
| `previewOptions.previewElements.previewComponent`      | string       | The preview component to show for a `basicPreviewElement`. Valid options are `"DashboardUpperPanel"`, `"ChartsContent"`, `"CardsContent"`                 | Yes      |
| `previewOptions.previewElements.announcementType`      | string       | The preview component to show for an `announcement`. Valid options are `"DashboardAnnouncement"` and`"LocationAssistAnnouncement"`.                       | Yes      |
| `previewOptions.configurationPanel`                    | object array | An array of panels that display as tabs on the configuration page. See [Configuration Panel](#configuration-panel) for the properties of each panel       | Yes      |

## Configuration Panel

| Property | Type | Description | Required |
| --- | --- | --- | --- |
| `id` | string | The id of the panel. Any unique value is acceptable | Yes |
| `path` | string | The path for the panel. | Yes |
| `name` | object | The name of the panel. Either `key` or `value` must be set | Yes |
| `name.key` | string | The translation key for the name of the panel | Yes |
| `name.value` | string | The name of the panel | Yes |
| `iconName` | string | Icon selected from the list of available Tab Icons [link](./fou-purpose-built-app.md#tab-icons) | Yes |
| `paneType` | string | The type of panel to display. Valid options are `"sections"` and `"announcement"`. | Yes |
| `sections` | object array | An array of sections within a pane. Only for the `"sections"` pane type | Yes |
| `sections.id` | string | The ID of the section. Determines the section's contents. Valid values are `"SupportContact"`, `"Deactivate"`, `"TabsSection"`, `"EditLogo"`, `"EditTheme"`, and `"EnablementConfigurator"` | Yes |
| `sections.name` | object | The name of the section. Only applicable when the section's `id` is set to `"EnablementConfigurator"`. Either `key` or `value` must be set | No |
| `sections.name.key` | string | The translation key for the name of the section | Yes |
| `sections.name.value` | string | The name of the section | Yes |
| `announcementKey` | string | Only applicable when `paneType` is set to `"announcement"`. The translation key for the announcement text | No |
| `kind` | string | Only applicable when `paneType` is set to `"announcement"`. Accepted values are `"dashboardViewerAnnouncement"` and `"locationAssistAnnouncement"` | No |

## Tab Properties

There are a few different types of tabs that can be used in a Purpose-built App. They are as follows:

* `multiPageDashboardTab` - A tab that displays a specific page of a multi-page dashboard.
* `purposeBuiltAppTabPlugin` - A tab that displays a single page of content that is defined by a *Custom Block* plugin.
* `content` - A tab that displays a single page of content inside of an iframe. The location to fetch the content from is defined by the `href` property.

| Property                                     | Type     | Description                                                                                                                                                                                  | Applicable Tab Type        | Required                                                  |
| -------------------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------- | --------------------------------------------------------- |
| `type` | string | Defines the type of tab. Valid options are `"content"`, `"purposeBuiltAppTabPlugin"`, and `"multiPageDashboardTab"` | All | Yes |
| `themeType` | string | Theme style selected when the tab is active | All | Yes |
| `iconName` | string | Icon selected from the list of available Tab Icons [link](./fou-purpose-built-app.md#tab-icons) | All | Yes |
| `order` | number | Defines tab display order in the side navigation | All | No |
| `requirements` | object | Defines the permissions required for a user to be able to view this tab. See [Requirements](#requirements) for details on how to configure this. | All | No |
| `pluginId` | string | Unique ID of the *Custom Block* Plugin being used as a *Custom Tab* | `purposeBuiltAppTabPlugin` | Yes |
| `globalWrapperConfig.tabsListType` | String | Type of `tabsList` for blocking navigation menus from the Global Wrapper. Must be `allowList` or `blockList`.  See [Global Wrapper Menu](./fou-purpose-built-app.md#global-wrapper-menu). | `content` | No |
| `globalWrapperConfig.tabsList` | String[] | List of tabs for blocking navigation menus from the Global Wrapper. See [Global Wrapper Menu](./fou-purpose-built-app.md#global-wrapper-menu). | `content` | No |
| `id` | string | Unique tab identifier, a human-readable id recommended | `content`, `multiPageDashboardTab` | Yes |
| `name` | string | The name of the tab. It will be displayed if `nameKey` is not provided. | `content`, `multiPageDashboardTab` | No |
| `nameKey` | string | Translation key from your plugin's translation file. The text will be displayed as the title of the tab. | `content`, `multiPageDashboardTab` | Yes |
| `href` | string | Defines the URL which will be loaded when user navigates to the tab | `content` | Yes |
| `translationURL` | string | It looks like the developer is allowed to provide this field, but it will be overridden. | `content`, `multiPageDashboardTab` | No |
| `URLAllowList` | string[] | List of regular expressions to determine which URLs can always be opened in the given tab. If tab is enabled and visible for user these values will be included in portals allowed URLs list | `content` |  No |
| `configurationSettings` | object | Configuration settings for the tab. | `content`, `multiPageDashboardTab` | No |
| `configurationSettings.configurable` | boolean  | If set to `true`, the the tab will be configurable to the user. | `content`, `multiPageDashboardTab` | Yes |
| `configurationSettings.tabTitle` | object | Translation key for the tab title. | `content`, `multiPageDashboardTab` | Yes |
| `configurationSettings.tabTitle.value` | string | Translation key for the tab title. | `content`, `multiPageDashboardTab` | Either `value` or `key` is required for `tabTitle`. |
| `configurationSettings.tabTitle.key` | string | Translation key for the tab title. | `content`, `multiPageDashboardTab` | Either `value` or `key` is required for `tabTitle`. |
| `configurationSettings.tabDescription` | object | Translation key for the tab title. | `content`, `multiPageDashboardTab` | Yes |
| `configurationSettings.tabDescription.value` | string | Translation key for the tab title. | `content`, `multiPageDashboardTab` | Either `value` or `key` is required for `tabTitle`. |
| `configurationSettings.tabDescription.key` | string | Translation key for the tab title. | `content`, `multiPageDashboardTab` | Either `value` or `key` is required for `tabDescription`. |
| `configurationSettings.defaultEnabledState` | boolean | Indicates the initial state of configurable tabs. When set to `false`, the tab will not be shown to users until the App configuration owner turns it on. | `content`, `multiPageDashboardTab` | Yes |
| `configurationSettings.activeForGlobalWrapperConfigTypes` | object | Helps determine what tab should be highlighted based on the content being displayed. | `content` | Yes |
| `configurationSettings.activeForGlobalWrapperConfigTypes.contextType` | string | The type of context that the tab should be active for. For example, a tab that displays a project might have `contextType: "Project"` | `content` | Yes |
| `configurationSettings.activeForGlobalWrapperConfigTypes.resourceType` | string | The type of resource that the tab should be active for. For example, a tab that displays a survey project might have `resourceType: "SurveyProject"` | `content` | No |
| `configurationSettings.activeForGlobalWrapperConfigTypes.subresourceType` | string | The type of sub-resource that the tab should be active for. For example, a tab that displays a survey inside a survey project might have `subresourceType: "Survey"` | `content` | No |
| `configurationSettings.activeForGlobalWrapperConfigTypes.resourceId` | string | ID of a specific resource that the tab should be active for. For example, a tab that displays a specific dashboard might have `resourceId: "<dashboard-id>"` | `content` | No |

## Custom Tab Properties

<!-- theme: warning -->

> **Deprecation Notice**
>
> [*Custom Block* plugins](../custom-block/ove-custom-block.md) can currently contain some metadata that lets them configure how a *Purpose-built App* plugin should render a tab that uses it. This functionality will be deprecated in the future to make sure all configuration for *Purpose-built Apps* is done through the *Purpose-built App* plugin.

This table contains properties unique to a *Custom Tab* found in its *config.json* file:

| Property                                    | Type         | Description                                                                                                                                              | Required |
| ------------------------------------------- | ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `configurationSettings.configurable`        | Boolean      | If set to `true`, the the tab will be configurable to the user.                                                                                          | `true`   |
| `configurationSettings.tabTitle`            | String       | Translation key for the tab title.                                                                                                                       | `true`   |
| `configurationSettings.tabDescription`      | String       | Translation key for the tab description.                                                                                                                 | `true`   |
| `configurationSettings.defaultEnabledState` | Boolean      | Indicates the initial state of configurable tabs. When set to `false`, the tab will not be shown to users until the App configuration owner turns it on. | `true`   |
| `attachmentPoints`                          | Object array | A List of *Purpose-built App* Plugins to which the Custom Block is                                                                                       | `false`  |
| `attachmentPoints.appId`                    | String       | The Unique ID of a particular *Purpose-built App* Plugin.                                                                                                | `true`   |
| `attachmentPoint.order`                     | Number       | Defines the descending order in which tab should be displayed in the left-side navigation.                                                               | `false`  |

<!-- theme: info -->

> **Override Values**
>
> Fields like `requirements`, `themeType`, `iconName` override values defined inside Custom Tab metadata.

## Requirements

Requirements can be defined top level in the metadata of the `config.json` file and within each tab within that config. It defines a list of permissions that a user must have turned on in order to see the app or tab. Most *Purpose-built-apps* do not need to use this. To control access to the app, you should use the privileges that are automatically created for your extension. If you need this feature to further restrict access to particular tabs, then [reach out to a Qualtrics representative](https://qxm.co1.qualtrics.com/jfe/form/SV_aXH0MQvJLxp7Wg6) who will help you find the right permissions to add to your configuration.

| Property                | Type     | Description                                                                                                                             | Required |
| ----------------------- | -------- | --------------------------------------------------------------------------------------------------------------------------------------- | -------- |
| `accountPermissions`    | String[] | List of Account Permissions which need to be fulfilled in order to display to the end user                                              | No       |
| `brandPermissions`      | String[] | (Will be deprecated soon) List of Brand Permissions which need to be fulfilled in order to display to the end user                      | No       |
| `configurerPermissions` | String[] | List of permissions that must be enabled in order for the user to be able to change the configuration of the app.                       | No       |
| `features`              | String[] | (Will be deprecated soon) List of Feature Flippers which need to be turned on in order to display to the end user                       | No       |
| `requireQualtrics`      | Boolean  | If this is set to true, then the portal will only appear to the user if they also have access to the regular Qualtrics product as well. | No       |

<!--
title: Example requirements (config.json)
lineNumbers: true
-->

```json
"requirements": {
    "accountPermissions": ["AccountPermissions.useTickets"],
    "brandPermissions": ["BrandPermissions.xmMobileAccess"],
    "configurerPermission": ["AccountPermissions.useTickets"],
}
```


