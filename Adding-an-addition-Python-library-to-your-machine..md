Meta Cloud Explorer utilizes the [Azure SDK for Python](https://github.com/Azure/azure-sdk-for-python) to communicate with the Azure API and read your resource groups, locations, resource types and names. 

When running as an extension inside of Omniverse Code, The Azure SDK doesn't load correctly because Omniverse ships with specific libraries.  The Azure Python SDK needs some newer libraries that aren't compatible with the current set of pre-packaged libraries for Omniverse Code, Create, etc..

Python however, is quite flexible and allows you to add libraries from another local python installed instance.  Here we can easily install the libraries we need and include this library in Omniverse Code or Create to make Meta Cloud Explorer work correctly with a live Azure connection via the SDK.

1. Install python 3.7 to a local folder on your computer.  I installed it on my secondary drive under D:\Python37
https://www.python.org/downloads/release/python-370/
![image](https://user-images.githubusercontent.com/110882306/204199644-e82d671c-5f45-472e-89d1-28b2bfb76a9f.png)

2. Add this local folder D:\Python37 (or whatever your location is) to your Path Environment variables.
Instructions on how to do that if you need them: https://www.howtogeek.com/787217/how-to-edit-environment-variables-on-windows-10-or-11/

3. Go to a Command prompt and install the Azure libraries by running these commands:

`d:\python37\python.exe -m pip install typing-extensions`

`d:\python37\python.exe -m pip install azure-identity`

`d:\python37\python.exe -m pip install azure-mgmt-resource`

4. We are done installing the needed libraries, you can verify the install by running `pip list`
![image](https://user-images.githubusercontent.com/110882306/204202594-aae75504-4067-442f-a050-71c0a5dcef90.png)

You will probably have newer azure libraries than the versions listed here, thats OK!

5. If you used a path other than D:\Python37, Edit the Meta Cloud Explorer extension:
Change the path to match your local python instance /lib/site-packages.
![image](https://user-images.githubusercontent.com/110882306/204201903-a6b2bb88-150c-4ef1-ae05-142c18089001.png)

Thats it! Enable the extension in Omniverse, If the Extension Enable button turns green with no errors then MCE is loaded. Go to -> Window -> Meta Cloud Explorer" This will launch the extension UI which you can dock somewhere and start exploring the sample data sets or your own Azure environment! 

![image](https://user-images.githubusercontent.com/110882306/204203158-1fe00172-f630-470e-b934-eae61959d5f9.png)


This issue can be resolved if USDSync develops an Omniverse Kit based application for Meta Cloud Explorer, vs an extension inside Code or Create.
Until we develop a Kit App, you can use the following steps to "work around" the library issues between.


