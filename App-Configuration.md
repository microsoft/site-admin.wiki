![Site Tabs](./images/site-tabs.png)

### Information

This tab will hold read-only information of the site.

### Search Property (Optional)

The search property tab will allow the user to set a custom property in the root web's property bag. This property can be configured with the search api to organize sites by organization/department. A textbox or dropdown can be used for the user to enter values. It's recommended to configure a dropdown to ensure the correct values are set.

### Management

The management tab will allow you to set the following settings:

* Enable Custom Scripts
* Lock State
* Enable App Catalog
* Increase Storage
* Enable Guest Access
* Default Sensitivity Label

### Features

The features tab will allow you to set the following settings:

* Comments On Site Pages Disabled
* Disable Company Wide Sharing Links
* Show/Hide Content From Search Results
* Social Bar On Site Pages Disabled

### App Permissions

The app permissions will allow you to manage 3rd party application permissions to the site. This will require an application registration for the application with the `Sites.Selected` `Graph API` permission set for it.

### Audit Tools

The audit tool has the following reports:

* Document Retention
* External Shares
* External Users
* Lists/Libraries
* Search Documents
* Search Users
* Unique Permissions

### Top/Sub Site

The top/sub site tab will display the selected web's properties. The `Sub Site Url` dropdown can be used to change the target sub site. The follow web properties can be set:

* Comments On Site Pages Disabled
* Remove Site From Search Results
* Search Scope

### Changes

Any site/web configuration change will be displayed in this tab. The `Status` column will display if it will be completed immediately or within 5 minutes. This will be based on if the change can be completed through the SharePoint REST API or PowerShell. After clicking on `Apply Changes` the `Status` column will be updated with the confirmation of the request(s).