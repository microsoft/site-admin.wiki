![Main App](./images/app.png)

The Site Admin Tool helps site administrators manage their site collections. It provides automation and configuration options that may not exist in the GUI. Changes to the site are completed using the REST API. Some configuration changes can only be done in PowerShell, so an Azure Function App is used to complete those requests.

### Requirements

#### SharePoint

The solution type is a SharePoint Framework (SPFx) application. This does not require any additional licenses for users.

#### Power Automate

This solution will utilize the `Item Created` trigger to run the flow. The `Http Execute` premium connector is used, which will require the user to have a `Premium` license.

#### Azure Function App

This solution utilizes an Azure Function to complete the requests requiring PowerShell.

## Setup/Configuration/User Guide

[Download](https://github.com/spsprinkles/site-admin/releases) the latest files from the releases page.

* Setup
  * SharePoint Framework App
    * [[Create App Catalog]]
    * [[Install SPFx]]
  * Function App
    * [[Create App Registration]]
    * [[Create Function App]]
    * [[Configure Function App]]
  * [[Import Flow]]
* Application
  * [[App Configuration]]
  * [[App Overview]]

## Enhancements/Issues

Submit an [issue](https://github.com/spsprinkles/site-admin/issues) through GitHub for any issues or enhancement requests.