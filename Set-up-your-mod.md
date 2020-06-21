The same process applies to any method your are using: in order to create a mod your need to set up its folder. The only exception is if your are using the [[IniFile Method|inifile-mods]], as [SA Tools](https://github.com/sonicretro/sa_tools/tree/master/SA%20Tools) will create and fill the mod folders for you.

Once you've extracted the Mod Loader into your game's folder you can do **one** of the following:

* Create a folder in the "mods" folder and a "mod.ini" file inside and fill it accordingly

```
Name=
Description=
Author=
Version=
```

* **OR** Use the Mod Manager "New Mod" configurator.

![Mod Manager screenshot highlighting the "new" button](https://user-images.githubusercontent.com/32032763/85237843-14dee700-b42a-11ea-8695-3006e6b6ca4b.jpg) ![Mod Manager Screenshot showing the "New Mod" prompt](https://user-images.githubusercontent.com/32032763/85237889-6ab38f00-b42a-11ea-8aef-3e4e130b1ba1.jpg)

The mod configuration can take other parameters which we will discuss in other tutorials, but here is a list:

```
DLLFile= (DLL Mod)
UpdateUrl= (FTP Update)
ChangelogUrl= (FTP Update)
GitHubRepo= (GitHub Update)
GitHubAsset= (GitHub Update)
GameBananaItemType= (Game Banana Update)
GameBananaItemId= (Game Banana Update)
EXEData= (IniFile)
CHRMODELSData= (IniFile)
```

The [[Update System|set-up-update-system]] is a way to prompt people about new updates, and allow them to be automatically downloaded and installed.