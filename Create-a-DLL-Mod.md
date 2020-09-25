# Introduction

If you want to have more control over the game, you can compile a DLL to modify the game's own code easily: the Mod Loader will inject it for you. Basically, you can change every function of the game, create new ones, run your own code, etc. For example you could create custom object definitions like ItsEasyActually and SuperCoolSonic do in Autodemo WindyValley, or like I do in Heroes Conversion.

You should use DLL mods if you plan on doing more than replacing assets. If you just want to replace an existing level or character for example, use SA Tools and let it build the mod for you. If you want to make new set files, just put your new set file in your mod's system folder. If your mod doesn't need a dll, it's best not to use one.

I will go through the most basic way to set up an empty dll mod, to show you how easy it can be. There are other ways to achieve this, that allow for better project management, but it's a bit more tedious for a beginner. Know that you can also [download source codes of existing mods](#download-a-dll-mod-source) to train yourself.

# Set up a DLL Mod Project

## 1. Prerequisite
You will need Visual Studio, any version will work but I will use Visual Studio 2019 for the screenshots.<br>
Download Visual Studio Community here [https://visualstudio.microsoft.com/fr/downloads/](here).<br>
In the installation configuration, click "Desktop Development with c++" and hit Install.<br>
_Note: if you don't want everything it gives you, you only need the toolkit (the latest is v142), the SDK and the debugger._

![GIF showing how to download c++ components into VS](https://user-images.githubusercontent.com/32032763/85238731-4490ed80-b430-11ea-9a9e-d51ab161ccb7.gif)

## 2. Set up the DLL Project

Now we need to create the base of our dll mod, it will create the an empty dll.
If you're experienced with Visual Studio, just create an empty dll project, otherwise follow the tutorial:

1. Click on "Create a new project" on the starting page. If there's no starting page, click on "File" then "New project".

![Example of step 1](https://user-images.githubusercontent.com/32032763/85239530-6ab88c80-b434-11ea-9d25-4c84d7922418.jpg)

2. Select the Dynamic Link Library template

![Example of step 2](https://user-images.githubusercontent.com/32032763/85239534-6db37d00-b434-11ea-83bb-60e075896fc7.jpg)

3. Choose a name and a location for your project. The location doesn't really matter, it can be moved.

![Example of step 3](https://user-images.githubusercontent.com/32032763/85239537-7015d700-b434-11ea-9e0c-6c5817cb415b.jpg)

Navigate to the location you've chose for the project. The folder where the `.sln` file is is called the `Project folder`, the subfolder containing the `.vcxproj` file is called the `Solution folder`.

## 3. Set up the mod loader includes

The Mod Loader includes contain the location of a lot of SADX functions and variables. Since this is a beginner guide, we will put the includes directly in the project, it will be enough for you. If you want to go further, I will do a tutorial on Git and project dependencies later on.

1. Open the `programming` folder that is in your game's folder (it is included with the [Mod Loader](https://github.com/sonicretro/sadx-mod-loader))
2. Copy the files into your Solution folder (where `my-mod.vcxproj` is) <br> _Note that only the files in the screenshots are necessary, the rest is optional._

![Screenshot of the result of step 2](https://user-images.githubusercontent.com/32032763/85241482-43fe5400-b43c-11ea-8493-9d2d2ad5583a.jpg)

3. In Visual Studio, open `pch.h` or `stdafx.h` depending on your environment, and add `#include "SADXModLoader.h"` bellow the existing include.
4. Build the solution ("Build" in the top panel -> "Build Solution") to check if it works.

If compilation fails be sure that you are compiling in **x86 mode** (top panel), that `#include "SADXModLoader.h"` is bellow everything and that in the properties of your project ("Project" in the top panel -> "Properties") you are using an existing SDK and toolset. If it tells you none exist, you need to modify your Visual Studio Installation. If it doesn't work, please tell us on Discord.

## 4. Create the Entry Points

You have everything needed for the dll, now we just need to provide the entry points.
In Visual Studio, add a new cpp file in the "Source Files" filter.

![Screenshot of how to add a cpp file to the Source Files filter](https://user-images.githubusercontent.com/32032763/85241568-82940e80-b43c-11ea-828a-80b1906a3854.jpg)

Name it whatever you want, and then insert the code bellow. 
Note that you can remove the entry points that you don't need.

```
#include "pch.h"
// or #include "stdafx.h" for previous Visual Studio versions

extern "C"
{
	__declspec(dllexport) void __cdecl Init(const char *path, const HelperFunctions &helperFunctions)
	{
		// Executed at startup, contains helperFunctions and the path to your mod (useful for getting the config file.)
		// This is where we override functions, replace static data, etc.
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

	__declspec(dllexport) ModInfo SADXModInfo = { ModLoaderVer }; // This is needed for the Mod Loader to recognize the DLL.
}
```

And it is done, you can now built the solution just like we did previously, and it will output a valid DLL. To test if it works, you can add `Rings = 999;` in the OnFrames function and it will, every frame, set the number of Rings to `999`. [Screenshot of the result](https://user-images.githubusercontent.com/32032763/85241746-2b426e00-b43d-11ea-8d40-0d0b13eb40fc.jpg).

## 5. Add our DLL to the mod folder

Now the last thing you need to do is add `DLLFile=DLLNAME.dll` to your mod.ini, and move the DLL into your mod folder. <br> 
The DLL will be located in the Debug/Release folder at the root of your project folder. Don't forget to enable the mod in the Mod Manager!

**Important:** If you want to release your mod online, be sure to set the build mode (top panel) to `Release`, otherwise only people with the debugger will be able to run your mod.

![](https://user-images.githubusercontent.com/32032763/85241610-ac4d3580-b43c-11ea-8989-36e3477fbd04.jpg)
![](https://user-images.githubusercontent.com/32032763/85241611-ad7e6280-b43c-11ea-92e1-7563b0dea766.jpg)