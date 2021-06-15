# Introduction
<p align=justify>Proper character replacement in Sonic Adventure DX <b>will require some effort</b>. Being an early Dreamcast title, the game does not support skinned / weighted models, this means that characters are made of dozens of different model parts. The leg/arm/shoe parts only appear connected because the game <b>welds</b> them together every frame. This welding process is what makes character replacement difficult, and why almost every mod "cheat" by not replacing the leg/arm models, or by merging the shoes into one object (that can hence no longer bends.)</p>

<p align=justify>In this tutorial, we will learn how to do a proper character replacement in an effort to improve the quality of future mods. This will require for now <b>the need of a DLL mod</b>, this might seem impossible for you but it's actually very easy to set up. If you don't want to weld your model (please do!), you should avoid replacing the leg/arm parts, or disable welds altogether (see below).</p>

**Requirements:**
* SA TOOLS ([download](http://mm.reimuhakurei.net/SA%20Tools.7z))
* Justin113D's SA Blender Addon ([download](https://github.com/Justin113D/BlenderSASupport), [guide](https://github.com/Justin113D/BlenderSASupport/wiki#how-to-create-model-mods-for-the-sonic-adventure-games))
* A DLL Mod for welding ([[tutorial|Create-a-DLL-Mod]])

# Getting character models

SADX models are located in `CHRMODELS.DLL` (or `CHRMODELS_orig.DLL` if you have the Mod Loader), use SA TOOLS to extract them:

1. If you've never used SA TOOLS yet, extract it wherever you want.
2. In the `tools` folder, open `ProjectManager`. If you've never opened it before, please fill in the path to your game folder.
3. Either create or open a project. Creating a project will extract lots of things from the game, this might take a while.
4. Click "Open Project Folder" in Project Manager.
5. Navigate to `CHRMODELS`

Once you're in the CHRMODELS folder, you will see a bunch of folders.
* Folders named `OBJECTS` contain the main character models
* Folders named `MODELS` contain some additional character models.
* Folders named `ACTIONS` contain character animations **(and sometimes unique models!)**
* Folders named `MOTIONS` contain character face motions.

In this tutorial, we will edit Sonic, so we will need the files from `___SONIC_OBJECTS` and `___SONIC_MODELS` (and `___SONIC_ACTIONS` for Super Sonic's jumpball).

# Editing character models

I strongly recommend you edit models using Blender and the SA Addon. It allows you to open `.sa1mdl` files directly in blender and save them as such. It also makes editing faster as you don't need to extract each part into .obj and import them manually in SAMDL. Just import in the blender, edit, export back. You also loose less information with only one conversion.

## Main model

The main model is always `000.sa1mdl` in the `OBJECTS` folder.

Note that the game often has copies of several models to be used for morphing and other stuff. For example, every character has a duplicate head which you will need to replace with the head from your main model, unmodified. Click [here](http://info.sonicretro.org/SCHG:Sonic_Adventure_DX:_PC/CHRMODELS.DLL) for a list of what all the models are for.

Please follow the [addon guide](https://github.com/Justin113D/BlenderSASupport/wiki/Ripping-models#importing-a-model-or-stage) to import the model, its textures, and eventually animations.

Note that if you change any texture, you will have to edit the PVM to reflect the changes, and put it in the system folder of your mod. Once the model is done, save back as `000.sa1mdl`.

## Upgrade / additional models

Editing the main model is not enough, characters have several additional models. To know what model corresponds to what, please check [this guide on sonic retro](http://info.sonicretro.org/SCHG:Sonic_Adventure_DX:_PC/CHRMODELS.DLL).

Note that some models can be in the `ACTIONS` folder like Super Sonic's jumpball (`142.sa1mdl`).

### Sonic's Light Dash Aura

The colour of the Light Dash Aura model (54th object) is overridden in code.

If you want to edit it you need to hook the function that sets the material colour override like so:

```
void __cdecl SetLSDColor()
{
        // #FF32A852 would translate to SetMaterialAndSpriteColor(1.0f, 0.19f, 0.65f, 0.32f);
        // To get a float color (range 0-1): 32 in hexadecimal is 50, divided by 255 it gives us 0.19.
	SetMaterialAndSpriteColor_Float(alpha, red, green, blue);
}

WriteCall(reinterpret_cast<void*>(0x4A1705), SetLSDColor);
```

# Getting the models ingame

Once you've edited all the models/textures you needed to change it is time to try out your mod.

## Disabling welds

To test out your mod we need to disable welds (only if you've a welded models: generally hand, arm, leg or shoe.)

1. Create a `Codes.lst` file in your mod folder
2. open `mod.ini` and add `Codes=Codes.lst`
3. Open `Codes.lst` and choose one of the patches below
4. Open the Mod Manager and click "save" to apply the code

```
Patch "Disable Sonic Welds" Required
write8 7D0B50 0xC3

Patch "Disable Tails Welds" Required
write8 7C6D80 0xC3

Patch "Disable Knuckles Welds" Required
write8 7C94D0 0xC3

Patch "Disable Big Welds" Required
write8 7CE860 0xC3

Patch "Disable Gamma Welds" Required
write8 7CB560 0xC3
```

## Building the mod

1. In Project Manager, click `Manual Build`
2. Select the `chrmodels_orig` tab
3. Be sure all the models you've edited are marked as edited
4. If everything is alright you can either click `export INI` **OR** close the manual build and click `Auto Build` to automatically create the mod in your game folder.

Now you can run the game and see the unwelded model in game.

You should now improve your models, make sure everything is alright with or without upgrade, and polish everything before welding. Try not to modify the models after the welds are done: if the vertex order change you'll have to remake the welds.

# Welding the models together

This is where you need a DLL mod. We are going to link together every part that should appear linked.

First of all, paste this anywhere in your code, outside of a function. Replace "Sonic" by the name of another character if you're not editing Sonic.

```
void InitSonicWeldInfo_r();
Trampoline InitSonicWeldInfo_t((int)InitSonicWeldInfo, (int)InitSonicWeldInfo + 0x5, InitShadowWeldInfo);
void InitSonicWeldInfo_r() {
	((decltype(InitSonicWeldInfo_r)*)InitSonicWeldInfo_t.Target())(); // call original function

	//...
}
```

We are now hooking the function where the game sets up the weld information.

One weld info contains the base model, modelA and modelB and a list of indices
* The base model is the first model (object 0 in general)
* modelA and modelB are the two models linked together
* the list of indices contains the vertex id of modelA that should be linked to modelB, for each linked vertex (modelA, modelB, modelA, modelB...)

```
uint16_t Sonic_UpperLegIndices[] = {
	0, 2,
	1, 3,
	4, 6,
	5, 7,
};
```

In this example:
1. the vertex 0 of model A (first leg model) is connected to vertex 2 of modelB (second leg model).
2. the vertex 1 of model A (first leg model) is connected to vertex 3 of modelB (second leg model).
3. the vertex 4 of model A (first leg model) is connected to vertex 6 of modelB (second leg model).
4. the vertex 5 of model A (first leg model) is connected to vertex 7 of modelB (second leg model).

You can see the vertex indices of a model can be seen in SAMDL and in Blender if you enable the dev features.

The left upper leg weld is weld number 4 so it gives, in code:

```
SonicWeldInfo[4].BaseModel = SONIC_OBJECTS[0];
SonicWeldInfo[4].ModelA = SONIC_OBJECTS[12];
SonicWeldInfo[4].ModelB = SONIC_OBJECTS[13];
SonicWeldInfo[4].VertexPairCount = (uint8_t)(LengthOfArray(Sonic_UpperLegIndices_DC) / 2);
SonicWeldInfo[4].WeldType = 2;
SonicWeldInfo[4].anonymous_5 = 0;
SonicWeldInfo[4].VertexBuffer = 0;
SonicWeldInfo[4].VertIndexes = Sonic_UpperLegIndices_DC;
```

This links model 12 and 13 ([see model list here](http://info.sonicretro.org/SCHG:Sonic_Adventure_DX:_PC/CHRMODELS.DLL)) together, using the vertices we set in onic_UpperLegIndices_DC.

You can see example applications of welds in [this guide](github.com/X-Hax/SADXModdingGuide/tree/master/Characters/Welds), [SA1Chars](https://github.com/ItsEasyActually/SA1_Chars/blob/master/SA1_Chars/SA1_Chars.cpp#L369), [ShadowSA1](https://github.com/kellsnc/ShadowSA1/blob/master/ShadowSA1/welds.cpp) or [Female Sonic](https://github.com/kawaiikaorichan/Female_Sonic/blob/master/Female_Sonic/Fem_Sonic.cpp#L62).

If you fill a weld with zeros, it will be ignored, so you can weld your models one by one.

# Final notes

SA TOOLS exports INI files that you don't need. If you've only edited characters, you can remove all the inis except `chrmodels_orig.ini`, and remove them from your `mod.ini`.

You can ask for help on the public discord, we will gladly help you with your welds!