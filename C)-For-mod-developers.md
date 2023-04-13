If you want to package your BepInEx mod for YUMI, simply follow these steps:
<br><br>

1) Create a folder for your mod _(the name of the folder should be the name of your mod, but it is not mandatory, it can be anything)_.
<br>

2) Create 3 folders in your mod folder: "config", "patchers" and "plugins". These folders will contain your mod files.

![Folder preview](http://osubmarin.fr/yumi/imgs/MyMod_preview.png)

_Note: If your mod does not have config files you don't need to create a "config" folder. Same for "patchers" (if your mod does not have patcher DLLs you don't need to create the "patchers" folder), and same for "plugins"._
<br><br>

3) Optional: You can add a file called "mod_info.txt" and add the exact name of the game folder inside that file. This allows YUMI to automatically install the mod for that game instead of asking for which game it is made. _(For example if you are modding Sons of the Forest you add "Sons Of The Forest" without quotes inside "mod_info.txt")_
<br><br>

4) Optional: You can add a file called "ModName_version.txt" next to your mod's DLL to specify the mod version. For example if your main DLL is called "AwesomeMenuMod.dll" and you want YUMI to display version 1.7, then you need to write "1.7" without quotes inside a file called "AwesomeMenuMod_version.txt". The DLL and the version text file must be in the same folder.
<br>

5) Create a .zip archive of your mod folder _(with the example above the .zip archive would be called "MyMod.zip")_.
<br>

Done! Your mod package is now ready for publication :)