One thing you can do by using DLL is to have configurable options. You can easily provide a configuration form to the Mod Loader with a simple file, and read the resulting ini file in code.

## Create a configuration scheme

The Mod Loader can show a configure mod for your mod by simply providing it a `configschema.xml` file at the root of your mod folder.

Basic format:
```
<?xml version="1.0"?>
<ConfigSchema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.sonicretro.org">
  <Groups>
    <Group name="">
      <Property name="ConfigBool" type="bool" defaultvalue="True" />
      <Property name="ConfigInt" type="int" defaultvalue="120" />
      <Property name="ConfigFloat" type="float" defaultvalue="1.25" />
      <Property name="ConfigString" type="string" defaultvalue="Text" />
    </Group>
  </Groups>
</ConfigSchema>
```

The name of an element is how you will access the value from a DLL. If you want the form to show something else you can use "display" as follows:

```
<Property name="ConfigBool" type="bool" defaultvalue="True" display="Enable something" />
<Property name="ConfigInt" type="int" defaultvalue="120" display="The number of something" />
```

You can also provide a list of elements as a setting:

```
<?xml version="1.0"?>
<ConfigSchema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.sonicretro.org">
  <Groups>
    <Group name="">
      <Property name="ConfigCharacter" type="Characters" defaultvalue="Sonic" />
    </Group>
  </Groups>
  <Enums>
    <Enum name="Characters">
      <EnumMember name="Sonic" />
      <EnumMember name="Tails" />
      <EnumMember name="Knuckles" />
    </Enum>
  </Enums>
</ConfigSchema>
```

Here is how it could look:

![config](https://user-images.githubusercontent.com/32032763/129421998-a97be0ee-f76a-4ef8-af84-473781fd2c86.png)

## Reading the configuration

In order to read the ini file that the Mod Loader will yield, you can use the IniFile class that MainMemory wrote in [mod-manager-common](https://github.com/sonicretro/mod-loader-common).

### Importing the class

**Easy method:**

1. Copy `IniFile.hpp`, `IniFile.cpp`, `Utils.h`, `TextConv.hpp` and `TextConv.cpp` in your project folder.
2. Move the two cpp files next to your other source files in Visual Studio.
3. Remove security warnings (or use fopen_s instead of fopen.)

**Git method:**

1. Add the [mod-manager-common](https://github.com/sonicretro/mod-loader-common) repository as a submodule.
2. In Visual Studio, right click your solution, click "add existing project", and add `ModLoaderCommon.vcxproj`.
3. Then right click your project, click on build order, and make "mod-loader-common" as a dependency of your project.
4. Open the properties of your project, go to additional includes and add `$(SolutionDir)mod-loader-common/ModLoaderCommon`.
5. In the Linker -> Input -> Additional Dependencies, add `$(SolutionDir)bin\ModLoaderCommon.lib`.

It should now build. Note that you can add [sadx-mod-loader](https://github.com/sonicretro/sadx-mod-loader) as a submodule instead, as mod-loader-common is already part of it.

### The code

Include `IniFile.hpp`, then create an IniFile instance using the mod path of the init function as follows:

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