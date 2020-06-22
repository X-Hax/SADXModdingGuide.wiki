If you have [[set up your mod|setting-up-your-mod]], you should have a mod folder now. <br>
First, create a "System" folder in your mod's folder, then do the following:

1. Copy the file you want to edit
2. Edit it using the tool of your choice, there is a tool for almost everything in [SA Tools](https://github.com/sonicretro/sa_tools/tree/master/SA%20Tools), you can check the [[Tools List|tools-list]] for more information.
3. Place the edited file in your mod's system folder, it must be named the same as the file you are replacing. For example if you are editing `GAMEPATH\system\SET0100S.SET`, the edited file will be in `GAMEPATH\mods\YOURMOD\system\SET0100S.SET`.

The mod loader then links files on startup. <br> The only way to rename files currently is to use a [[DLL Mod|dll-mods]].

If you want to edit a sound file, you must copy the file hierarchy: if you want to replace `GAMEPATH\system\sounddata\bgm\wma\sonic.wma`, the edited file will be in `GAMEPATH\mods\YOURMOD\system\sounddata\bgm\wma\sonic.wma`.

Note that the Mod Loader brings support to _every sound format_ supported by [Bass](http://www.un4seen.com) and [vgmstream](https://github.com/losnoco/vgmstream#supported-file-types) to BGM and Voices.
Sound Effects are still limited to the original format, but you can skip the use of DAT archives using [[Sound Pack Replacement|sound-pack-replacement]].

You can replace PVMs by editing them with Texture Editor (SA Tools) and saving them as PVM. However, this reduces the quality of your textures. If you want to use high quality textures, you can save them as PVMX and use [[Texture Pack Replacement|texture-pack-replacement]] by placing them in `YOURMOD\textures`.