**Meta Cloud Explorer (MCE)** can connect to your Azure Infrastructure and render details about your cloud infrastructure in the Omniverse.
(currently working only in MCE 2022.1.1)

The first step to making this happen is to create an Azure AD application that MCE can use to connect to Azure.

## Create an Azure AD Application

*You must have the Application Administrator Role to create an Azure AD application
1. Login to the Azure Portal at https://portal.azure.com
2. Navigate to Azure Active Directory, App registrations.
3. Create a new App Registration, call it whatever you want.
4. Create a Client Secret, this is the password for your application.
5. Navigate to the "Subscriptions" Resources.
6. Open a subscription you want to view in MCE, Add an IAM role "Reader" for your new application.
7. Enter the the values for TenantId, ClientId, SubscriptionId and Client Secret into the MCE Explorer UI.
8. Click Connect, wait for your groups and resources to load, then choose a view!
- Happy Meta Cloud Exploring!

