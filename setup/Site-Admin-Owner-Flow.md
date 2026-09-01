### Required Files

Download the appropriate Power Automate Flow `GetAdminsOwners.zip` file from the latest [release](https://github.com/spsprinkles/site-admin/releases). The environment will be appended to the file, for example DoD will be appended for the package targeting that environment's endpoints.

### Create Power Automate Flow

This power automate flow will utilize the `HTTP Execute` premium connector. The accounts used to setup this flow will require the appropriate `Premium` license. Download the power automate flow package from the [releases](https://github.com/spsprinkles/site-admin/releases).

### 1. Import Flow

Access Power Automate, and select `My Flows` from the menu. Click on the `Import` menu and select `Import Package (Legacy)` to import the package file.

![Import Flow](./images/import-flow.png)

### 2. Import Package

After selecting the file, you will need to select the accounts to use for this flow. You may need to create a connection if one doesn't already exist. You will need to have a connection for the following:

* SharePoint
* Office 365 Outlook

Once the connections are set, click on `Import` to add the flow to your environment.

![Import Package](./images/import-package.png)

### 3. Save Flow

The flow will fail to import, but that's ok. Just click on `Save as a new flow` to complete this.

![Save Flow](./images/save-flow.png)

> [!IMPORTANT]
> If the link is not present, retry the import but append ?v3=false to the url.

### 4. Update Site Admin Tool

Access the SharePoint page containing the Site Admin Tool webpart. Edit the page and reference the flow uri we noted earlier, and set the `Get Site Admin/Owners Flow` value to the flow uri.

![Update Function App API](./images/update-webpart-function-api.png.png)