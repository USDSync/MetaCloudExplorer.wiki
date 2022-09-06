If you want to run the MCE without connecting to your Cloud Infrastructure directly, you will need to export data from Azure into CSV files that the explorer can use to model your infrastructure.  Only 2 files are needed currently.

### All Resources File
We need a file with all of the Azure resources you want to model.  
You can export a file from your Azure account:
1. Navigate to the All Resources blade in the Azure Portal.
2. Make sure the following fields are present in your export: **NAME,TYPE,RESOURCE GROUP,LOCATION,SUBSCRIPTION**
3. Click Export and export the data to CSV.

*COST DATA - Cost data is appended to the All resources file in a new column called "LMCOST"
sample data snippet:

**NAME,TYPE,RESOURCE GROUP,LOCATION,SUBSCRIPTION,LMCOST**

webapp,App Service,webapp,West US 2,Subscription 1,49.47

webapp-api,App Service,webapp,West US 2,Subscription 1,49.47

### Resource Groups File
1. Navigate to the Resource Groups blade in the Azure Portal.
2. Make sure the following fields are present in your view: **NAME,SUBSCRIPTION,LOCATION**
3. Click Export and export the data to CSV.

These 2 files are used to import data into the MCE and model your Cloud Infrastructure.

[Sample Resource Groups File](https://github.com/USDSync/MetaCloudExplorer/blob/33144f948edbd9ca977fea94496f5cef427888de/exts/meta.cloud.explorer.azure/data/import/SampleResources_RG.csv)
[Sample All Resources File](https://github.com/USDSync/MetaCloudExplorer/blob/33144f948edbd9ca977fea94496f5cef427888de/exts/meta.cloud.explorer.azure/data/import/SampleResources_all.csv)

Launch the extension and choose "Import Offline Files" 
Then select the path for your CSV files and Import Data Files.

### *A note about Costs data
Accessing historical costs data in Azure requires additional permissions, and processing cost data exports is not currently supported.

Once you have exported your resources file, you can manually add the LMCOST column and enter the cost for each resource.
"LMCOST" stands for "Last Month's Cost" of this resource.  You will have to determine/enter this data manually for now.

Just entering the Last month cost for each resource is enough for us to aggregate costs across location, group, subscriptions and types!

Look for full, automatic costs integration in a future version of MCE!



