---
stoplight-id: 9po21se4etp9g
---

# XM Extension SDK Deep Dive

## Summary

This guide explains in more detail what the XM Extension SDK is and how it works.

## Prerequisites

We recommend that you first review the [XM Extension SDK overview](./ove-extension-sdk.md) before continuing with this guide.

## Limitations

The XM Extension SDK supports development on modern browsers and on these operating systems:

* Linux
* Mac
* Windows

You must be a registered Qualtrics XM Developer in order to create with the XM Extension SDK.

## Fundamentals

### What it is

The XM Extension SDK is a suite of software development tools, libraries, and documentation that combine to enable developers to build native integrations and customizations on Qualtrics.

This list comprises many of the integral tools and resources in the XM Extension SDK:

* Developer portal
* Command-line interface (CLI)
* Extension template
* Plugin template
* Plugin libraries
* Design system components
* Extension and Plugin documentation
* Extension and Plugin runtime
* Extension and Plugin functionality

### Why it exists

The purpose of the Extension SDK it to enable you to create integrations with and customizations to Qualtrics that can be listed on the Qualtrics marketplace and can be discovered, configured, and maintained by customers within the Qualtrics product.

<!--
### How it works
TODO: Diagram
-->

## Tips and Tricks

### Best Practices

Here are some proven practices to help you develop with the XM Extension SDK:

* Register on the Qualtrics Developer Platform with an SSO, Free Trial, or Participant account.
* Login to the Developer Platform when viewing documentation
* Be familiar with front-end development, especially React
* When in doubt, ask for help in the [Developer Corner XM Community](https://community.qualtrics.com/developer-corner-9)

### Common Pitfalls

If you are experiencing issues in your XM Extension SDK journey, then the solution to your problem may be in this list:

* [ISSUE: Access Denied or 404 on xmt Login](#issue-access-denied-or-404-on-xmt-login)
* [ISSUE: Insufficient User Privileges](#issue-unable-to-run-system-commands)
* [ISSUE: Unable to Install xmt](#issue-unable-to-install-xmt-with-npm)
* [ISSUE: Error Running xmt](#issue-error-running-xmt)
* [ISSUE: XMT Fails to Open my Browser](#issue-xmt-fails-to-open-my-browser)

### ISSUE: Access Denied or 404 on xmt Login

You get a 404 or access denied after logging into the developer portal and accepting the terms and conditions.

#### Solution: Rerun xmt init

1. Go back to the terminal and run `xmt init`.
1. or press Y if the prompt is still there.
1. When you get back to the page, it should show success.

![Dev Portal Success Page](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/dev-portal-success.jpeg)

### ISSUE: Unable to Run System Commands

If your have trouble running `mkdir` or similar OS commands, your computer may not have sufficient privileges.

#### Solution: Run with Elevated Privileges

If your computer user does not have sufficient privileges to successfully
execute these commands, then try to run them with elevated privileges (sudo for
Mac/Linux - shown above, or Run as Administrator for Windows) or from a
different user account.

Verify installation was successful by running `xmt` to print this screen:

![QS - XMT CLI](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/17184d1-QS_-_XMT_CLI.png)

### ISSUE: Unable to Install xmt with npm

You may experience trouble installing `xmt` via npm.

#### Solution: Install via Direct Download

If you were unable to install xmt using npm, you can download platform specific binaries here:

[XMT for MacOS](https://pdx1.qualtrics.com/extension-registry/v1/downloads/xmt/darwin) |  [XMT for Windows](https://pdx1.qualtrics.com/extension-registry/v1/downloads/xmt/windows) | [XMT for Linux](https://pdx1.qualtrics.com/extension-registry/v1/downloads/xmt/linux)

Now that you have the CLI binary downloaded, make it executable and add it to your path. Open your command-line terminal and execute the following commands based on your operating system:

<!--
title: shell MacOS
lineNumbers: true
-->

```shell
sudo chmod a+x ~/Downloads/xmt
# next command necessary if folder doesn't exist
sudo mkdir /usr/local/bin
# move xmt into user supplied binary folder
sudo mv ~/Downloads/xmt /usr/local/bin
```

<!--
title: shell Windows
lineNumbers: true
-->

```shell
## run terminal as administrator
move \Users\%username%\Downloads\xmt.exe \Windows\System32\xmt.exe
```

<!--
title: shell Linux
lineNumbers: true
-->

```shell
sudo chmod a+x ~/Downloads/xmt
sudo mv ~/Downloads/xmt /usr/local/bin
```

### ISSUE: Error Running xmt

If you get a prompt like "Mac OS Cannot Verify the Developer" when trying to run **xmt** on Mac, unblock xmt specifically in the *Security & Privacy* menu:

#### Solution: Adjust System Preferences

1. Go to the *System Preferences* >> *Security & Privacy* menu.
2. Confirm that the xmt executable will be listed as blocked.
3. Click *Allow anyway*.
4. Try to execute the command again.
5. When the security prompt appears, click the *Open* button.

![QS - Allow xmt installation on Mac](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/2ff0978-QS_-_Allow_xmt_installation_on_Mac.png)

### ISSUE: XMT Fails to Open my Browser

When you run `xmt init` it should automatically open your default browser, but it fails.

#### Solution: Explicitly Paste URL into Browser

Use the following command to output the authentication URL in your command line and allow you to copy and paste it into a browser of your choice:

```shell
xmt init --console-only
```

## Recommended Content
