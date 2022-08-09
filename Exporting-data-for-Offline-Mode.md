If you want to run the MCE without connecting to your Cloud Infrastructure directly, you will need to export data from Azure into CSV files that the explorer can use to model your infrastructure.  Only 2 files are needed currently.

All Resource File
1. Navigate to the All Resources blade in the Azure Portal.
2. Make sure the following fields are present in your view: NAME,TYPE,RESOURCE GROUP,LOCATION,SUBSCRIPTION
3. Click Export and export the data to CSV.

Resource Groups File
1. Navigate to the Resource Groups blade in the Azure Portal.
2. Make sure the following fields are present in your view: NAME,SUBSCRIPTION,LOCATION
3. Click Export and export the data to CSV.

These 2 files are used to import data into the MCE and model your Cloud Infrastructure.

Launch the extension and choose "Offline mode" 
Then select the path for your CSV files and Import.
