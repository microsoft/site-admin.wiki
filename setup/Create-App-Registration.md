The PowerShell Script will use the SharePoint PnP PowerShell library to make configuration changes to SharePoint sites. We will need to create an application registration in `Microsoft Entra` and create certificate for the `Function App`. This application will need to be able to make changes to all sites in the tenant, which is the `Sites.FullControl.All` graph api permission.

### 1. Create App Registration

Access [Microsoft Entra](https://entra.microsoft.com) and click on `App Registration` from the `Applications` menu navigation. Click on `New registration` to create an application registration.

![Create App Registration](../images/create-app-registration.png)

### 2. Register App

Set the name and click on `Register` to create the app registration.

![Register App](../images/register-app.png)

### 3. Save Information

Note the application (client) id and tenant information from the app registration, and click on `Certificates & secrets` from the sub-menu.

![App Registration](../images/app-registration.png)

### 4. Create Cerificate

_TODO: Need to complete this section._

### 5. Add Certificate

_TODO: Need to complete this section._

### 6. Add API Permission

Select `API permissions` from the sub-menu, and click on `+ Add a permission`.

![Add Permissions](../images/add-permissions.png)

### 7. Add Graph Permission

Click on `Graph API`.

![Add Graph Permission](../images/add-graph-permission.png)

### 8. Select Permission

Search for `Sites` and select the `Sites.FullControl.All` permission.

![Select Permission](../images/select-permission.png)

### 9. Add Permissions

Repeat steps 6-8 and add the following permissions:

* Graph API -> Directory.Read.All
* SharePoint -> Sites.FullControl.All

### 10. Grant Permission

The permission will not be applied, until you grant the permission. Click on `Grant admin consent for Microsoft` and confirm the selection.

![Grant Permission](../images//grant-permission.png)