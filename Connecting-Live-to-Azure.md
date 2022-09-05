**Meta Cloud Explorer (MCE)** can connect to your Azure Infrastructure and get data about your cloud infrastructure to display in the Omniverse.

(currently working only in MCE 2022.1.1)

The first step to connecting is to create an Azure AD application that MCE can use to connect to Azure.

## Create an Azure AD Application

*You must have the Application Administrator Role to create an Azure AD application
* See screenshots of this process below.
1. Login to the Azure Portal at https://portal.azure.com
2. Navigate to Azure Active Directory, App registrations.
3. Create a new App Registration, call it whatever you want.
4. Create a Client Secret, this is the password for your application.
## Assign permissions to the App
5. Navigate to the "Subscriptions" Resources.
6. Open a subscription you want to view in MCE, Add an IAM role "Reader" for your new application.
## Configure the extension
7. Enter the the values for TenantId, ClientId, SubscriptionId and Client Secret into the MCE Explorer UI.
8. Click Connect, wait for your groups and resources to load, then choose a view!

**- Enjoy exploring your Cloud!**

## Detailed screenshots of this process: 
### Create application to act as Service Principal
1. No screenshot
2. No screenshot
3. Create a new App Registration, call it whatever you want.

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register1.png)

4. Create a Client Secret and write it down securely, this is the password for your application.

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register2.png)

Record the secret:

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register3.png)

Record the Application ID (aka Client Id) and the Directory (Tenant Id)

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register4.png)

## Assign permissions to the App

5. Navigate to the "Subscriptions" Resource, Open the subscription you want to view in MCE, click on AccessControl (IAM)

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register5.png)

6.  Click on IAM - Then "Add Role Assignment"

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register6.png)

Choose the "Reader role" - this only allows read access for the extension

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register7.png)

Search by name for the new application you created in step 3:

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register8.png)

Select the matching record:

![](https://github.com/USDSync/MetaCloudExplorer/blob/release/2022.1.3/exts/meta.cloud.explorer.azure/data/resources/register9.png)

Review and Assign Permissions:

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register10.png)

Success!  We now have an application that can read our Azure subscription information!

![](https://github.com/USDSync/MetaCloudExplorer/blob/9a81d9211c7e400ea4fa1c31bd1fddc384338451/exts/meta.cloud.explorer.azure/data/resources/register11.png)


## Configure the extension
7. Enter the the values for TenantId, ClientId, SubscriptionId and Client Secret into the MCE Explorer UI.
8. Click Connect, wait for your groups and resources to load, then choose a view!

* NOTE - Your Client Secret is NOT STORED between Omniverse sessions.  Each time you re-open Omniverse code, you will need to re-enter the Client secret.  Local State is not encrypted in Omniverse Code, so we chose not to save it.  You can optionally create a local environment variable named "MCE_CLIENT_SECRET" - This will be read and automatically used to set your secret.



