The MCE UI provides several options to help visualize your cloud infrastructure.  
One of the key features of MCE is enabling you to view your cloud resources in a new way.  
MCE was designed to provide "real insight", we aren't just rendering pretty shapes. 

To provide insightful information, your cloud resources and groups are aggregated, counted, and summed in 4 different ways:

### VIEWS
* BY GROUP
* BY TYPE
* BY LOCATION
* BY SUBSCRIPTION

Resources counts, costs, types, locations are counted and summed by each of these metrics.  

By easily being able to explore your resources, you gain insights to drive better infrastructure, optimized resources, reduced costs, and breakthrough customer experiences!  

Within the context of these 4 Views, you can arrange these groups in a variety of ways, depending on what makes most sense to you.  Insight is gained by seeing your data in various contexts.  Being able to easily switch contexts helps further those insights into your infrastructure.

![](https://github.com/USDSync/MetaCloudExplorer/blob/dd78a3ef57cd43944346fa6dc45705ee0e4d98c7/exts/meta.cloud.explorer.azure/data/resources/mce_ui_views_scenes.png)

**"Clear Stage"** does just that, clearing everything on the stage.
**"Show Hide/Costs"** Flips a switch to show costs everywhere, or hide them.
**"Select all Groups"** makes it easier to select the group prims to make bulk changes.

With Costs enabled, each group's plane image is updated to reflect the monthly cost of the resources in each aggregated grouping.
You can visually see which groups cost more just looking at the stage.  

Check out this sample render, Costs are easy to see, Red are most expensive, purplish are mid-cost and green are low cost.

![Group Cost background colors](https://github.com/USDSync/MetaCloudExplorer/blob/bb6bf1a7784b3d9ff1d1ce4f051c79b60a5ae376/exts/meta.cloud.explorer.azure/data/resources/mce_ui_planes_cost.png)

The MCE Scene Composition options let you customize the generation of your scene.  Complex design scenarios can be driven by the simple inputs provided.  

Several Quickstarts have been provided to make scene composition easier.

### Quickstarts - Starter Scenes

* TOWER - Builds a Tower X Groups x Y Groups x Z Groups (Default x4-y4-z40)
* ISLANDS - Builds Groups in Islands X Groups x Y Groups x Z Groups (Default x20-y4-z4)
* SYMMETRIC - Builds a Tower X Groups x Y Groups x Z Groups (Default x4-y4-z40)
* BIN PACKER - No longer uses the Group X, Y, Z settings, instead uses a "bin packing algorithm" to pack non-symmetric the groups together

### Group Overlap
** Depending on your data, the quickstarts might not suffice.  Larger infrastructure groupings might require manual design options.
We run a sanity check prior to rendering to help you cancel a scene render if we detect you might get overlapping planes.
This normally only happens when using Symmetric planes without enough distance on each axis in the settings.

![Group Overlap warning](https://github.com/USDSync/MetaCloudExplorer/blob/3e919b9548dd0443d06ccdb5480f3595347ef2b7/exts/meta.cloud.explorer.azure/data/resources/MCE-Overlap-warning.png)

In this case, we've detected that your groups will overlap, but you can fix them after rendering if you want.  We give you the option to cancel or proceed.  This way, you can cancel the rendering before it starts creating a mess.  Or let it do it!  It's up to you!

![Group Overlap](https://github.com/USDSync/MetaCloudExplorer/blob/3e919b9548dd0443d06ccdb5480f3595347ef2b7/exts/meta.cloud.explorer.azure/data/resources/overlap.png)
* A sample image showing the result of overlapping groups.

### Scene Composition Options
* Object Scale - A multiplication factor used to increase the size of the groups and the resources created.
* Use Symmetric groups? 
  * Yes, Set all the groups to the same size as the largest group.
  * No, Let the groups be sized based on the number of resources in it.
* Use Bin Packing?
  * Yes, Pack the groups into as tight a space as possible by expanding down, then right, down, then right, infinitely..
  * No, Use the Groups on X, Y, Z Axis settings instead

### Group Images

MCE provides a way to use custom background images for your scene and to use different backgrounds based on a cost threshold.  By default green represents low cost, blue mid-cost and red-high cost.  This helps you visually see the costs of each grouping without much effort..

The image defaults:
![](https://github.com/USDSync/MetaCloudExplorer/blob/dd78a3ef57cd43944346fa6dc45705ee0e4d98c7/exts/meta.cloud.explorer.azure/data/resources/mce_ui_grid_defaults.png)

You can update these images by choosing your own, Select 3 different background images to use for the groups:
![](https://github.com/USDSync/MetaCloudExplorer/blob/1701522712d043c97980cb013f5fd46fa031da33/exts/meta.cloud.explorer.azure/data/resources/mce_ui_choose_bg_images.png)

### Cost Thresholds

Low, Medium and High costs are set in code to <$500 Low, < $1500 Mid and > $1500 High - in a future version this will become configurable.  

You can also change the cost thresholds used in the code:
See code, data_manager.py line 245-249 

![](https://github.com/USDSync/MetaCloudExplorer/blob/c7f0c593801f3d284fc8665c81768dd8a90ef87a/exts/meta.cloud.explorer.azure/data/resources/datamanger_code_cost.png)

### Background Image Generation
Background images for each grouped combination from your dataset are pre-generated to save time when changing views in the UI.  It takes a bit of time to copy the base to a new image, and draw group and cost text on the image with python.

![](https://github.com/USDSync/MetaCloudExplorer/blob/1701522712d043c97980cb013f5fd46fa031da33/exts/meta.cloud.explorer.azure/data/resources/mce_ui_temp_images.png)

Images are stored on the local filesystem in the extension folder under the \temp directory.  You can delete these images at anytime, the extension will automatically regenerate them according to the selected background base images and the costs thresholds.   Images are automatically refreshed after 30 days.  If you want to delete them, pull the repo again to save time re-generating 600 sample images!

### Groups on Axis

The Groups on Axis settings lets you specify how many groups to create on the X Axis, the Y axis and the Z axis.  You can also specify how far apart you want those groups to be on the X, Y, Z axis as well.   Each group of settings also lets you add a randomness multiplier to add a bit of randomness to the created scene if desired.

* Groups on X Axis
  * Group Count - The number of groups to create on the X Axis
  * Distance - The distance between the groups on the X Axis*
  * Randomness - A random multiplier to add some noise
* Groups on Y Axis
  * Group Count - The number of groups to create on the Y Axis
  * Distance - The distance between the groups on the Y Axis*
  * Randomness - A random multiplier to add some noise
* Groups on Z Axis
  * Group Count - The number of groups to create on the Z Axis
  * Distance - The distance between the groups on the Z Axis*
  * Randomness - A random multiplier to add some noise

** On the X and Y Axis, Distance means the distance between the "Center points" of each group, NOT the padding between them.  Using Symmetric or variable sized planes makes entering a fixed distance challenging.  The Bin-Packer algorithm was added to help work around these challenges and build the scene in a different way.

### Cloud API Connection
[Connecting Live to Azure](https://github.com/USDSync/MetaCloudExplorer/wiki/Connecting-Live-to-Azure)

### Import Offline Files
Import Exported Azure data files or load sample company and resources data
[Import Data](https://github.com/USDSync/MetaCloudExplorer/wiki/Import-Data-from-Exported-files)

### About
Info and links for MCE Docs, Code and Help


