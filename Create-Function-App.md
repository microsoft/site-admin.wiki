This solution will utilize an Azure Function App to run PowerShell for changes to a SharePoint Site.

### Create Application Registration


### Create Azure Function App

#### 1. Create Resource

Access [Microsoft Azure](https://portal.azure.com) and create a resource.

![Create Resource](./images/create-resource.png)

#### 2. Create Function App

Search for `function app`, and select `Function App` after clicking on the `Create` button.

![Create Function App](./images/create-function-app.png)

#### 3. Select Consumption Plan

Select `Consumption` and then `Select`. The default `Flex Consumption` plan will not create the default files we need for this solution.

![Consumption Plan](./images/select-consumption-plan.png)

#### 4. Configure Function App

Fill in the required sections and then click on `Review + Create`.

![Configure Function App](./images/configure-function-app.png)

### Configure Function App
