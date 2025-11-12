---
stoplight-id: hz7ujrcniyj6a
---

# QDP Changelog

## 2024-07-25

### Developer Portal - Monitor Customer Usage with Extension Metrics [New Feature]

See how many customers are using your Extensions!

#### Details

* This feature adds a new tab titled "Metrics" in the Developer Portal for each of your Extensions. This tab contains charts that display how many customers installed and uninstalled your Extension for a specific period of time.

### Plugin Client [1.9.9]

#### Removed

* Removed broken typeguard on qualtricsApiFetch2

## 2024-5-20

### XMT [1.53.0]

#### Added

* Support LDAP logins with `xmt init --ldap`

## 2024-3-14

### XMT [1.52.0]

#### Fixed

* Fix issue where logging out logs users out of the browser.

## 2024-1-25

### XMT [1.51.7]

#### Added

* Prompt developer to provide a translation key for the connection description when running `xmt create connection`
* Support for plugin type translations when running extensions locally (`xmt run`). [Learn more](../extensions/features/fou-translations.md#XM-Plugin-Type-Translations)
* oauth2ClientJWT connection GA

#### Removed

* Remove upgrade policy from shares
