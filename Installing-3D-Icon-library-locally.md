The Meta Cloud Explorer extension is easy to install in Omniverse code, through the build in Extension system.  

### Azure 3D Icon Library
MCE utilizes a set of Azure 3D icons. The icon set is too large to store here in Github. 
You will need to download the icon library, extract it locally, and upload the files to your local omniverse server.

Azure 3D Objects
The Azure 3D Icon set is a derivative work, created by several artists to help bring the needed visual context into the Meta Cloud Explorer. The application code includes an Object Resource Map that maps Azure Objects to their corresponding 3D object assets. By default these can use Cubes or other primitive shapes. see: exts/meta.cloud.explorer.azure/meta/cloud/explorer/azure/azure_resource_map.py

The icon set is available here, it is pending copyright permission from Microsoft. https://drive.google.com/file/d/1TJ18KfnTkINCoJIxvYTeRZAzLUL9vUm5/view?usp=sharing

Create a local folder "MCE" in your local Omniverse instance.
![](https://github.com/USDSync/MetaCloudExplorer/blob/release/2022.1.3/exts/meta.cloud.explorer.azure/data/resources/upload1.png)

Extract and upload the contents of the archive to your local omniverse://localhost/MCE/

![](https://github.com/USDSync/MetaCloudExplorer/blob/release/2022.1.3/exts/meta.cloud.explorer.azure/data/resources/upload2.png)

Select the 3 folders from the archive

![](https://github.com/USDSync/MetaCloudExplorer/blob/release/2022.1.3/exts/meta.cloud.explorer.azure/data/resources/upload3.png)

Wait for upload to complete

![](https://github.com/USDSync/MetaCloudExplorer/blob/release/2022.1.3/exts/meta.cloud.explorer.azure/data/resources/upload4.png)

End result should look like this.

![](https://github.com/USDSync/MetaCloudExplorer/blob/release/2022.1.3/exts/meta.cloud.explorer.azure/data/resources/upload5.png)

MCE contains a resource map, that maps azure resources to shapes in omniverse://localhost/MCE/3dIcons, omniverse://localhost/MCE/images, omniverse://localhost/MCE/NeonSigns

You are now ready to download the extension!
[Installing the Extension](https://github.com/USDSync/MetaCloudExplorer/wiki/Installing-the-Extension)