---
stoplight-id: hswl5k2zsaum2
---

# Survey Question Plugin Quickstart

*Survey Question* Plugins empower you to create special questions to meet non-standard use cases.

These custom questions are displayed next to standard Qualtrics questions, making them easy to find and intuitive to use.

*Survey Question* Plugins make collecting data more understandable and intuitive through custom Survey-Building and Survey-Taking visualizations.

*Survey Question* Plugins are currently in an **early access** state.





This guide describes how to create and run a Qualtrics *Survey Question* Plugin within an existing XM Extension. To get the most out of it, code along as you read.

## Prerequisites

Before starting, ensure you’ve met these prerequisites:

* Completed the [Extension Quickstart](../../extensions/qui-extensions.md) guide
* Created a new Survey and configured it to use the new [Simple Layout](https://www.qualtrics.com/support/survey-platform/survey-module/look-feel/simple-layout/)

## Create and Run a Survey Question Plugin

### Step 1: Initialize *Survey Question* Plugin

Navigate to your *hello_world* directory you created in the [Extension Quickstart](../../extensions/qui-extensions.md) guide.

Run this `xmt` command to initialize a *survey_question* Plugin:

```sh
xmt create plugin -t survey_question -n <NAME>
```

* The `-n` flag &mdash; allows you to provide a name for the Plugin, which, in this case, is *"My Survey Question Plugin"*.
* The `-t` flag &mdash; indicates the *Plugin Type*, meaning which part of the Qualtrics platform you will extend. In this case the *Plugin Type* is `survey_question`.

After running this command your *hello_world/plugins/my_survey_question_plugin* directory should look like this:

![QTP Survey Plugin Folder Structure](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_folders.png)

The directory contents are discussed in more detail in the full Survey Question Plugin guide, but for right now, the two most important folders are *public* and *src*.

When making modifications to your Plugin, do all of your coding inside the *src* directory. The *public* directory contains the code that is actually rendered by the browser. It is populated by the build which we’ll cover later. Before building your new Plugin, you must first get it registered within your account so that you can create instances of your question within a survey.

### Step 2: Set Up Your Extension

The Qualtrics Survey platform ensures that end users can only add a *Survey Question Plugin* to their surveys if they have the associated *Extension* enabled on their brand.

Because of this, you must `submit` and `install` your newly-generated Extension before you can interact with it.

#### Submit Your Extension

**2.1:** Open your plugin’s *config.json* file.

**2.2:** Replace the template Question Type Name ID in `metadata.name` with your own, following the *@organization/question-type-name* pattern (e.g. *@AcmeInc/appointment-scheduler*)

<!-- theme: warning -->
> **No Spaces Allowed in Name Field**
> Do not include spaces in the string value for the `metadata.name` field, otherwise you will encounter errors when trying to submit your Extension.

**2.3:** Ensure you are logged into XMT

```sh
xmt view session
```

If you do not have an active session then login with this command

```sh
xmt init
```



**2.4:** You can use the `xmt develop` command to watch for changes and sync individual files instead of submitting the extension every time you update your extension. In the same directory as the extension and *manifest.json*, run the following command:

```sh
xmt develop extension
```

The `develop` command will use a [prerelease version](../../extensions/glo-extensions.md#prerelease-extension-development) of your extension.

Your Extension should now appear in your Qualtrics Developer Portal’s Extensions page

![QTP Extension List](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_iconpick_ui.png)

#### Share Your Extension

<!-- theme: warning -->
> **Can't See Your Extension?**
>
> The first time you run `xmt develop extension` or `xmt submit extension` it may take up to **20 minutes** for your Extension to appear in a Qualtrics brand that you have shared it with. All subsequent invocations of those commands result in very quick updates to your Extension in any brands that you have shared it with.

In order to review and iterate on your Extension, you need to [share](../../extensions/features/fou-collaboration.md#how-do-i-share-an-xm-extension) it with a Qualtrics brand.  We recommend the following order for deciding which brand to share with during development:

1. [Developer Brand](../../tooling/fou-developer-brand.md) (most recommended)
2. Shared sandbox brand
3. Production brand (least recommended)

<!-- theme: info -->
> **Extension installation requires a Brand Admin user.**

If your user account is not a Brand Admin, then proceed with these steps:

1. In the *Team* tab, click the **Invite Users** button.
2. Enter the email address of a *Brand Admin* account in your brand.
3. Choose the *Admin* role.
4. Click the **Send Email Invite** button.
5. Have the *Brand Admin* follow the email invitation link and log in. This will accept the collaboration invitation. You can proceed with the remaining steps using either account.
6. In the *Share* tab, click the **Share Extension** button.
7. Select *Always share the latest submitted version automatically*.
8. Under the *Organization ID* dropdown, select your brand/organization ID.

    <!-- theme: info -->
    > **Brand ID Not Showing Up?**
    >
    > Make sure that a Brand Admin within your organization has accepted an invitation to be on your Extension’s team (see steps 1 - 5 above).

9. Check the box next to *If you share this extension, you're giving this organization the right to use it however they see fit*.
10. Click the **Share** button.

<!-- theme: info -->
> **Error Sharing Extension?**
>
> This may be due to the XM Extension is still being propagated throughout the Qualtrics, which can take up to 20 minutes.
>
> After waiting 5 minutes, try refreshing the page, selecting your Extension, and retrying the steps above.

![Survey status.](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/dev_portal_share.png)

The Extension is now shared with that brand, but shown as Not Installed. Continue to the installation procedure below to remedy that!



#### Install Extension

In order to experience your Extension, you first need to install it in the brand you shared it with by following these steps:

1. Log in to the brand with a Brand Admin user (you are a Brand Admin in your Developer Brand)
2. Follow [these instructions](https://www.qualtrics.com/support/survey-platform/sp-administration/app-integrations/#ManagingApps) to navigate to the Extensions Admin page
3. Find and install your Extension



### Step 3: Develop Your Extension

To develop your XM Extension, including the *Survey Question* Plugin you just created:

**3.1:** Execute this command in the *hello_world* directory if it isn't already running:

```sh
xmt develop extension
```

This command syncs your XM Extension and Plugin with Qualtrics. You should see this output in your command line:

```sh
Starting development session: {develop session id}
Watching for changes...
```

**3.2:** In a separate terminal process, navigate to the *Plugin* folder:

```sh
cd plugins/my_survey_question_plugin
```

**3.3:** Build your Plugin’s source files to the *public* folder by running `npm install` followed by `npm start`.

At this point, two processes are running locally:

Process 1: **XMT Develop Session**. The process initiated by `xmt develop extension` inside the *hello_world* directory, which does the work of syncing the Extension and the Plugin files up to the Qualtrics product

Process 2: **Plugin builder**. The process initiated by `npm start` inside the *plugins/my_survey_question_plugin* directory, which continuously builds your Plugin frontend app in response to file changes in your Plugin's *src* folder

You have now set up and built your Extension!

Time to view it in action.

### Step 4: Experience Your Extension

Follow these steps to see what your new Plugin looks like:

**4.1:** Invoke the `xmt develop extension` command to continuously submit your Extension.

**4.2:** Navigate to Qualtrics in your web browser and log in to your Qualtrics account.

**4.3:** Select the Survey you set up in the Prerequisites section.

**4.4:** Click the **+ Add new question** button or the Question type switcher.

![QTP Add new question](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_addnew_btn.png)

![QTP Multiple Options](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_multi_type_ui.png)

**4.5:** Find and select your custom question in the list of available question types.

![QTP Select custom question](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_icon_pick_ui.png)

**4.6:** Check out your question in the Survey Builder UI &mdash; notice that the config panel sidebar can customize the behavior. Try playing around with the configuration! Notice how you can configure the question in this view, but you cannot interact with it until Survey-Taking time.

![QTP Setup Survey](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_setup_ui.png)

**4.7:** Check out your question in the Survey-Taking UI by pressing the “Preview” button in the top right corner. This will open a new window showing you what the question will look like to survey takers.

![Mobile UI.](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_mobile_ui.png)

Notice that in this view you can interact directly with the question.

The general rule is that your question should be configurable in the Survey Builder UI, and interactive in the Survey-Taking UI.

#### Troubleshooting

If you get an error, or things didn't work as expected when you tried your Extension, there are some common issues to look at first.

**Question Type Is Grayed Out?**
If the Survey Builder won’t let you select the question type, you can resolve that by configuring your survey to use the new Simple layout as described in the Prerequisites section.

You may also run into issues when trying to implement question types that aren't enabled.

**Invalid question type plugin id**
This message indicates Qualtrics couldn’t find the Question Type Plugin ID in your user’s list of enabled question types. See Step 2: Submit Your Extension.

**Insecure Content Blocked | Enable Mixed Content**
If your Plugin doesn’t render any content on the webpage, you may need to enable mixed content in your browser.

This occurs because the local server started by the XMT CLI is communicating via HTTP and the browser is expecting HTTPS. This is not a security hazard because the script  being loaded comes directly from a static Qualtrics Extension template, which means that you’re not interacting with any external actors.

**Enable Mixed Content in Chrome**
To enable mixed content in Chrome:

1. Open a new tab and navigate to `chrome://settings/content/insecureContent`.
2. Add your full Qualtrics account domain followed by `:443`.

See the screenshot below for an example:

![Chrome - Enable Mixed Content](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/f01f707-Chrome_-_Enable_Mixed_Content.png)

### Step 5: Modify Your Plugin

Follow these steps to make some quick modifications to your new Plugin:

**5.1:** Open the existing *index.html* file and add a header inside the body element:

```html
<h1>
My Survey Question Plugin
</h1>
```

**5.2:** Save the file.

**5.3:** Rebuild your changes to the *public* folder using the `npm start` command (This process may still be running from a previous step, so  then wait until it is done before completing this step.)

**5.4:** In your browser, refresh each UI to see the HTML snippet we just added:

![Randomize icon.](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/surv_random_icon_ui.png)

Left, Survey Builder UI. Right, Survey-Taking UI

<!-- theme: info -->
> **Curious for more?!**
> The instructions above let you get your hands on the code quickly, but they don't give you the whole story. Check out the [Deep Dive](./fou-survey-question.md) for details on what comes with your *Survey Question* Plugin out of the box and how you can use it.

## What's Next?

Congratulations on creating, running, and experiencing your XM Extension and *Survey Question* Plugin!

Continue building out your plugin by following the [Survey Question Deep Dive](./fou-survey-question.md).



<!-- markdownlint-enable MD003 -->
