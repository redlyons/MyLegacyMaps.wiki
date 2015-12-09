Welcome to the MyLegacyMaps wiki!

**Build Environment**
* **IDE:** Visual Studio Premium 2013 - Version 12.0.311.01.00  Update 4

    **Using Git with Visual Studio 2013 Jump Start**
    [https://mva.microsoft.com/en-us/training-courses/using-git-with-visual-studio-2013-jump-start-8306?l=ZLaRnuYy_7604984382](https://mva.microsoft.com/en-us/training-courses/using-git-with-visual-studio-2013-jump-start-8306?l=ZLaRnuYy_7604984382)

**Build Steps**
* 1.  Download Source code to your local drive (ex C:\WebSites\MyLegacyMaps)
* 2. You need to copy the MLM_AppSettings.config file to one directory above the MyLegacyMaps.sln 
     (ex: C:\WebSites\MLM_AppSettings.config) - this file is not in source control
* 3. Install the Azure Storage Emulator (run MicrosoftAzureStorageTools.msi) and open it from the command line.
     See "_Start and initialize the storage emulator_" section for how to launch emulator after install.
     [ https://azure.microsoft.com/en-us/documentation/articles/storage-use-emulator/]( https://azure.microsoft.com/en-us/documentation/articles/storage-use-emulator/)
* 4. Open the sln file from Visual Studio. (C:\WebSites\MyLegacyMaps\MyLegacyMaps.sln)
* 5. Build the solution.
* 6. If all goes well you should be able to run it from VS and have the site open in a browser.