You can provide a configuration schema to the Mod Manager in order to show a configuration button. The manager will produce a config.ini file that you can parse in a dll mod.

## Create a configuration schema

Create a `configschema.xml` file at the root of your mod folder, and create your configuration schema using this example as a base:

```
<?xml version="1.0"?>
<ConfigSchema xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance" xmlns:xsd="http://www.w3.org/2001/XMLSchema" xmlns="http://www.sonicretro.org">
  <Groups>
    <Group name="">
      <Property name="ConfigBool" type="bool" defaultvalue="True" display="Enable something" /> <!-- Using a custom display name -->
      <Property name="ConfigInt" type="int" defaultvalue="120" />
      <Property name="ConfigFloat" type="float" defaultvalue="1.25" minvalue="1.0" maxvalue="2.0" /> <!-- Using a value range -->
      <Property name="ConfigString" type="string" defaultvalue="Text">
        <HelpText>More information about this setting.</HelpText>
      </Property>
      <Property name="ConfigCharacter" type="Characters" defaultvalue="Sonic" /> <!-- Using a custom list -->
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

The configschema contains groups containing properties and eventually enums containing enummembers. Groups will be translated to `[name]` in the ini if the name is not empty. Properties will translate to `Property=value` if their value is not default (except if alwaysinclude is set). Enums can be used as types by using their name in the `type` property, the manager will show a dropdown of the different possible elements.

Here is a list of element properties: (italic is compulsory)
* *`name`: the identifier used to fetch the element (groups, enums, enum members & properties.)*
* `display`: the name to show for this element in place of the `name` property (groups, enum members & properties)
* *`type`: the type of property among int, bool, float, string and enum.*
* *`defaultvalue`: the default property value.*
* `minvalue`: the minimum value for integer/float property values.
* `maxvalue`: the maximum value for integer/float property values.
* `alwaysinclude`: whether the property should be written in the ini if it's using the default value.

Here is how it could look:

![config](https://user-images.githubusercontent.com/32032763/129421998-a97be0ee-f76a-4ef8-af84-473781fd2c86.png)

## Reading the configuration

In order to read the ini file that the Mod Loader will yield, you can use the IniFile class that MainMemory wrote in [mod-manager-common](https://github.com/sonicretro/mod-loader-common).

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