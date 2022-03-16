
![image](https://user-images.githubusercontent.com/50106301/158500125-40a58558-b557-40db-b13a-f705b20a3931.png)

# Introduction

Custom levels have been possible for years now, one of the very first custom stage was [Sonic RDX](http://info.sonicretro.org/Sonic_Adventure_RDX). 
Back in the day, replacing a level was a lot of work. However, thanks to Justin and other modders, the whole process is now easier and faster, although, this is still a pretty long and sometimes challenging task. 

In this tutorial, we will learn how to port a new level from scratch. Note that if you want to make custom objects for your level, you will need coding, that part will be covered in a different tutorial. However, if you simply plan to add basic objects like checkpoint, rings etc. then you won't need a DLL Mod.

# Requirement:

• SA Tools ([download](http://mm.reimuhakurei.net/SA%20Tools.7z))

• Blender ([download](https://www.blender.org/download/))

• Justin’s SA addon ([download](https://github.com/Justin113D/BlenderSASupport/archive/master.zip), [guide](https://github.com/Justin113D/BlenderSASupport/wiki/Ripping-Models))

• Patience and perseverance

# Part 1 Making your new Map

Go to the SA Tools folder then Run SAToolsHub, create a new project, then follow the guide to set up a SADX project, once it’s done, we can actually start. 

![image](https://user-images.githubusercontent.com/50106301/158489713-1d4c9169-6504-438a-beed-836a195d4d4c.png)

## Getting the map

Obviously your first step is to get the map that you want to port in the game. Most people will get it on [Model Resource](https://www.models-resource.com/) or any other link found on Google. Sometimes you may have to directly extract the map from the game that you want if you can’t find it on the internet.
I recommend using a map not too big, preferably from a game that came from the same era as PS2/ GameCube/Xbox or before. Why? Well, for two major reasons: 

- When you port a new map to SADX or SA2, the game cannot guess which textures your stage should use. Therefore, you have to manually assign each texture ID to all the meshes of your map, this is a big reason of why you should use a small map if you don’t want this task to take forever. 

- Using a modern map might be too greedy and could result to the game (or even the addon) not being able to handle it.

Besides the criteria above, you should be able to use any map you want, as long as you are able to import it in Blender. I'm claryfing that here because I know some people think porting SA2 stages is possible "just" because SA2 is using the same engine, but no, it makes the process easier and quicker, but that's all.

Note that if you plan to port a map from SA2 in SADX, you won’t have to do the textures and the collisions part.

So, you have your map, you can now import it in Blender and… let the fun start. If you never used Blender before, I can tell you this won’t be a fun task.

## Importing a map to Blender:

Start by removing the cube light and camera. Right click on “Collection” -> Delete Hierarchy.

Now go to File -> Import then selects whatever format your map is and import it.

If your map comes with an armature (sometimes they do for some reason.), you can delete it, you only need the meshes.

Small tip, press N go to “View” and increase the number on the “End” field. (Something like 100 000 is good.) You can thank me later.

![image](https://user-images.githubusercontent.com/50106301/158489778-c1441fcf-aa94-4d45-8223-3d1b9a5cd4c4.png)

Also, if you want to see the textures of your map, you need to click on the arrow on top and select “texture”
  
![image](https://user-images.githubusercontent.com/50106301/158489790-c6224ffb-de0d-44de-9672-30c0545660f7.png)

Alternately you can click directly on “Viewport Shading”   at the top right of Blender but this will cost extra performance.

![image](https://user-images.githubusercontent.com/50106301/158489801-5207ff2b-f64c-438d-be64-78ba811c754a.png)

If the map is still blank after that, then your textures aren’t loaded properly. Please note that the way the map looks in Blender will be different in-game, this includes transparency and other extra stuff.

## Scaling the map:

Each game has different size, difference perspective or whatever you want to call that. There is 99.9% of chance that the map you downloaded is either; too big or too small for SADX and so it won’t render properly in-game. Thankfully, we can fix that by manually scaling it.

Each modder has their own preference to do that, personally, I like to import Sonic Model to have a visual cue on how I should adjust the size of the map. If you have the game files extracted (you do if you did a new project with Tool Hub). You can do File -> Import -> Sonic Adv Mdl. Then import Sonic character from your Project folder. (It should be located at “figure/sonic/models”). Once it’s done, you will be able to see what adjustments your map need. Select all the meshes from your map (make sure to not select Sonic if you imported him) then press S, this will enable the scale feature from Blender. You can now adjust the size of the map with your mouse. 
 
![image](https://user-images.githubusercontent.com/50106301/158489855-4895d9dd-f758-4fad-9b8f-2cbb985bbc80.png)

> Example of a map being scaled with Sonic model 

(Note: you can hold CTRL during the process to get a more precise size.)

Once you reach an acceptable size, you can stop. Delete the Sonic model, then press Ctrl + A and select “All transforms”. This will make Blender applies all the change that you just did. Please remember this manip, we will do it a lot in this tutorial.

## Setting Collisions:

This is the most important step followed by textures, you don’t want Sonic to not be able to stand on the map, so you will need to add collisions, but how do you do that? It’s not really hard, but this task can become incredibly annoying and long depending on the map form. Anyway, first you have to make sure that your map is split into different meshes, if the whole map is only one giant mesh, this won’t work. So first of all, select that one mesh, then press tab to swap to “Edit Mode”. Next, press A to select the whole mesh then press P -> By material. This will split the whole map into different meshes. Re press tab to go back to Object Mode. You can now apply all transform again. 

Now to actually set up collision, select a mesh that need a collision (the ground for example) then go in “Object Properties.”  ![image](https://user-images.githubusercontent.com/50106301/158490191-24c89814-24a1-487f-b6fc-cd8e537042da.png)
Then check “Is Collision” and “Is Visible”. 
 
![image](https://user-images.githubusercontent.com/50106301/158490271-abb8cc8a-1cb9-4a1b-bcc1-028e54735cff.png)

Congrats, you made a collision. Now you can repeat that for every mesh that will need it, this is why this step can take forever. 

Checking “Is Collision” will simply create a collision similar to how the mesh look, that said, pay attention to the form of the meshes when you do this, simply because the game might not like that you create a collision with some of them. (Depending on their form, I guess the more complex ones?) and it can result to either, the collision not working properly, or worst scenario, a game crash. If you have a lot of meshes, it can be interesting to start by just adding collisions to the floor, see if the game handle that, and if it does, continues and adds the rest. Trust me, having to debug a crash when you have all your collisions set is incredibly annoying, so be careful with that. Good luck, this part can be annoying, but I hope for you that it won’t.

## Making a Texture Pack:

Great we have our collisions, now the next step is to make the textures of our map working for both the game, and Blender. This part is really important if you want to make your map working in-game so please read carefully. 
Let’s start. You need to make a new Texture Pack. Open Texture Editor from SA Tools, select File -> New -> PVMX. 
 
![image](https://user-images.githubusercontent.com/50106301/158490452-223db47c-afec-4c81-8573-927e6ec35cb8.png)

Now, click on “Add...” and, as you guessed, you can now import all your textures.
You can change the Global Index to some larger number if needed. (See ["Texture caching and Global Indices" here](https://github.com/X-Hax/SADXModdingGuide/wiki/Texture-Pack-Replacement#texture-caching-and-global-indices)). Great, your texture pack is ready. Go to “File” -> “Export Texture Packs” and give it a name. This will create a folder will all the textures inside. Now you can also save your textures as a PVMX, this file will be used by the game to load the textures, so don’t lose it.

## Setting Textures to your map:

First of all, before we make Blender load your textures, you will need to add the Texlist pointer from the level you are replacing so the game will be able to apply the textures to your stage properly. Each level has an unique textlist pointer that you can get by opening the stage you want to replace in SALVL.

Go back to SA Tool Hub, open the project that you created at the start of the tutorial, then open SALVL. 

![image](https://user-images.githubusercontent.com/50106301/158596545-ee7fd5bf-7b2e-4633-89ca-df90c6c8237a.png)

Once SALVL is open, select the level you are replacing, in this tutorial I will use Emerald Coast act 1.
Next, go to "Tools" -> "Edit Level Info..."

![image](https://user-images.githubusercontent.com/50106301/158594954-014dbaa4-0a06-48aa-95e3-8f3f894cfb1a.png)

Look for "Texture List", copy the address, then go back to Blender.

Now we can go to “Scene properties” ![image](https://user-images.githubusercontent.com/50106301/158593657-de1e51d4-c147-4495-8c65-cf0834d6648e.png) then “SA file info” -> “Landtable data”. Click on the arrow to see the whole content. From here, you can edit the field “TexListPtr” and paste the Texlist pointer that I just mentioned. 
 
![image](https://user-images.githubusercontent.com/50106301/158595587-22cfb14a-1277-4ceb-b51e-25a6f55c6f97.png)

> Example if you replace Emerald Coast

Adding the textlist pointer is important because otherwise the geometry won’t show up in-game.

We will now make Blender load the textures that you just exported; click on “Texture list”, then click on the arrow pointing at the bottom   -> “Import SA TexFile”. Browse your files and go to the folder that you exported earlier with Texture Editor (the one that has all the textures) select the txt file and here we go, you should see something like this:

![image](https://user-images.githubusercontent.com/50106301/158490505-8330c492-5ab2-4dd8-b2e3-b980c3969c0b.png)

Notice the “Tex-file name” field, you need to put the name of your texture pack that you created with Texture Editor earlier. The name MUST matches your texture pack name, this is really important since this is where the game will take the information to know which PVM it needs to load, if the name doesn’t match, the textures won’t be loaded and the game will crash. Note that both actions that we just did can be done from SALVL too.

## Assigning new texture ID

From now on, you can click on “Update Material” from this tab  ![image](https://user-images.githubusercontent.com/50106301/158490530-a16a2d2c-fd8f-4b3d-b135-af5469f0ab74.png) so Blender will assign all the textures to their corresponding ID. 
The fun part like I said earlier is Blender doesn’t know which texture ID it should use yet, so it defaults all of them with the ID 0, therefore, all the meshes will use the ID 0 which is the first texture of your texture pack.

But then, how do we fix that?

This is where the fun start, and by fun, I mean that you will most likely understand what the word “pain” means. You need to manually assign the correct texture ID to each mesh, this is the biggest reason of why you shouldn’t use a big map, at least until we find a way to somehow automate that process. 

Anyway, let’s do it. Select the first mesh of your map, then go to “Material Properties” ![image](https://user-images.githubusercontent.com/50106301/158490575-9edc6c65-c62f-4d72-b137-2938958ade0d.png) look for “SA Material Properties”, notice the “Texture ID”, that’s the part that we are interested for. You will now need to assign the correct ID. Blender should show you the name of the texture that it needs. For example, let’s say the name of the texture is “material0137”, then you can check in Texture Editor to see which ID matches this name. 

![image](https://user-images.githubusercontent.com/50106301/158490589-6d40a2a6-8a1c-4a47-a5de-563c32605db0.png)

If the mesh has multiple materials, you will have to set the id for all of them. Repeat the whole process for every mesh. During this task, you can check if your textures are assigned properly by simply clicking on “Update Materials” from this tab  .

## Exporting your Map:

Congratulation you made it really far, this is the final step for the Blender part. Make sure you are in object Mode, then press A to select everything, Ctrl + A -> Apply all Transform.
Then right click -> “Set Origin” -> “Origin to Geometry”. 
Before we export, I recommend that you turn on the console to have the log in real time in case the export fail. To do that go to the Window menu and select “Toggle system Console”. Now you are ready to export: File -> Export -> SA Formats -> SA1 Level. Check the case “Console Output” so you can see the log in real time, then click on “SA1 level”. 

Patience, the process can take between 5 seconds and 10 minutes depending on the size of the map and other factors. Note that if it takes more, you most likely did something wrong somewhere. If it freezes on a specific mesh and never unlock itself, then something is wrong with it, it could be the collision that you set. With that said, the Blender part is done.

# Part 2 Building your Mod

Congratulation, you have a map ready (also called LandTable by the game which is the geometry if you don't know.) At this point, I bet you would like to see your level in-game (well, if you haven’t tried already). Let’s just do that.

Open your project folder (the one you created with Tool hub at the beginning of this tutorial), look for the level folder you are replacing. In this tutorial I'm replacing Emerald Coast Act 1, so I'll use the folder "stg01_beach". From here, you can see multiple files, look for the ones starting with "landtableXXX". Each Landtable in the folder matches a specific act from the level. For EC case, "landtable0100.c.sa1lvl" is the first act of Emerald Coast, so this is the one I will replace.

The main idea is to rename your map by the same name of the one you are replacing, then replace the file in your project folder.
 
![image](https://user-images.githubusercontent.com/50106301/158597948-9fd9924b-d806-4e6c-96c0-8b1e31209abd.png)

Now you can open SA Tools Hub, then click on “Build Option” (the icon with a hammer.)

![image](https://user-images.githubusercontent.com/50106301/158490640-106899c7-56d1-48f3-98a3-320484387417.png)
 
A new window will open, this one allows you to select the data from your project that you want to build with your mod. 

![image](https://i.imgur.com/JxJkTtE.png)
 
Once you checked what you need, click on “Automatic” this will make SA Tools Hub automatically detect what files got edited and build them to make your mod.
You’re almost done, now you can go to your SADX mods folder (where the game is installed) then look for your mod. (It should have your project name). If you open it, it should look like this:
 
![image](https://user-images.githubusercontent.com/50106301/158598619-e10832d2-8a10-4edc-a7ed-07e74a4122ec.png)

Finally, you need to add your texture pack that you created earlier, go to the system folder of your mod, put your PVMX there (replace if it already exists.) then you’re done.

You can now start the Mod Manager, check your mod and test it. If you want to save time with your tests, go to the Debug tab of the Mod Manager, check “Level:” select the level you replaced, then click on “Play” this will boot the game directly on the stage, if you crash instantly, then you know you did something wrong.

![image](https://i.imgur.com/CwmCedA.png)

Don’t forget that pretty much any other mod that edits the same level than you will overwrite your changes such as DC Conversion, so make sure to disable the level you are replacing in the mod settings. 

![image](https://user-images.githubusercontent.com/50106301/158600387-1d78cbba-8ec3-4bf1-8379-bd2275b2da55.png)
 
You can also change the start position in your mod folder, you will find a "figure" folder with an ini file that contains the start position for every character and level.

See you in a next tutorial for SET Object and other tweaks to improve / complete your level.
