### Required Files

Download the PowerShell Script `function-app.ps1` file from the latest [release](https://github.com/spsprinkles/site-admin/releases).

### 1. Configure Profile

Select `App files` under the `Functions` menu. Click on the selected file to change it to the `profile.ps1` script.

![Configure Profile](./images/configure-profile.png)

### 2. Update Profile

Comment out the highlighted section, and save the file.

![Update Profile](./images/update-profile.png)

### 3. Update Requirements

Add `'PnP.PowerShell' = '2.12'` as the required library for the script, and save the file.

![Update Requirements](./images/update-requirements.png)

_Note - v2.12 was the latest version at the time of creation of this page._

### 4. Create Function

From the `Overview` menu, click on `Create function` under the `Functions` tab.

![Create Function](./images/create-function.png)

### 5. Select Template

Select the `HTTP trigger` template, and click on `Next`.

![Select Template](./images/select-template.png)

### 6. Create Template

Set the name and click on `Create`.

![Create Template](./images/create-template.png)

### 7. Paste Script

Copy the contents of the script from the releases page. Review the connection to ensure it is configured for your environment. The `azureEnv` variable has an associated connection that is commented out. If you need to set the environment, make sure to update both lines of code.

> [!IMPORTANT]
> You must comment out the appropriate `Connect-PnP` lines of code. The lines of code to reference are 134, 163, & 416 to update.

![Paste Script](./images/paste-script.png)

### 8. Get Function API

Click on the `Get function URL` menu item and note the api url.

![Get Function API](./images/get-function-api.png)

### 9. Upload Certificate

Click on `Certificates` from the `Settings` menu. Select the `Bring your own certificates (.pfx)` tab. Click on `+ Add certificate` to upload the certificate used with the app registration. Upload the .pfx file and validate it to save it. Note the certificate thumbprint value, as it will be used in the next step.

![Upload Certificate](./images/upload-cert-fa.png)

### 10. Create Environment Variables

Click on `Environment variables` from the `Settings` menu. Click on `Add` to create the required environment variables for the script:

1. CLIENT_ID - The application (client) id we created earlier.
2. TENANT_ID - The tenant id.
3. WEBSITE_LOAD_CERTIFICATES - The certificate thumbprint.

Once the variables are created, click on `Apply` and confirm the changes.

![Create Environment Variables](./images/create-env-vars.png)

### 11. Enable CORS

Select `CORS` under the `API` menu. Select the checkbox and enter your tenant url (Ex: `https://tenant.sharepoint.com`). Click on `Save` to apply the changes.

![Enable CORS](./images/enable-cors.png)

### 12. Add Inbound Network Rule

1. Select `Networking` from the left navigation
2. Click on the `Enabled with no access restrictions` link

![Networking](./images/networking.png)

3. Select the option to `Enabled from select virtual networks and IP addresses`
4. Click on `+Add` to add a new inbound rule
5. Set the following properties:

| Name | Value |
| --- | --- |
| Name | Allow Inbound from Azure Only |
| Priority | 100 |
| Type | Service Tag |
| Service Tag | LogicApps |

6. Click on `Add rule` to save the rule
7. Click on `Save` and then confirm it by checking the box and clicking on `Confirm` to apply them

![Inbound Rule](./images/networking-inbound-rule.png)