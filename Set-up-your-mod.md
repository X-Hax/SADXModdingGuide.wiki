This tutorial covers the creation of an empty mod. <br>
You need this for any kind of mod you are making, except if you are using the [SA Tools](https://github.com/X-Hax/sa_tools/wiki) build system (since it will create the mod folder for you.)

1. Open the Mod Manager
2. Click `New...`
3. Fill in the required informations.

![Mod Manager screenshot highlighting the "new" button](https://user-images.githubusercontent.com/32032763/85237843-14dee700-b42a-11ea-8695-3006e6b6ca4b.jpg) ![Mod Manager Screenshot showing the "New Mod" prompt](https://user-images.githubusercontent.com/32032763/85237889-6ab38f00-b42a-11ea-8aef-3e4e130b1ba1.jpg)

This will create a folder in the `mods\` folder containing a `mod.ini` file. <br>
It will be **your mod folder**. This is where you will put replacement files, your dll, etc.

The `mod.ini` config file has other parameters, but we will cover them in their appropriate tutorials. <br> Here is a list of them:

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

Now you can do one of the following:
* [[Replace a game file|basic-file-replacement]]
* [[Create a DLL Mod|Create-a-DLL-Mod]]
* [[Add Cheat Codes|cheat-code-mods]]
* [[Add Mod Dependencies|Mod-Dependencies]]