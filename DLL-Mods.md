This guide aims at explaining DLL mods to beginners.

# What can I do with DLL mods?

While Mod Loader allows easy replacement of gamefiles and modification of some data supported by [SA Tools](https://github.com/sonicretro/sa_tools/tree/master/SA%20Tools), DLL injection is its feature that has close to no limitation. Here is a list of things you can do with DLL mods:
* Call functions of the game, and set variable of the game whenever you want. The Mod Loader includes a list of hundreds of identified functions and variables to use. You can for example load any object anywhere you want using the LoadObject function. You can also set the number of Rings if specific conditions are met (like pressed buttons) by simply editing the `Rings` variable (after checking PressedButtons for example).
* Add new features. Other Mod Loader features allows replacement of existing data, but the only way to create new data is by making dll mods.
* Modifying the game's code freely. While it is possible to do that using the Mod Loaders' Codes.lst system, editing values is easier in code.
* Load custom models and create custom object code. This is used extensively in [Heroes Conversion](https://github.com/kellsnc/sadx-heroes-mod), [Windy Valley Autodemo](https://github.com/ItsEasyActually/AutoDemo_WindyValley) or [SA2 Conversion](https://github.com/Sora-yx/SADX-SA2-Mod).
* Create new levels from scratch, leaving sadx stages untouched.
* Completely change SADX functions to replace existing ones
* Create configurations for your mods, like the extremely configurable [Dreamcast Conversion](https://github.com/PiKeyAr/sadx_dreamcast)
* Use Mod Loader features like HelperFunctions (set of tools to ensure compatibility between mods that edit similar data.)
* Everything the Mod Loader allows you to do without dll mods
* Do crazy things (see the github accounts of [MainMemory](https://github.com/MainMemory), [SonicFreak94](https://github.com/michael-fadely), [PkR](https://github.com/PiKeyAr), [ItsEasyActually](https://github.com/ItsEasyActually), [Sora](https://github.com/Sora-yx), [Exant](https://github.com/Exant64) or [Kell](https://github.com/kellsnc) to learn about the possibilities.)

You should use DLL mods if you plan on doing more than replacing assets. If you just want to replace an existing level or character for example, use SA Tools and let it build the mod for you. If you want to make new set files, just put your new set file in your mod's system folder. If your mod doesn't need a dll, it should not use one.

Most people think coding is complicated but it's alright. The SADX Modding scene as numerous open source mods online and a Discord server to help you. You can start by copying and editing existing mods to learn things, and little by little do your own things. We will go through the most basic way to set up a dll project, but know that you can [download source codes of existing mods](#download-a-dll-mod-source).

# Set up a DLL Mod Project

## 1. Prerequisites
* You will need Visual Studio, any version will work but I will use Visual Studio 2019 for the screenshots.<br>
Download Visual Studio Community here [https://visualstudio.microsoft.com/fr/downloads/](here).<br>
In the installation configuration, click "Desktop Development with c++" and hit Install.<br>
_Note: if you don't want everything it gives you, you only need the toolkit (the latest is v142), the SDK and the debugger._

![GIF showing how to download c++ components into VS](https://user-images.githubusercontent.com/32032763/85238731-4490ed80-b430-11ea-9a9e-d51ab161ccb7.gif)
* (optional) You can download [Git](https://git-scm.com/downloads) which will allow you to keep track of your changes or publish your code on github.
* (optional) If you have Visual Studio 2017 or lower, you can download the [GitHub Extension](https://marketplace.visualstudio.com/items?itemName=GitHub.GitHubExtensionforVisualStudio). It is by default on Visual Studio 2019.

## 2. Set up the DLL Project

Now we need to create the base of our dll mod, it will create the an empty dll.
If you're experienced with Visual Studio, just create an empty dll project, otherwise follow the tutorial:

1. Click on "Create a new project" on the starting page. If there's no starting page, click on "File" then "New project".

![Example of step 1](https://user-images.githubusercontent.com/32032763/85239530-6ab88c80-b434-11ea-9d25-4c84d7922418.jpg)

2. Select the Dynamic Link Library template

![Example of step 2](https://user-images.githubusercontent.com/32032763/85239534-6db37d00-b434-11ea-83bb-60e075896fc7.jpg)

3. Choose a name and a location for your project. The location doesn't really matter, it can be moved.

![Example of step 3](https://user-images.githubusercontent.com/32032763/85239537-7015d700-b434-11ea-9e0c-6c5817cb415b.jpg)

## 3. Set up the mod loader includes and libraries

Now you have two choices. 

* Set up a [basic project](#set-up-basic-mod-project) : access to all known sadx functions and variables, HelperFunctions. We won't be using Git, it will be easy and straightforward.
* Set up a [full project](#set-up-full-mod-project-using-git) : access to all known sadx functions and variables, HelperFunctions, config files, model and animation file classes, history of your mod codebase, ability to publish your mod on GitHub, cleaner project, etc. We will use Git.

If you just want to learn the basics of dll modding and see if you're able to do c++ mods, I recommend starting with a basic project. You will still be able to "upgrade" your project later or do a new one.

Note that by "basic" I mean easy and quick to do, it's not an official terminology or whatever.

### 3. a. Set up Basic Mod Project

1. Download the [SADX Mod Loader source code](https://github.com/sonicretro/sadx-mod-loader) by clicking on "Clone" then "Download as ZIP"
2. Navigate to `SADXModLoader\include` and extract its content to your solution folder (where `my-mod.vcxproj` is)

![Screenshot of the result of step 2](https://user-images.githubusercontent.com/32032763/85241482-43fe5400-b43c-11ea-8493-9d2d2ad5583a.jpg)

3. In Visual Sutdio, open `pch.h` or `stdafx.h` depending on your environment, and add `#include "SADXModLoader.ini"` bellow the existing include.
4. Build the solution ("Build" in the top panel -> "Build Solution") to check if it works.

If compilation fails be sure that you are compiling in x86 mode (top panel), that `#include "SADXModLoader.ini"` is bellow everything and that in the properties of your project ("Project" in the top panel -> "Properties") you are using an existing SDK and toolset. If it tells you none exist, you need to modify your Visual Studio Installation.

If it doesn't complain about anything, well done it's almost finished! You can jump to [Create the Entry Point](#create-the-entry-point).

### 3. b. Set up Full Mod Project (using Git)

## 4. Create the Entry Point

In Visual Studio, add a new cpp file in the "Source Files" filter.

![Screenshot of how to add a cpp file to the Source Files filter](https://user-images.githubusercontent.com/32032763/85241568-82940e80-b43c-11ea-828a-80b1906a3854.jpg)

Name it whatever you want, that will be the entry point of the mod. I usually name it `mod.cpp` and insert the following code:

```
#include "pch.h"
// or if it's stdafx, #include "stdafx.h"

extern "C"
{
	__declspec(dllexport) void __cdecl Init(const char *path, const HelperFunctions &helperFunctions)
	{
		// Executed at startup, contains helperFunctions and the path to your mod (useful for getting the config file.)
	}

	__declspec(dllexport) void __cdecl OnFrame()
	{
		// Executed every running frame of SADX
	}

	__declspec(dllexport) void __cdecl OnInput()
	{
		// Executed when an input is pressed or held
	}

	__declspec(dllexport) void __cdecl OnRenderDeviceReset()
	{
		// Executed when the window size changes
	}
	
	__declspec(dllexport) ModInfo SADXModInfo = { ModLoaderVer };
}
```

The way it works is simple: the Mod Loader loads your dll, and searches for the ModInfo. If it finds it, then it's a valid dll mod, it will add your exported functions to its lists. Then the Mod Loader runs the exported functions accordingly. You can remove exported functions you won't need. If you want to create functions, create them outside of the `extern "C"`.

To test if it works, you can add `Rings = 999` in OnFrames and it will, everyframe, set the number of Rings to `999`

## 5. Add our DLL to the mod folder

Now the last thing you need to do is add `DLLFile=DLLNAME.dll` to your mod.ini and the DLL in your mod folder. <br> 
The DLL will be located in the Debug/Release folder at the root of your poject. Don't forget to enable the mod!

![](https://user-images.githubusercontent.com/32032763/85241610-ac4d3580-b43c-11ea-8989-36e3477fbd04.jpg)
![](https://user-images.githubusercontent.com/32032763/85241611-ad7e6280-b43c-11ea-92e1-7563b0dea766.jpg)

[Screenshot of the "basic" method result](https://user-images.githubusercontent.com/32032763/85241746-2b426e00-b43d-11ea-8d40-0d0b13eb40fc.jpg)

**Important:** If you want to release your mod, be sure to set the build mode to "Release" as only people with the debugger will be able to run the application, and it will be unoptimized.