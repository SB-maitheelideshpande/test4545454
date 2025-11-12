---
stoplight-id: krum91fwvdakm
---

# Purpose-built App Quickstart

## What are Purpose-built App Plugins

*Purpose-built App* (PBA) Plugins, are unique experiences for Qualtrics users that present a subset of the full Qualtrics experience along with bespoke functionality. They are great for simplifying the Qualtrics experience for a group of users that need to accomplish a specific task.

*Purpose-built App* Plugins are currently in an **early access** state.





## Objectives

By the end of this guide, you will:

1. **Learn** the basics of *Purpose-built App* Plugins.
2. **Create** a *Purpose-built App* Plugin that links to an external website.

<!-- theme: warning -->

> ***Purpose-built Apps* are still in Early Access**
>
> Over the coming months, the format for configuring *Purpose-built Apps* will change slightly in ways that may break your app. The changes will be relatively small, but they could impact your app. If you are planning to release your app in the near term, please take the [developer relations survey](https://qxm.co1.qualtrics.com/jfe/form/SV_aXH0MQvJLxp7Wg6) so a Qualtrics representative can make these changes go as smoothly as possible for you.

## Prerequisites

Before continuing with this guide we recommend that you review and complete these prerequisites:

* Complete the [**XM Extension Quickstart**](../../extensions/qui-extensions.md)

## Quick Start

By the end of this guide, you will have created a *Purpose-built App* Plugin that shows the Qualtrics ticketing page as well as a custom UI that you can create. It will look something like this:

![Example PBA](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/CustomTab.png?raw=true)

### Step 1: Initialize *Purpose-built App* Plugin

1. Open a shell window
2. Navigate to the *hello_world* directory you made in the [Extension Quickstart](../../extensions/qui-extensions.md) guide.
3. Run this `xmt` command to create a *Purpose-built App* Plugin:

   <!--
   title: Create Purpose-built App Plugin
   -->

   ```sh
   xmt create plugin -t purpose_built_app -n "My first PBA"
   ```

4. Decide if you'd like to add a connection to your new plugin. You can learn more about connections in the **[Setting up Authentication](../../extensions/features/fou-authentication.md)** guide. It is NOT required to add a connection to finish this quickstart guide.

   <!--
   title: Select No thanks
   -->

   ```sh
   ? Would you like to add a connection to your new plugin?:
   Add new connection
   Learn more
   ▸ No thanks
   ```

Once complete, you should see a *config.json* file in the *plugins/my_first_pba/* directory that should look like this:

<!--
title: App Definition (config.json)
lineNumbers: true
-->

```json
{
  "id": "PLUG_ID",
  "type": "purpose_built_app",
  "metadata": {
    "tags": ["purposeBuiltApp"],
    "type": "purposeBuiltApp",
    "href": "",
    "portalType": "INTERNAL",
    "requirements": {
      "AccountPermissions": [],
      "BrandPermissions": [],
      "features": []
    },
    "tabs": [
      {
        "nameKey": "tabName",
        "type": "content",
        "id": "home",
        "iconName": "TicketsIcon",
        "href": "/homepage/ui",
        "themeType": "green",
        "activeForGlobalWrapperConfigTypes": [
          {
            "contextType": "Tickets"
          }
        ],
        "URLAllowList": ["/homepage/*"],
        "requirements": {
          "AccountPermissions": []
        }
      }
    ]
  }
}
```

### Step 2: Submit Your Extension

Perform these actions to submit your extension to the Qualtrics *Extension Registry*:

2a. In a shell window, ensure your location is in the directory of your desired extension (navigate to it if needed).

2b. Run this command to automatically and continuously sync changes to your extension:

   <!--
   title: Sync Extension Changes
   -->

   ```json
   xmt develop extension
   ```

<!-- theme: info -->

> **Submitting extensions**
>
> If you prefer, you can submit changes manually using the `xmt submit extension` command. However, it's usually easier to to let the `xmt develop extension` command submit all your changes for you.

2c. Verify that the output of the command indicates that the sync was successful and files are being monitored for changes.

### Step 3: Share Your Purpose-built App

It's time to look at your new Purpose-built App, but before you can view it, you need to share it with a Qualtrics brand. You can share it to your [Qualtrics Developer Brand](../../tooling/fou-developer-brand.md) (QDB), or any other brand you'd like. Follow the steps below for whichever option you'd like to follow for sharing.

<!-- theme: warning -->
> **New Extension Sharing Delay**
>
> You may have to wait **15-20 minutes** for your extension to propagate to relevant Qualtrics resources before successfully sharing or publishing it.

<!--
type: tab
title: Qualtrics Developer Brand
-->

* Login to the [Qualtrics Developer Portal](https://developer.qualtrics.com/developer/portal/) with the same XM Developer account you used to create your extension.
* Navigate to the **Extensions** section.
* Find and click on the extension that contains your *Purpose-built App* Plugin.
* Click on the *Versions* tab.
* Click on the *Preview this version* button on the far right side of the page.
* Once successful, click the user icon in the top right of the screen and select *Launch QDB Instance*.
* Login to your Qualtrics Developer Brand (QDB) with the same XM Developer account you used to create your extension.

<!--
type: tab
title: Other brands
-->

* Login to the [Qualtrics Developer Portal](https://developer.qualtrics.com/developer/portal/) with the same XM Developer account you used to create your extension.
* Navigate to the **Extensions** section.
* Find and click on the extension that contains your *Purpose-built App* Plugin.
* Click on the *Share* tab.
* Click on the *Share* button on the far right side of the page.
* Fill out the form and click *Share*.
* Log in to the brand you shared your extension with.

<!-- type: tab-end -->

<!-- theme: info -->

> **Different environments for logging in**
>
> Qualtrics employees may be logged in to a non-production environment. You may want to view the developer portal in any of these environments:
>
> * [beta](https://b1-prv.qualtrics.com/developer/portal)
> * [staging](https://g1-cmh.qualtrics.com/developer/portal)
> * [production](https://developer.qualtrics.com/developer/portal)
> * [LDAP](https://developer-portal-ui.eng.qops.net/developer/)
>
> Using LDAP is the preferred method for developing an extension for Qualtrics employees.

### Step 4: Experience Your Purpose-built App

Once in your Qualtrics Developer Brand, click the waffle menu in the top-right corner of the screen and select the name of your *Purpose-built App* plugin. It should navigate to the Qualtrics home page.

![App Switcher to External Website](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/AppSwitcherNewApp.png?raw=true)

## Step 5: Update Your Purpose-built App

Your *Purpose-built App* just shows the Qualtrics home page. It's more likely that you'd like to show a different page that's more relevant to whatever your users need to accomplish. For now, modify it to show the ticketing page instead. To do so, follow these steps:

5a. Open the *config.json* file in your plugin.

5b. Change the `href` field of the `tabs` object to `"/tickets/app"`.

5c. Change the `URLAllowList` field of the `tabs` object to `["/tickets/app"]`.

5d. Add an `activeForGlobalWrapperConfigTypes` object to the `tabs` object with `"contextType": "Tickets"`.

The tabs object should now look like this:

  <!--
   title: Example Ticket Content Tab (config.json)
  -->

```json
"tabs": [
 {
   "nameKey": "TAB_TICKETS",
   "type": "content",
   "id": "TicketsView",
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
   }
 }
]
```

5e. Submit your changes

5f. Log in to the brand you've shared the extension with.

5g. Click on the waffle menu in the top-right corner of the screen and select the name of your *Purpose-built App* plugin. You may need to refresh your account before the changes will appear.

![Refresh account](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/RefreshAccount.png?raw=true)

Your *Purpose-built App* should now show the Qualtrics ticketing page.

<!-- theme: info -->

> **Still can't see changes?**
>
> To see the changes in your extension, you may need to refresh the page either in the Developer Portal or your Qualtrics Developer Brand.

## Step 6: Add a Custom Tab

This section will take you through adding a *Custom Tab* to your *Purpose-built App* Plugin via the flexible [*Custom Block* Plugin](../custom-block/ove-custom-block.md). For this guide, you'll just be displaying custom text, but *Custom Blocks* could be used to build any type of page you want. To create a *Custom Tab*, follow these steps:

6a. Open up a shell window

6b. Navigate to the directory of the extension you created

6c. Run this command to create a `custom_block` Plugin:

   <!--
   title: Create Custom Block
   -->

   ```sh
   xmt create plugin -t custom_block -n "Custom Tab"
   ```

6d. Select **Purpose-built Apps Tab** from the available options:

   <!--
   title: Select Purpose-built Apps Tab
   -->

   ```sh
   ? Select the Custom Block surface:
   Global Navigation
   ▸ Purpose Built Apps Tab (early access)
   Extensions Admin (early access)
   Custom Project Tool (experimental)
   ```

6e. In a separate terminal window, navigate to the newly created custom block plugin directory:

   <!--
   title: Navigate to custom tab directory
   -->

   ```sh
   cd plugins/custom_tab
   ```

6f. Install plugin dependencies:

   <!--
   title: Download needed libraries
   -->

   ```sh
   npm install
   ```

6g. Start the process to continuously build the custom tab as files change:

   <!--
   title: Build frontend
   -->

   ```sh
   npm start
   ```

6h. Once the build completes without errors, you should see new `.js` assets in the *public/* directory of your plugin.

   <!--
   title: Before Frontend Build
   -->

   ```sh
   public
     ├── index.html
     └── translations
         └── EN.json
   ```

   <!--
   title: After Frontend Build
   -->

   ```sh
   public
     ├── index.html
     ├── main.b31fbb4cca55a9d153e3.js
     ├── main.b31fbb4cca55a9d153e3.js.map
     ├── runtime.c94aec37edee06f35305.js
     ├── runtime.c94aec37edee06f35305.js.map
     ├── translations
     │   └── EN.json
     ├── vendors.60e5a3388cb44cefc027.js
     └── vendors.60e5a3388cb44cefc027.js.map
   ```

6i. Link your *Custom Tab* to the *Purpose-built App* plugin you created in [this step](#step-1-initialize-purpose-built-app-plugin) by adding this object to the `tabs` array in the *plugins/my_first_pba/config.json* file:

   <!--
   title: Custom Tab Configuration (config.json)
   -->

   ```json
   {
     "type": "purposeBuiltAppTabPlugin",
     "pluginId": "PLUG_ID", // Replace with your Custom Block Plugin ID
     "iconName": "LightBulbIcon"
   }
   ```

6j. Go back to the Qualtrics UI and refresh the page. You should see the new *Custom Tab* in the *Purpose-built App* plugin in the left navigation.

6k. Click on the tab and verify that you see a *Custom Tab* heading. It should look like this:

![CustomTabPlugin](https://github.com/qualtrics/XMExtensionsDocsImages/blob/master/assets/images/pba/CustomTab.png?raw=true)

<!-- theme: info -->

> **Can't see the custom tab?**
>
> If you're still unable to see the *Custom Tab*, try refreshing your account as described in [this section](#step-5-update-your-purpose-built-app).
> If that still doesn't work, make sure your *Custom Tab* plugin is part of the same extension as the *Purpose-built App* plugin. If you created a separate extension for your *Custom Tab* plugin, you'll need to share that extension with the same brand you [shared](#step-3-share-your-purpose-built-app) your *Purpose-built App* plugin with.

You may customize the content and functionality of your *Custom Tab* to consume Qualtrics or external APIs to display relevant data to the users.

## Step 7 (optional): Edit your *Custom Tab*

The *Custom Block* plugin you've added is a React application. Try making some simple changes to the *plugins/src/plugin-app/plugin-app.tsx* file. Once your changes have been submitted, you'll see the changes reflected in your *Custom Tab*.

## What's Next?

Well done on creating a *Purpose-built App* plugin!

Next you can review the *Purpose-built App* [Deep Dive](./fou-purpose-built-app.md) to learn more about *Purpose-built Apps*, or check out the [*Custom Block* Plugin](../custom-block/ove-custom-block.md) documentation to learn more about what custom blocks are capable of.


