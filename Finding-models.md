This guide elaborates on different ways to find models in SA1 and SADX.

## Where are the models?
Unlike many other games that store models in special archives or as separate files, Sonic Adventure has levels and models compiled directly into the game's code. This carried over to the ports too, and the file structure is different depending on the version of the game. In the 2004 PC port, the majority of levels and models are in `sonic.exe`, but some assets are also stored in DLL files in the `system` folder. If you're looking for something specific you need to know which file it is, so first let's have a look at the file structure.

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
| `CHAOSTGGARDEN02MR_NIGHT.DLL` | Mystic Ruins Garden \(Night\) level model        |

Everything else is in `sonic.exe`.

## Finding models in `sonic.exe` and the DLLs - Using split data
Before you can work with the models, you need to extract ("split") them from the EXE/DLLs first. To do that, you need to use the [SA Tools](https://github.com/sonicretro/sa_tools) suite. You'll also need SAMDL (from SA Tools) or [Justin's Blender addon](https://github.com/Justin113D/BlenderSASupport/wiki#how-to-create-model-mods-for-the-sonic-adventure-games) to open or import the extracted models.

* If you're already making a mod using SA Tools' project system, you can skip steps 1-3 described below - your split data is in your project folder.

1. Download the archive and extract it to a folder, such as `D:\SATools`. 

2. Copy `sonic.exe` and the `system` folder (just the DLL files will do) to `SATools\SADXPC\data`. It should look like this:

![image](https://user-images.githubusercontent.com/23312549/100864438-54c9f000-34d9-11eb-8b07-cae58521ee4b.png)
![image](https://user-images.githubusercontent.com/23312549/100864526-732feb80-34d9-11eb-8813-fb17661d853a.png)

3. Run the batch file `splitall.bat` in `SATools\SADXPC`. This batch file extracts models from the EXE and all DLLs. If you're only interested in the EXE, run `splitsonic.bat`. There are also batch files for individual DLLs if you want to split them separately.
The split data will be in the `output` folder. Each DLL has its individual subfolder, while the data from `sonic.exe` is spread out throughout the main folder.

![image](https://user-images.githubusercontent.com/23312549/100866359-e175ad80-34db-11eb-8763-d1909b17ccf1.png)

4. To find models in the DLLs, go to the corresponding folder in split data (such as `ADV00MODELS` for Station Square) and look through subfolders with names ending with `_OBJECTS`, `_MODELS` or `_ACTIONS`. Unfortunately there are no labels for DLL models at the moment, so you have to look through all of them. The models extracted from the EXE are labelled for the most part. To find models in the EXE, look through the remainder of the folders in split data.

SA Tools and split data are works in progress. Folder structure of split data may change over time, and not all models from `sonic.exe` are included in it. If the model you're looking for isn't included in split data, you can use other ways to find it. Some of such ways are described below.


## Finding models in sonic.exe - New split
There is a split configuration available for the PC version that extracts models from `sonic.exe` with a folder structure based on the game's source filenames (recreated using debug symbols in the leaked the X360 prototype). This configuration extracts all models and animations in the EXE and it's relatively easy to identify them in the extracted data, but you cannot use this data with the project system. 
To use this split configuration, put `sonic.exe` in `SATools\SADXPC\data` and run the file `splitnew.bat` in the `SADXPC` folder. The models and animations will be extracted to the `output` folder.

![image](https://user-images.githubusercontent.com/23312549/102715239-60aa1480-4317-11eb-8c22-8fca4739329e.png)

* Note that this split configuration only has levels, models and animations included in `sonic.exe`. Things compiled into DLLs are not included.
* The original folder structure is not always coherent and there are Japanese or Engrish words used in folder and file names.

## Finding models in sonic.exe - Using the disassembly
This is the fastest (and easiest when you get used to it) way to find models in `sonic.exe`. To use this method, you need SA Tools, IDA Pro 7.0 or higher and the [sonic.exe disassembly](http://sf94.reimuhakurei.net/share/sonic.7z).
First, open the level where the object is located in SADXLVL2 and find the object in the editor. Click it and make note of its internal name. In the example below it's `YASI2`.

![image](https://user-images.githubusercontent.com/23312549/100869501-7bd7f000-34e0-11eb-965d-5e0b5893a485.png)

Open the disassembly, select Jump, Jump by Name (or press CTRL+L) and search for the name. Look for functions ending with `_Main` or `_Display`.

![image](https://user-images.githubusercontent.com/23312549/100869787-e2f5a480-34e0-11eb-96f9-8dbc5d8ea792.png)

Double click the function to jump to it. If you see assembly, press TAB to see pseudocode.

![image](https://user-images.githubusercontent.com/23312549/100869887-12a4ac80-34e1-11eb-9754-0c7dcdf8387c.png)

If you see a label that ends with `_MODEL` or `_OBJECT`, this is it. Here, `YASI2_OBJECT` is the model we're looking for. Click the label to jump to its address.

![image](https://user-images.githubusercontent.com/23312549/100869962-2ea84e00-34e1-11eb-85c2-449f60b95a38.png)

`0x103ED2C` is the model's address in memory. You can load this model by opening `sonic.exe` with the memory address `103ED2C` in SAMDL.

* Memory address = file address + key. The key for `sonic.exe` is `0x400000`. Therefore, `103ED2C` in the disassembly is `C3ED2C` in the EXE. While `C3ED2C` is the offset in the actual file (e.g. if you open it in a HEX editor), you can use either address in SAMDL.

Luckily `YASI2`'s display code is reusing another object's code and only swaps the model, so we could see it right away. However, in most cases display code looks more like this:

![image](https://user-images.githubusercontent.com/23312549/100870213-99f22000-34e1-11eb-9f95-010590df1e2b.png)

Models are drawn using a variety of draw functions, which you can identify by such labels as `DrawModel` or `ProcessModel`, `dsDrawModel`, `njDrawModel`, `njDrawObject` etc. In the example above there is a reference to an array of model pointers at `0x10C80C4`. If we go there it looks like this:

![image](https://user-images.githubusercontent.com/23312549/100870858-a9be3400-34e2-11eb-9199-ba52051fbed3.png)

There are two models in this case: one at `0x10C7FF0` and one at `0x10C8058`. They aren't labelled but we can still open them in SAMDL like this:

![image](https://user-images.githubusercontent.com/23312549/100871512-c1e28300-34e3-11eb-843b-b85efbc0e81d.png)

* If the label in the disassembly says `_MODEL` or the "Object" option doesn't work, try "Model (Attach)".
* If you can't find the display code or the exact location of the model isn't referenced in it, try looking in the object's main or load function.
* Not all models have a labelled structure in the disassembly. However, you can still find them by looking at their display code and tracing the pointers used by it.

## Finding models in the Dreamcast version - using split data
The Dreamcast version also has split data in SA Tools. **Only version 1.005 is supported** (US with animated title screen, not European, Japanese or International). Before you can split data, you need to extract the image. You can use [GDROM Explorer](https://www.romhacking.net/utilities/1459/) for .GDI or CDI images, or [cdirip](https://github.com/jozip/cdirip), ISOBuster or UltraISO for CDI images.
To extract models from the Dreamcast version, copy `1ST_READ.BIN` and the `SONICADV` folder (just the PRS and NB files is enough) to `SA Tools\SA1\data`. It should look like this:

![image](https://user-images.githubusercontent.com/23312549/100882194-3fad8b00-34f2-11eb-9d5a-9da2edfa4fae.png)
![image](https://user-images.githubusercontent.com/23312549/100882269-57850f00-34f2-11eb-8dfa-e87ed72abee5.png)

Run `SATools\SA1\splitSA1.bat`. The data will be in the 'output' folder.

The SA1 split is a work in progress and not all models are included in it. You can scan the level binary manually using the object scanner in SA Tools to find models that aren't included in split.

## File structure in the Dreamcast version
The Dreamcast version is a little easier to look through than the PC port because each stage is compiled into a separate binary. Character models, common objects, badniks etc. are located in `1ST_READ.BIN`, key `8C010000`. Stage-specific objects use the corresponding stage binary. 
All binaries except `1ST_READ.BIN` are PRS compressed. The following stage files are used:

### Action Stages ("STG" files)
| Filename | Key     | Description     |
|----------|---------|-----------------|
| STG00    | C900000 | Hedgehog Hammer |
| STG01    | C900000 | Emerald Coast   |
| STG02    | C900000 | Windy Valley    |
| STG03    | C900000 | Twinkle Park    |
| STG04    | C900000 | Speed Highway   |
| STG05    | C900000 | Red Mountain    |
| STG06    | C900000 | Sky Deck        |
| STG07    | C900000 | Lost World      |
| STG08    | C900000 | Ice Cap         |
| STG09    | C900000 | Casinopolis     |
| STG10    | C900000 | Final Egg       |
| STG12    | C900000 | Hot Shelter     |

### Adventure Fields ("ADV" files)
| Filename | Key     | Description             |
|----------|---------|-------------------------|
| ADV00    | C900000 | Station Square          |
| ADV0100  | C920000 | Egg Carrier \(outside\) |
| ADV0130  | C920000 | Egg Carrier \(inside\)  |
| ADV02    | C900000 | Mystic Ruins            |
| ADV03    | C900000 | Mystic Ruins \(Past\)   |

### Bosses ("B" files)
| Filename   | Key     | Description   |
|------------|---------|---------------|
| B\_CHAOS0  | C900000 | Chaos 0       |
| B\_CHAOS2  | C900000 | Chaos 2       |
| B\_CHAOS4  | C900000 | Chaos 4       |
| B\_CHAOS6  | C900000 | Chaos 6       |
| B\_CHAOS7  | C900000 | Perfect Chaos |
| B\_E101    | C900000 | E\-101 Beta   |
| B\_E101\_R | C900000 | E\-101 MK II  |
| B\_EGM1    | C900000 | Egg Hornet    |
| B\_EGM2    | C900000 | Egg Walker    |
| B\_EGM3    | C900000 | Egg Viper     |
| B\_ROBO    | C900000 | ZERO          |

### Chao ("AL" files)
| Filename     | Key     | Description                |
|--------------|---------|----------------------------|
| AL\_MAIN     | C900000 | Chao body and related models    |
| AL\_RACE     | CB80000 | Chao Stadium and Chao Race |
| AL\_GARDEN00 | CB80000 | Station Square Garden      |
| AL\_GARDEN01 | CB80000 | Egg Carrier Garden         |
| AL\_GARDEN02 | CB80000 | Mystic Ruins Garden        |

### Other files
| Filename  | Key      | Description                             |
|-----------|----------|-----------------------------------------|
| ADVERTISE | 8C900000 | Title screen, Super Sonic question mark |
| MINICART  | C900000  | Twinkle Circuit                         |
| SBOARD    | C900000  | Sand Hill                               |
| SHOOTING  | C900000  | Sky Chase                               |
| EV....    | CB80000  | Cutscenes                               |
| A\_MOT    | CC00000  | Amy’s animations                        |
| B\_MOT    | CC00000  | Big's animations                        |
| E\_MOT    | CC00000  | Gamma's animations                      |
| K\_MOT    | CC00000  | Knuckles' animations                    |
| S\_MOT    | CC00000  | Sonic's animations                      |
| S\_SBMOT  | CB08000  | Snowboard animations \(Sonic\)          |

* `S_SBMOT` contains the snowboard model. Other MOT files only contain animations. Their corresponding model files are in `1ST_READ`.

## Finding models in the Dreamcast version - Using the object scanner
The object scanner is a command line program `ObjScan.exe` in SA Tools' `bin` folder. For ease of access, add this folder to your `PATH` environment variable in system settings. After doing that you will be able to launch the object scanner and other command line tools from any folder.
Using the tables above find the binary file you need to scan. Open the command line in the folder with the binary file and run the scanner as follows:

`objscan SA1 STG01.PRS C900000 all` (replace `STG01.PRS` with your binary filename and `C900000` with its corresponding key).

The scanner will create a subfolder with the same name as the binary file. Inside there will be a `levels` folder with level models, and a `basicmodels` folder with all other models.
* If you want to rip level models as separate `.sa1mdl` files, add the `-keepland` switch to the command line, or use `basicmodel` instead of `all`.
* As these models are ripped directly from binaries with no metadata, they aren't labelled. Not counting level pieces, each binary has about 100-200 models. There are about 2720-2740 non-level models in the whole game.
* The object scanner can sometimes generate false positives. Those are usually small (under 200 bytes) files that don't have any visible model data.

## Extracting models and animations from NB files
All versions of the game have two NB files: `E101R.NB`/`E101R_GC.NB` contains models and animations for the E-101 MK II boss fight, and `EROBO.NB`/`EROBO_GC.NB` contains models and animations for Amy's final fight with ZERO. These files store data in a different format and are extracted separately. To extract them, use the split tool:

`split nb EROBO_GC.NB output` (replace `output` with the desired output path).