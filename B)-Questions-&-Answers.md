# Question & Answers


## Why using YUMI?
* It allows you to mod Unity games very easily.
* It's cross-platform: works on Windows, Proton, Wine and most Unix systems (Linux, macOS, SteamOS...).
* It's lightweight.
* It's fast (written in C and C++).
* It only uses a very tiny amount of RAM and CPU resources.
* It's multilingual (actually supports English, French and Turkish but anyone can add new languages, see "How can I add a new language?" below).
* It's free software.
* It's open source (GPL).
* It's well maintained ([powered by Qt](https://qt.io)).
* It only requires 1 dependency to compile: Qt (no need to learn any other library). Plus BepInEx as soft-dependency (not required to compile).


## Where can I download YUMI?
Here: https://github.com/K07H/YUMI/releases/latest <br>
You can also get it here: https://modapi.survivetheforest.net/sotf/ <br>
<br>

## Where can I download mods compatible with YUMI?
If the mod is made for BepInEx it will be compatible with YUMI (you can check on mods description pages if it mentions BepInEx or not).<br>
You can get such mods from any platform (like NexusMods.com, Thunderstore.io or even Github.com).<br>
_For "Sons Of The Forest" there is a list available here: https://modapi.survivetheforest.net/sotf/_ <br>
_For "Subnautica" and "Below Zero" almost 100% of the mods are made for BepInEx, so they are compatible with YUMI._<br>
_If you find a mod made for BepInEx that is not recognised by YUMI it probably just needs some folder reorganising (join [YUMI's Discord server](https://discord.gg/WDvjt7csWh) and you will get some help to load it with YUMI, or [contact me](mailto:contact@osubmarin.fr))._<br>
<br>

## How to install YUMI?
Just extract the archive.<br>
<br>

## How to update my version of YUMI?
Download the new version and extract it somewhere. Then if you have some files called "YUMI_Config.txt" or "YUMI_Themes.txt" in your old YUMI folder you can move them inside the new YUMI folder (this is optional, it only allows you to keep your configuration and themes). Then delete your old YUMI folder.<br>
<br>

## How to launch YUMI?
Simply launch the executable.<br>
_If you are on Windows or Proton or Wine, the executable is called "**YUMI.exe**"._<br>
_If you are on Linux or MacOS or SteamOS, the executable is called "**YUMI-x86_64.AppImage**"._<br>
<br>

## How do I add mods to my game?
Add the game in YUMI ("YUMI"->"Add a game") if you did not already, then copy the mod archive or folder inside the folder called "mods" (it is inside YUMI's folder). If the mod is supported by YUMI it will automatically show up in YUMI.<br>
<br>

## Is it required to have YUMI running in the background when playing a game?
No. YUMI is only needed when installing new mods or disabling/removing existing mods.<br>
<br>

## Is it required to start YUMI before playing a game?
No. YUMI is only needed when installing new mods or disabling/removing existing mods.<br>
<br>

## How can I add a new language?
1. Download the language file here: https://raw.githubusercontent.com/K07H/YUMI/main/YUMI/YUMI_Lang_fr.ts
2. Download Qt Linguist standalone here: https://github.com/lelegard/qtlinguist-installers/releases/download/v5.12.0/QtLinguist-Standalone-5.12.0.zip
3. Extract Qt Linguist archive, and launch **linguist.exe** (it is in the "bin" folder).
4. In Qt Linguist, click on "File"->"Open" and select the language file.
5. You can now edit language strings and save the language file when translation is complete.
![Translation example](https://osubmarin.fr/yumi/imgs/TranslateYUMI.png)
6. You can send your language file to me and I will add it in next YUMI release.

<br><br><br>
_This Q&A list will be improved over time. To be continued..._