---
stoplight-id: dp4y9iqyxn3b1
---

# Extension Metrics

This feature enables the visibility of extension metrics to provide insights for data-driven extension improvement and creation.

There is a new tab in the Developer Portal for each Extension titled *"Metrics"*, which currently displays certain event metrics related to your XM Extension.

![Developer portal metrics tab!](https://raw.githubusercontent.com/qualtrics/XMExtensionsDocsImages/master/assets/images/dev-portal-extension-metrics-tab-example.png)

## Event Metrics

Each time your XM Extension is installed in, uninstalled from, shared with a brand, or is loaded by a user an event is generated and logged in our system.

We track these events, aggregate them, and present them in the *Metrics tab*. Currently, metrics related to the following events are displayed:

1. **Installs**: the number of times an extension has been installed
2. **Uninstalls**: the number of times an extension has been uninstalled
3. **Shares**: the number of times an extension has been shared
4. **Active Users**: the number of times users have started an extension, and the extension has loaded (i.e. user lands in an extension)

Metrics for each Extension can be retrieved for the following time frames:

1. *last seven days*, or
2. *last twelve months*

Event metrics are presented with a latency of *24 hours*, meaning events generated on a particular day would become visible in the *Metrics* tab the following day.

<!-- theme: info -->
> **No Data Displayed**
>
> Empty event metrics charts are shown for Extensions that might not have metrics for the time frame selected. Changing the time frame may reveal more information.

## Event Metrics Look-Back Period

For each Extension, event metrics are aggregated and stored in our system for up twelve months on a rolling basis.
