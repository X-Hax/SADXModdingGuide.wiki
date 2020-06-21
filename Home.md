Welcome to the SADX Modding Guide! <br>
This guide aims at explaining the different methods available to mod Sonic Adventure DX using [MainMemory](https://github.com/MainMemory)'s [SADX Mod Loader](https://github.com/sonicretro/sadx-mod-loader).

The Mod Loader is a powerful tool that offers different ways of editing the game in addition to graphic improvements. We will go over the different methods it provides in this guide. The [table of contents](#table-of-contents) will tell you which methods will suit your needs.

## Prerequisites for every tutorials
* Sonic Adventure DX 2004 on PC, with the US executable.
* SADX Mod Loader: you can download the latest version [here](http://mm.reimuhakurei.net/sadxmods/SADXModLoader.7z).
* Set up your mod folder, learn how in the [[Set up your mod|setting-up-your-mod]] page.

## Table of contents
1. [[Basic File Replacement|basic-file-replacement]] : Replace any file in the system folder and its subdirectories. If you want to replace a layout, a camera or a texture file, this is the way to go.
2. [[Texture Pack Replacement|texture-pack-replacement]] : Replace PVMs (the texture pack format used by SADX) with PVMXs (a custom format by [SonicFreak94](https://github.com/michael-fadely)) which supports hd textures.
3. [[Sound Pack Replacement|sound-pack-replacement]] : Replace DATs (the sound format used by SADX) with a folder structure (easier to manage.)
4. [[Cheat Code Method|cheat-code-mods]] : Modify the game's code at load time with simple instructions. You can disable functions or change static values with this. It is used for the "Codes" tab in the Mod Manager, but any mod can add and run Cheat Codes.
5. [[IniFile Method|inifile-mods]] : Replace data located in the game's executable or its DLLs. Use this if you want to replace a level geometry, an object model or a character model for example. You will need [SA Tools](https://github.com/sonicretro/sa_tools/tree/master/SA%20Tools) to create an inifile replacement.
6. [[DLL Method|dll-mods]] : This is the most complex method for beginners but it's the most powerful. You can do what the Cheat Code and IniFile methods can do, plus countless other things like creating custom objects from scratch, adding new level slots, calling functions from the game's code directly, etc. Useful if you want to improve your custom levels or do crazy things. Don't use this if you just want to replace level geometry and stop there. <br> See the github accounts of MainMemory, SonicFreak94, [PkR](https://github.com/PiKeyAr), [ItsEasyActually](https://github.com/ItsEasyActually), [Sora](https://github.com/Sora-yx), [Exant](https://github.com/Exant64) or [Kell](https://github.com/kellsnc) to learn about the possibilities.