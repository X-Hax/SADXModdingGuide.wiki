# Set up Mod Config



## Introduction
SADX and SA2 Mod Loader both support Mod Configuration which can be set up by making a XML file that the Manager will read as a config.
Since the version **1.2.9** of **SAModManager**, it is possible to make a mod config **WITHOUT** the need of custom code / DLL mod, this method however won't work with the legacy Manager.

In this guide, we will see how to set up the XML file and how to include directories to have basic options for replacement. It is possible to do more than files replacement, but this is more advanced, so we will focus on something simple here. This tutorial assumes you already have a mod set up.

## Setting your Mod Config

For the sake of example, this guide will implement **two different options with multiple choices in one mod**: 
- An option to swap the Super Sonic music with multiple choices
- A simple option to enable or disable a Sonic Skin.

First of all, you need to Open SAModManager, **select your mod, right click -> Edit Mod**.

Once the edit window shows up, look for the field `Include Directories` this is what we want to edit. If you don't see it, update your Mod Manager. Mod Config works in a way so you have to list the **default** directories that will be used for EACH different options separated by a `,` like this:

![SAModManager_2024-05-17_18-29-40](https://github.com/X-Hax/SADXModdingGuide/assets/50106301/cf5c2d5e-1d4b-4c91-ab6a-077a8a14e2f4)

In this example here, the **Superstars folder** will be the default option for the Super Sonic music replacement, while **Klonoa** will be the default option for the Sonic Skin replacement. 
Note that I mentioned **"default directory"**, so in other words, you don't have to list the rest of the sub directories that will be used per option.

Once you press ok, open your Mod folder and you should see the new folders that you listed earlier, in that case here, Klonoa and Superstars.

![image](https://github.com/X-Hax/SADXModdingGuide/assets/50106301/08555e58-7cdf-4670-afe0-61144f83e7f8)

Those sub folders will basically act like a new mod folder for files replacement, the Mod Loader will browse the current folder to find the files needed to replace. You can put inside those subfolders the regular folders normally used to replace files, like `System`, `ReplaceTex`, `Textures`, `figure` etc.

Now, in that case here, if I want to have more choices for the Super Sonic music, then I'll have to create more subfolders. However, if you don't plan to have multiple choices and just want a simple option like a Enable / Disable feature, then you can stick to one folder per option.

Once this is set up, you can put your Mod files inside that you need for each of your options:

**Super Sonic music replacement (Example):**

![image](https://github.com/X-Hax/SADXModdingGuide/assets/50106301/cb89a1be-eefc-45cf-9deb-d13fce3fd43b)

**Sonic skin replacement (Example):**

![image](https://github.com/X-Hax/SADXModdingGuide/assets/50106301/3ab3791a-3eef-4c16-b748-b7c5bf070955)

Now that your mod files are ready, the last step is to set up a XML file that will be used by the Manager to show and select the options.


## Create a Configuration Schema (XML File)

Create a `configschema.xml` file at the root of your mod folder, and create your configuration schema using this example as a base:

```<?xml version="1.0" encoding="utf-8"?>
<ConfigSchema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.sonicretro.org">
	<Groups>
		<Group name="General">
			<Property name="IncludeDir0" type="MusicE" display="Music Style" defaultvalue="0">
				<HelpText>Pick the music style.</HelpText>
			</Property>
			
		<Property name="IncludeDir1" type="skinE" display="Skin Style" defaultvalue="0">
				<HelpText>Pick the skin style.</HelpText>
			</Property>
		</Group>
	</Groups>
	
	
	<Enums>
	
		<Enum name="MusicE">
			<EnumMember name="Superstars" />
			<EnumMember name="Mania" />
		</Enum>
		
		<Enum name="skinE">
			<EnumMember name="Klonoa" />
			<EnumMember name="DX Sonic" />
		</Enum>
			
		</Enums>
</ConfigSchema>
```

So what do we have here?

In summary, the `configschema` contains `Groups` which contains `Properties` and eventually `Enums` containing `EnumMembers.`

This xml file will make the config option in the Mod Manager like this:

![image](https://github.com/X-Hax/SADXModdingGuide/assets/50106301/60b0fbe6-f01a-4f6e-a1a1-2ff3fb4b781a)

So, let's analyze each feature:

Starting with the Enums below:
- `Enums` are basically number, but hidden behind a name, in that case here Superstars is 0, Mania is 1 etc. 
- `Enum Type` (in that case musicE), you can rename that to whatever you like, it is sensitive case though, so be aware.
- `EnumMembers`: This is used to list all your settings per option. They **MUST** match your subfolder names made earlier. Of course, you can add as many member as you want.

As for the rest of the XML file:
- `<Group name=General">` This will show "General" in the Mod Manager settings, this encapsulates all the options that you will add, you can rename it to whatever you want.
- `<Property name="IncludeDir0">` do NOT rename this. "IncludeDirX" is **reserved**, that's how the Mod Manager will detect that it's a config mod without DLL. You MUST follow and use this syntax in order for your mod config to work. Each of your option must use it, starting from 0 and increasing by 1 for each option. You can add as many Property as you want, as long as you follow the syntax.
- `type=MusicE` is the Enum type that we will use so the option knows what to list.
- `Display="Music Style"` This is what the user will see on the Manager Config, you can rename it to whatever you want.
- `defaultvalue=0` is the default value that you want to show up on the Manager Config, in that case here, it will be Superstars and Klonoa since they both equal to 0.

With that in mind, you should have enough information to make your own config file, feel free to edit the values to see how it works and understand the process better. If you did everything well, your options should now work in game as you swap them in the Manager.

Note that if the Manager crashes when you click on **"Configure"**, that means your XML isn't formatted well, it's easy to make a mistake, so pay attention to the syntaxe you used, specially the `""` and `<>`.

NB: Even if you have some options for your mod, if you still have a `system` folder in your mod folder, it will continue to be loaded and will have priority over your options, this can be useful if you have some common files that should be loaded regardless of the settings, that way you can reduce your mod size and not duplicate files.

Finally, while testing your mod config, you will notice that a `config.ini` file get created, you don't want to ship this file when releasing your mod or updating it, otherwise people will have your saved settings instead of the default ones, it's not a big deal, but it's best to keep the default values you originally intended to.

From here, you have enough info to make basic options without a DLL mod. Feel free to join the x-hax server if you need any help with this!


___________________________________________________________________________

## Going Further (Advanced / Old Method with custom code)

If you want more possibilities than just basic file replacement, it is possible to use custom code with a DLL mod to implement basically anything depending on the current option. 

The configschema file has a lot more features that can be combined with a DLL mod, we used enum for basic replacement, but if you use code you can use string, float, int, bool etc. 

Additionally, more elements that you can implement in your XML file:
* `minvalue`: the minimum value for integer/float property values.
* `maxvalue`: the maximum value for integer/float property values.
* `alwaysinclude`: whether the property should be written in the ini if it's using the default value. 

First, you will have to set up a DLL Mod(https://github.com/X-Hax/SADXModdingGuide/wiki/Create-a-DLL-Mod) if you haven't already. 

Once it's done you will need to make your code read the ini file that the Mod Loader will yield, you can use the IniFile class that MainMemory wrote in [mod-manager-common](https://github.com/sonicretro/mod-loader-common).

### Importing the class

**Easy method:**

1. Copy `IniFile.hpp`, `IniFile.cpp`, `Utils.h`, `TextConv.hpp` and `TextConv.cpp` in your project folder.
2. Move the two cpp files next to your other source files in Visual Studio.
3. If you have `pch.h` instead of `stdafx.h`, rename the `stdafx.h` includes in IniFile.cpp and TextConv.cpp to `pch.h`.
4. [Remove security warnings](https://docs.microsoft.com/en-us/cpp/error-messages/compiler-warnings/compiler-warning-level-3-c4996?view=msvc-170) (or resolve them.)

**Git method:**

1. Add the [mod-manager-common](https://github.com/sonicretro/mod-loader-common) repository as a submodule.
2. In Visual Studio, right click your solution, click "add existing project", and add `ModLoaderCommon.vcxproj`.
3. Then right click your project, click on build order, and make "mod-loader-common" as a dependency of your project.
4. Open the properties of your project, go to additional includes and add `$(SolutionDir)mod-loader-common/ModLoaderCommon`.
5. In the Linker -> Input -> Additional Dependencies, add `$(SolutionDir)bin\ModLoaderCommon.lib`.

It should now build. Note that you can add [sadx-mod-loader](https://github.com/sonicretro/sadx-mod-loader) as a submodule instead, as mod-loader-common is already part of it.

### The code

Head over to the cpp file with the Init function and add `#include "IniFile.hpp"` below the pch/stdafx include.

Then you can adapt the following code to your need in the Init function:

```
const IniFile* config = new IniFile(std::string(path) + "\\config.ini");

bool value_bool = config->getBool("", "ConfigBool", true);
int value_int = config->getInt("", "ConfigInt", 120);
float value_float = config->getFloat("", "ConfigFloat", 1.25f);
std::string value_string = config->getString("", ConfigCharacter, "Sonic");

delete config;
```

Any of the get function work as follows: it first take the group name (we only use an empty named group), then the parameter name and finally the default value that will be used if `config.ini` is missing or if the setting is missing from it.

That's it!