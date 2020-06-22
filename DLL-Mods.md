This guide aims at explaining DLL mods to beginners.

# What can I do with DLL mods?

While Mod Loader allows easy replacement of gamefiles and modification of some data supported by [SA Tools](https://github.com/sonicretro/sa_tools/tree/master/SA%20Tools), DLL injection is its feature that has close to no limitation. Here is a list of things you can do with DLL mods:
* Call functions of the game, and set variable of the game whenever you want. The Mod Loader includes a list of hundreds of identified functions and variables to use. You can for example load any object anywhere you want using the LoadObject function. You can also set the number of Rings if specific conditions are met (like pressed buttons) by simply editing the `Rings` variable (after checking PressedButtons for example).
* Add new features. Other Mod Loader features allows replacement of existing data, but the only way to create new data is by making dll mods.
* Modifying the game's code freely. While it is possible to do that using the Mod Loaders' Codes.lst system, editing values is easier in code.
* Load custom models and create custom object code. This is used extensively in [Heroes Conversion](https://github.com/kellsnc/sadx-heroes-mod), [Windy Valley Autodemo](https://github.com/ItsEasyActually/AutoDemo_WindyValley) or [SA2 Conversion](https://github.com/Sora-yx/SADX-SA2-Mod).
* Create new levels from scratch, leaving sadx stages untouched.
* Completely change SADX functions to replace existing ones.
* Create configurations for your mods, like the extremely configurable [Dreamcast Conversion](https://github.com/PiKeyAr/sadx_dreamcast)
* Use Mod Loader features like HelperFunctions (set of tools to ensure compatibility between mods that edit similar data.)
* Everything the Mod Loader allows you to do without dll mods.
* Do crazy things (see the github accounts of [MainMemory](https://github.com/MainMemory), [SonicFreak94](https://github.com/michael-fadely), [PkR](https://github.com/PiKeyAr), [ItsEasyActually](https://github.com/ItsEasyActually), [Sora](https://github.com/Sora-yx), [Exant](https://github.com/Exant64) or [Kell](https://github.com/kellsnc) to learn about the possibilities.)

You should use DLL mods if you plan on doing more than replacing assets. If you just want to replace an existing level or character for example, use SA Tools and let it build the mod for you. If you want to make new set files, just put your new set file in your mod's system folder. If your mod doesn't need a dll, it should not use one.

Most people think coding is complicated but it's alright. The SADX Modding scene as numerous open source mods online and a Discord server to help you. You can start by copying and editing existing mods to learn things, and little by little do your own things. We will go through the most basic way to set up a dll project, but know that you can [download source codes of existing mods](#download-a-dll-mod-source).

**Note:** point _3_ and _4. b_ are entirely optional. The guide might seem long or complicated with these points, but they are just quality of life things for the future. You don't need them if you're just doing a test mod!

# Set up a DLL Mod Project

## 1. Prerequisites
* You will need Visual Studio, any version will work but I will use Visual Studio 2019 for the screenshots.<br>
Download Visual Studio Community here [https://visualstudio.microsoft.com/fr/downloads/](here).<br>
In the installation configuration, click "Desktop Development with c++" and hit Install.<br>
_Note: if you don't want everything it gives you, you only need the toolkit (the latest is v142), the SDK and the debugger._

![GIF showing how to download c++ components into VS](https://user-images.githubusercontent.com/32032763/85238731-4490ed80-b430-11ea-9a9e-d51ab161ccb7.gif)
* (optional) You can download either [Git](https://git-scm.com/downloads) (command line) which will allow you to keep track of your changes or publish your code on github.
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

Navigate to the location you've chose for the project. The folder where the `.sln` file is is called the "Project folder", the subfolder containing the `.vcxproj`s files is called the "Solution folder".

## 3. _(Optional)_ Use Git to control your source code

Git allows you to keep an history of every commit you do. A commit is like a checkpoint. Whenever you've added a feature, you can commit it and it will be saved. That way, if you made a big mistake and do not know how to revert it, you can go back to a previous version of your codebase. You can also cancel modifications of a specific file. The other advantage of using git is that you'll be able to add your project to GitHub easily, and you'll be able to work with submodules: a way to always have the mod loader files up to date, and to not have local copies of outdated ones.

**Important:** this is not needed, you can jump to [setting up a basic project](#set-up-basic-mod-project-beginners) if you don't want to use Git. Git should be used if you want to make a big project, or if you want to publish the source code easily. If it's just a test mod, you can either set Git later, or don't set it at all!

### 3. a. Create your repository using the Visual Studio plugin (beginners)

Installed by default in Visual Studio 2019, and available for download bellow this version, the Git plugin is in the bottom right-hand corner.

1. Click "Add to Source Control"

![](https://user-images.githubusercontent.com/32032763/85297539-27e1cd80-b4a3-11ea-930e-b0c1a487c806.jpg)

2. It's done, Visual Studio has created the gitignore and gitattributes files that prevent temporary files to be sent, and has pushed your project.
3. You can now click on the Pen to push (save) modifications and on the up arrow to publish on GitHub.

![](https://user-images.githubusercontent.com/32032763/85297541-287a6400-b4a3-11ea-90fb-9416bdbfca5c.jpg)

### 3. b. Create your repository using Git commands

1. Double click on `git-cmd.exe`.
2. You need to do this only once ever, run `git config --global user.name "GITHUB NAME"` and `git config --global user.email "GIT EMAIL"`.
3. Run `cd PathToYourModProjectFolder` (where the `.sln` file is.)
4. Run `git init`.
5. Download Visual Studio's[.gitignore](https://github.com/github/gitignore/blob/master/VisualStudio.gitignore) and [.gitattributes](https://github.com/alexkaratarakis/gitattributes/blob/master/VisualStudio.gitattributes). They must be named `.gitignore` and `.gitattributes` respectively and need to be in your project folder. Those files prevent temporary or useless files to be sent on GitHub, since they usually contain local information and since they are taking a lot of space.
6. Add all modified files (in this case, every file) with `git add --all`.

![](https://user-images.githubusercontent.com/32032763/85297546-2912fa80-b4a3-11ea-8a36-a600381b2e50.jpg)

7. Create your first commit by running `git commit -m "Initial commit"`
8. To publish on GitHub use:

```
git remote add origin TheUrlProvidedOnYourGitHubRepository
git push origin master
```

And it is done. Now when you want to make a commit (or a checkpoint if you prefer), use this routine:

```
git add --all
git commit -m "CommitName"
git push origin master
```

## 4. Set up the mod loader includes and libraries

You now have 2 options:

* Set up a [basic project](#set-up-basic-mod-project-beginners) : if you are not using Git or don't want to use git submodules, follow this. It's also the fastest way, and what I recommend for beginners.
* Set up a [full project](#set-up-full-mod-project-using-git) : if you are using Git, we can set up a working environment that can automatically retrieve Mod Loader updates, and prevent having to put Mod Loader files into your project.

### 4. a. Set up Basic Mod Project (beginners)

1. Download the [SADX Mod Loader source code](https://github.com/sonicretro/sadx-mod-loader) by clicking on "Clone" then "Download as ZIP"
2. Navigate to `SADXModLoader\include` and extract its content to your solution folder (where `my-mod.vcxproj` is)

![Screenshot of the result of step 2](https://user-images.githubusercontent.com/32032763/85241482-43fe5400-b43c-11ea-8493-9d2d2ad5583a.jpg)

3. In Visual Sutdio, open `pch.h` or `stdafx.h` depending on your environment, and add `#include "SADXModLoader.ini"` bellow the existing include.
4. Build the solution ("Build" in the top panel -> "Build Solution") to check if it works.

If compilation fails be sure that you are compiling in x86 mode (top panel), that `#include "SADXModLoader.ini"` is bellow everything and that in the properties of your project ("Project" in the top panel -> "Properties") you are using an existing SDK and toolset. If it tells you none exist, you need to modify your Visual Studio Installation.

If it doesn't complain about anything, well done it's almost finished! You can jump to [Create the Entry Point](#create-the-entry-point).

Note that to use configuration files, we'll have to add includes from libmodutils and the IniFile and TextConv cpp files.

### 4. b. Set up Full Mod Project (using Git)

You need Git installed to do this, as the Visual Studio plugin does not support submodule addition.

1. Run "git-cmd.exe"
2. Type "cd PathToYourModProjectFolder"
3. Type `git submodule add https://github.com/sonicretro/sadx-mod-loader`
4. Type `git submodule update --init --recursive`<br>Your project now contains the Mod Loader files in `YourProjectFolder\sadx-mod-loader`!

![](https://user-images.githubusercontent.com/32032763/85297543-287a6400-b4a3-11ea-8baf-f0f5ae45e61d.jpg)

5. In Visual Studio, click "Project" (top panel) -> "Properties"
5. a. Navigate to "C/C++" -> "General" -> "Additional Include Directories" and enter `$(ProjectDir)..\sadx-mod-loader\libmodutils;$(ProjectDir)..\sadx-mod-loader\mod-loader-common\ModLoaderCommon;$(ProjectDir)..\sadx-mod-loader\SADXModLoader\include`
5. b. Navigate to "Linker -> "Input" -> "Additional Dependencies" and enter `$(ProjectDir)..\bin\ModLoaderCommon.lib;$(ProjectDir)..\bin\libmodutils.lib;%(AdditionalDependencies)`<br>
There you go, you have every feature of the Mod Loader, you don't need to retrieve include files anymore.<br>
If you are upgrading from the basic version, you can now delete the Mod Loader include files we've put into your solution folder.

![](https://user-images.githubusercontent.com/32032763/85297804-86a74700-b4a3-11ea-9b03-3c5dc99b3556.jpg)

6. In Visual Sutdio, open `pch.h` or `stdafx.h` depending on your environment, and add `#include "SADXModLoader.ini"` bellow the existing include.
7. Build the solution ("Build" in the top panel -> "Build Solution") to check if it works, make sure you are in x86 mode (top panel.)

## 5. Create the Entry Point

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
		// Executed before the game processes input
	}

	__declspec(dllexport) void __cdecl OnControl()
	{
		// Executed when the game processes input
	}

	__declspec(dllexport) void __cdecl OnRenderDeviceReset()
	{
		// Executed when the window size changes
	}

	__declspec(dllexport) void __cdecl OnRenderDeviceLost()
	{
		// Executed when the game fails to render the scene
	}

	__declspec(dllexport) void __cdecl OnRenderSceneStart()
	{
		// Executed before the game starts rendering the scene
	}

	__declspec(dllexport) void __cdecl OnRenderSceneEnd()
	{
		// Executed when the game finishes rendering the scene
	}
	
	__declspec(dllexport) void __cdecl OnExit()
	{
		// Executed when the game is about to terminate
	}
	__declspec(dllexport) ModInfo SADXModInfo = { ModLoaderVer };
}
```

The way it works is simple: the Mod Loader loads your dll, and searches for the ModInfo. If it finds it, then it's a valid dll mod, it will add your exported functions to its lists. Then the Mod Loader runs the exported functions accordingly. You can remove exported functions you won't need. If you want to create functions, create them outside of the `extern "C"`.

To test if it works, you can add `Rings = 999` in OnFrames and it will, everyframe, set the number of Rings to `999`

## 6. Add our DLL to the mod folder

Now the last thing you need to do is add `DLLFile=DLLNAME.dll` to your mod.ini and the DLL in your mod folder. <br> 
The DLL will be located in the Debug/Release folder at the root of your poject. Don't forget to enable the mod!

![](https://user-images.githubusercontent.com/32032763/85241610-ac4d3580-b43c-11ea-8989-36e3477fbd04.jpg)
![](https://user-images.githubusercontent.com/32032763/85241611-ad7e6280-b43c-11ea-92e1-7563b0dea766.jpg)

[Screenshot of the result](https://user-images.githubusercontent.com/32032763/85241746-2b426e00-b43d-11ea-8d40-0d0b13eb40fc.jpg)

**Important:** If you want to release your mod, be sure to set the build mode to "Release" as only people with the debugger will be able to run the application, and it will be unoptimized.