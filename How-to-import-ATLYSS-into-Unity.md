# Table of Contents
- [**Unity**](../wiki/How-to-import-ATLYSS-into-Unity#unity)
- [**ThunderKit**](../wiki/How-to-import-ATLYSS-into-Unity#thunderkit)
- [**AssetRipper**](../wiki/How-to-import-ATLYSS-into-Unity#assetripper)
- [**Importing assets into Unity**](../wiki/How-to-import-ATLYSS-into-Unity#importing-assets-into-unity)
  - [Testing if scripts work](../wiki/How-to-import-ATLYSS-into-Unity#testing-if-scripts-work)
- [**Asset Bundle Browser**](../wiki/How-to-import-ATLYSS-into-Unity#asset-bundle-browser)
# Unity
Before we start you need to acquire **Unity Hub** and **Unity Game Engine**, preferably Unity [**2022.3.62f2**](https://unity.com/releases/editor/whats-new/2022.3.62f2) as of ATLYSS **12026.a3**.

While inside Unity Hub click on "New Project" and ensure the version is `2022.3.62f2` and the core is `3D (Built-In Render Pipeline)`. Change the project from cloud to local by clicking on the Cloud icon and make sure to set the location of the Unity Project. (Advised to put it in a drive with sufficient storage.)\
![New Project](../raw/main/Wiki%20Dump/Importing/01.png)\
Once installed and created, open Unity.
#
# ThunderKit
[**ThunderKit**](https://github.com/PassivePicasso/ThunderKit) is going to be important for grabbing the ATLYSS scripts to create maps, without it we're unable to make custom maps. There's two methods for getting ThunderKit but start by installing [**Git**](https://git-scm.com/install/) then inside Unity Editor navigate to `Window -> Package Manager`. Left of where it says `Packages: In Project`, press the add icon and `Add package from git URL...`, then copy & paste this URL and click Add: https://github.com/PassivePicasso/ThunderKit.git \
![Package Manager](../raw/main/Wiki%20Dump/Importing/02.png)

If that doesn't work after a few attempts you could try the alternate method. Navigate to `\ExportedProject\Packages\manifest.json` and directly add the Thunderkit URL as a dependency: `"com.passivepicasso.thunderkit": "https://github.com/PassivePicasso/ThunderKit.git",`. After saving, refocus the Unity tab and it should automatically install.\
![manifest.json](../raw/main/Wiki%20Dump/Importing/03.png)

Once ThunderKit is installed it'll open up the settings window. From there navigate to `Import Configurations` then turn off `Import Addressable Catalog`, and change `Import Project Settings -> Everything.`\
![Import Configurations](../raw/main/Wiki%20Dump/Importing/04.png)

Go to `ThunderKit Settings` and enter the ATLYSS game path and executable (`ATLYSS.exe`) by using the "Browse" button, using Steam you can get here through right-clicking ATLYSS and using `Manage > Browse Local Files`. While here check both `Generate ThunderKit Assets Project` and `Fix Local Disk Packages`.

Afterwards press "Import", ThunderKit will attempt to find and reference the ATLYSS scripts. Restart the project whenever it tells you to, once you're done with that you can check to see if the scripts have been installed by going into the `Packakge Manage` and seeing `ATLYSS 0.0.1 Custom`.
#
# AssetRipper
We're going to need the assets from ATLYSS to put into our Unity Project, we'll be using [**AssetRipper**](https://github.com/AssetRipper/AssetRipper/releases/latest) to obtain them. Refer to the [**how to preview & export game assets**](https://github.com/AtlyssModding/ATLYSS-Modding-Resources/wiki/How-to-preview-&-export-game-assets#assetripper) guide on how to use the program, and once you get it running go into `File -> Settings` and change "Script Export Format" from `Hybrid -> Dll Export Without Renaming`, then check "Save Settings to Disk" and save.\
![Script Export Format](../raw/main/Wiki%20Dump/Importing/05.png)

During the export you'll want to use `Export Unity Project` instead of `Export Primary Content`. Afterwards go to the folder and inside "ExportedProject" rename `Assets -> ATLYSS` and delete both the `Editor` and `Plugins` folders inside, as we can't do much with them.
#
## Importing assets into Unity
This is pretty simple but will take a while. Once you're done with AssetRipper go back to your Unity Project and navigate to Assets in the Project tab. Inside File Explorer where you have the assets, navigate back to ExportedProjects and drag the ATLYSS folder to the Project tab on Unity. (This may take several minutes depending on hardware.)\
![Importing folder](../raw/main/Wiki%20Dump/Importing/06.png)\
![Importing progress](../raw/main/Wiki%20Dump/Importing/07.png)
### Testing if scripts work
Once the ATLYSS folder is inside Unity, navigate to `Scenes` in the `ATLYSS` folder. Go to the `File -> Build Settings` in Unity and drag all of the scenes into `Scenes In Build` then close the window. (Do not "Build" or "Build and Run".)\
![Scenes in Build](../raw/main/Wiki%20Dump/Importing/08.png)\
<sup>(Note: Screenshot is from Unity 6 which has a different layout, They're "Build Profiles" and "Scene List" respectively now.)</sup>

Testing to make sure everything works, double click on `01_rootScene.unity` and press the play icon, if you see the main menu then success! (Ignore the black & blocky fire, that's because of the Shaders that AssetRipper can't decompile, we can fix it another time.)
#
## Asset Bundle Browser
Now that you have ATLYSS on Unity, we'll need to install Asset Bundle Browser (ABB) for MapBundles and Scriptable files. Refer to the [ThunderKit](../wiki/How-to-import-ATLYSS-into-Unity#thunderkit) section how to install it:
- https://github.com/Unity-Technologies/AssetBundles-Browser.git
- `"": "https://github.com/Unity-Technologies/AssetBundles-Browser.git",`

Once installed we want to keep note of two file formats:
- `.mapbundle`: What MapLoader uses to load the map inside ATLYSS.
- `.scriptable`: Unity's `ScriptableObject`s which can be used for creating Items, Skills, Creeps, Quests, etc...

Begin using ABB by pressing on a scene you've created a map for and click on `Inspector` in the right, at the bottom there'll be "Asset Labels". The two boxes are the file name and extension respectively, which should be something like `[MapName].mapbundle` or `[ScriptableName].scriptable` if you're creating those.\
![Asset Labels](../raw/main/Wiki%20Dump/Importing/09.png)\
Note: AssetBundles will produce random files as leftovers (like `.manifest`), ignore these as they're insignificant and only include `[Map].mapbundle` in your Thunderstore packages.