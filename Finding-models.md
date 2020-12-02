This guide elaborates on different ways to find models in SA1 and SADX.

# Where are the models?
Unlike many other games that store models in special archives or as separate files, the Dreamcast version of SA1 has levels and models compiled directly into the game's code, so each of the level binaries contains the models used in the level, and `1st_read.bin` contains common object models and characters. This carried over to the ports too, and the file structure is different depending on the version of the game. In the case of the 2004 PC port, the majority of the game's levels and models are in `sonic.exe`, but some assets are also stored in DLL files in the `system` folder. If you're looking for something specific you need to know which file it is, so first let's have a look at the file structure.

### DLLs in the `system` folder
| File                               | Contents                                           |
|------------------------------------|----------------------------------------------------|
| `ADV00MODELS.DLL`                | Station Square level and NPC models                |
| `ADV01MODELS.DLL`                | Egg Carrier \(outside\) level models and objects   |
| `ADV01CMODELS.DLL`               | Egg Carrier \(inside\) level models and objects    |
| `ADV02MODELS.DLL`                | Mystic Ruins level models and objects              |
| `ADV03MODELS.DLL`                | Mystic Ruins Past level models, objects and NPCs   |
| `BOSSCHAOS0MODELS.DLL`           | Chaos 0 boss, Chaos 0 level model and some objects |
| `CHRMODELS_orig.DLL`            | Playable characters                                |
| `CHAOSTGGARDEN02MR_DAYTIME.DLL` | Mystic Ruins Garden \(Day\) level model            |
| `CHAOSTGGARDEN02MR_EVENING.DLL` | Mystic Ruins Garden \(Evening\) level model        |

Everything else is in `sonic.exe`.

## Finding models in `sonic.exe` and the DLLs - Using split data
Before you can work with the models, you need to extract ("split") them from the EXE/DLLs first. To do that, you need to use the [SA Tools](https://github.com/sonicretro/sa_tools) suite. You'll also need SAMDL (from SA Tools) or [Justin's Blender addon](https://github.com/Justin113D/BlenderSASupport/wiki#how-to-create-model-mods-for-the-sonic-adventure-games) to open or import the extracted models.

* If you're already making a mod using SA Tools' project system, you can skip steps 1-3 described below - your split data is in your project folder.

1. Download the archive and extract it to a folder, such as `D:\SATools`. 

2. Copy `sonic.exe` and the `system` folder (just the DLL files will do) to `SATools\SADXPC\data`. It should look like this:

![image](https://user-images.githubusercontent.com/23312549/100864438-54c9f000-34d9-11eb-8b07-cae58521ee4b.png)
![image](https://user-images.githubusercontent.com/23312549/100864526-732feb80-34d9-11eb-8813-fb17661d853a.png)

3. Run the batch file `splitall.bat` in `SATools\SADXPC`. This batch file extracts models from the EXE and all DLLs. If you're only interested in the EXE, run `splitsonic.bat`. There are also batch files for individual DLLs if you want to run them separately.
The split data will be in the `output` folder. Each DLL has its individual subfolder, while stuff in `sonic.exe` is spread out throughout the main folder.

![image](https://user-images.githubusercontent.com/23312549/100866359-e175ad80-34db-11eb-8763-d1909b17ccf1.png)

4. To find models in the DLLs, locate the corresponding subfolder in split data (such as `ADV00MODELS` for Station Square) and look through the subfolder with the name ending with `_OBJECTS`, `_MODELS` or `_ACTIONS`. Unfortunately there are no labels for DLL models at the moment, so you have to look through all of them. The models extracted from the EXE are labelled for the most part. To find models in the EXE, look through the remainder of the subfolders.

SA Tools and split data are works in progress. Folder structure of split data may change over time, and not all models from `sonic.exe` are included in it. If the model you're looking for isn't included in split data, you can use other ways to find it. Some of such ways are described below.


## Finding models in sonic.exe - Alternative way using the X360 prototype
The X360 prototype of SADX was leaked with debug symbols for the main executable, which allows us to reconstruct its models in split data with matching filenames from the game's source assets. If you're only interested in ripping the models rather than modifying or replacing them in the PC version, the X360 version's split is an easy alternative. To extract models from the X360 prototype, copy the file `SonicApp.exe` to `SATools\SADXX360\data` and run `SATools\SADXX360\splitx360.bat`. The models will be in the `output` folder.

![image](https://user-images.githubusercontent.com/23312549/100868430-f1db5780-34de-11eb-9c7e-1d4f26784c45.png)

* Note that the X360 split only has levels, models and animations included in `SonicApp.exe`, which is the X360 equivalent of `sonic.exe`.
* The original folder structure is not always coherent and there are Japanese or Engrish words used in folder and file names.

## Finding models in sonic.exe - Using the disassembly
This is the fastest (and easiest when you get used to it) way to find models in `sonic.exe`. To use this method, you need SA Tools, IDA Pro 7.0 or higher and the [sonic.exe disassembly](http://sf94.reimuhakurei.net/share/sonic.7z).
First, open the level where the object is located in SADXLVL2 and find the object in the editor. Click it and make note of its internal name. In the example below it's `YASI2`.

![image](https://user-images.githubusercontent.com/23312549/100869501-7bd7f000-34e0-11eb-965d-5e0b5893a485.png)

Open the disassembly, select Jump, Jump by Name (or press CTRL+L) and search for the name. Look for functions ending with `_Main` or `_Display`.

![image](https://user-images.githubusercontent.com/23312549/100869787-e2f5a480-34e0-11eb-96f9-8dbc5d8ea792.png)

Double click the function to jump to it. If you see assembly, press TAB to see pseudocode.

![image](https://user-images.githubusercontent.com/23312549/100869887-12a4ac80-34e1-11eb-9754-0c7dcdf8387c.png)

`YASI2_OBJECT` is the model we're looking for. Click the label to jump to its address.

![image](https://user-images.githubusercontent.com/23312549/100869962-2ea84e00-34e1-11eb-85c2-449f60b95a38.png)

`0x103ED2C` is the model's address in memory. You can load this model by opening `sonic.exe` with the memory address `103ED2C` in SAMDL.

* Memory address = file address + key. The key for `sonic.exe` is `0x400000`. Therefore, `103ED2C` in the disassembly is `C3ED2C` in the EXE. While `C3ED2C` is the offset in the actual file (e.g. if you open it in a HEX editor), you can use either address in SAMDL.

Luckily the object's display code is reusing another object's code and only swaps the model, so we can see it right away. However, in most cases display code looks more like this:

![image](https://user-images.githubusercontent.com/23312549/100870213-99f22000-34e1-11eb-9f95-010590df1e2b.png)

Models are drawn using a variety of draw functions, which you can identify by such labels as `DrawModel` or `ProcessModel`, `dsDrawModel`, `njDrawModel`, `njDrawObject` etc. In the example above there is a reference to an array of model pointers at `0x10C80C4`. If we go there it looks like this:

![image](https://user-images.githubusercontent.com/23312549/100870858-a9be3400-34e2-11eb-9199-ba52051fbed3.png)

There are two models in this case: one at `0x10C7FF0` and one at `0x10C8058`. We open them in SAMDL like this:

![image](https://user-images.githubusercontent.com/23312549/100871512-c1e28300-34e3-11eb-843b-b85efbc0e81d.png)

* If the label in the disassembly says `_MODEL` or the "Object" option doesn't work, try "Model (Attach)".
* If you can't find the display code or the exact location of the model isn't referenced in it, try looking in the object's main or load function.
* Not all models have a labelled structure in the disassembly. However, you can still find them by looking at their display code and tracing the pointers used by it.