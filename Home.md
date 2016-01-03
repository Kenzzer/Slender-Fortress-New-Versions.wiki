Welcome to the Slender-Fortress-New-Versions wiki!

Note: this wiki is a copy of the old one, with hyperlink updated.

This tutorial will help guide you through the steps in installing the Slender Fortress gamemode files, including the SourceMod files, required extensions, and extracting the models and materials.

This tutorial will assume that you have already had at least some experience in installing files into servers.

# **Step one: Installing the plugin**
**Extensions**

Before anything, Slender Fortress does require a fairly short number of extensions. Make sure that your server has each of these extensions updated and running, or else Slender Fortress will not run!

* [TF2Items](https://builds.limetech.org/?p=tf2items)
* [SteamTools](https://forums.alliedmods.net/showthread.php?t=170630?t=170630)
* [DHooks](https://forums.alliedmods.net/showthread.php?t=180114)
* [SourcePawn Navmesh](https://github.com/KitRifty/sourcepawn-navmesh)

**Plugin files**

Download the plugin files from the latest release [here](https://github.com/Benoist3012/Slender-Fortress-New-Versions/releases), then extract all the files into your gameserver folder. If you don't know where to extract it, it is the folder where the file "gameinfo.txt" is located. If asked to replace, then select Yes.

## **Step two: Custom content**

**Models, materials, and sounds**

Download the models, materials, and the sounds [here](https://bitbucket.org/KitRifty/slender-fortress/downloads/SF2%20Custom%20Content.zip?pk=544398). Then when it is finished downloading, open up the "gameserver" folder and extract/upload all the contents directly into your game server.

By now it should look something similar to this:
![](https://camo.githubusercontent.com/775583878e1880e800f43b729748b1f207432c84/687474703a2f2f692e696d6775722e636f6d2f53327262556f312e706e67)

If asked to replace, select Yes.

If you have a fast download server, go back into the .zip file and this time, open up the "fastdl" folder. Then, upload the files onto your fast download server. The directory names inside the "fastdl" folder should already tell you where they need to go.

**Maps**

After the models, materials, and the sounds, the maps come next. Because of the large size of the majority of the maps, the "gameserver" and the "fastdl" folders of the maps have been separated into two different .zip files.

Extract the maps from here onto your game server, and extract the maps from [here](http://www.mediafire.com/download/btcqep5759h8vys/sf2_maps.zip) onto your fast download server. Download the ones that you need and extract them to their correct directories.

**NOTE: IN ORDER FOR SF2 TO PROPERLY RUN YOUR MAP MUST HAVE A .NAV FILE!**

When all of that is done, it's time to move on to the final step: preparing the server files themselves.