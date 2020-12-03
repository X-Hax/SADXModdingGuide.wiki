This tutorial covers the creation of custom objects, you will need a [[DLL mod|Create-a-DLL-Mod]] to achieve this.

**Table of contents:**
1. [Loading or replacing an object definition](#loading-or-replacing-an-object-definition)
2. [Creating the object definition](#creating-the-object-definition)
    1. [General information](#general-information)
    2. [The Main Function](#the-main-function)
    3. [The Display Function](#the-display-function)
        1. [Drawing an object](#drawing-an-object)
        2. [Textures](#textures)
        3. [Object](#object)
    4. [The Init Function](#the-init-function)
        1. [Shape collisions](#shape-collisions)
        2. [Dynamic collisions](#dynamic-collisions)

# Loading or replacing an object definition
SADX (and SA2) use `.SET` files to store position, rotation and parameters of level objects. Each entry of a set file contains an index, a position, a rotation, and 3 parameters (and a clip level for SADX). To edit SET files, you can either use SADXLVL2 in [SA Tools](http://mm.reimuhakurei.net/SA%20Tools.7z) or [Set Adventure](https://github.com/TurtleMan64/SetAdventure).

```
struct SETEntry
{
	int16_t ObjectType; // (contains the ClipLevel with some bit cheating)
	Rotation3 Rotation;
	NJS_VECTOR Position;
	NJS_VECTOR Properties;
};
```

When the game reads the set file, it picks the object from the level's ObjectList at the set object index. The ObjectList is a list in the game's code that contains the object function, its clip distance and some other things. Editing object lists requires code if you want to add custom objects, if you just want to port existing SADX objects to other levels, you can do that with [SA Tools](http://mm.reimuhakurei.net/SA%20Tools.7z) by editing ObjectList and ObjectTextures config files.

```
struct ObjectListEntry
{
	LoadObj Flags; // This is the amount of data that is going to be allocated, use LoadObj_Data1 for now.
	char ObjectListIndex; // The list in which to add the object. There are 8 lists, 0 is system stuff, 1 is character stuff, 2 is usually common objects, 3 is usually level objects, 4 is usually enemy objects, 5 is usually effect objects, 7 is child objects...
	short UseDistance; // If 0, the default distance will be used, if 1 Distance will be used, if 2 it will load instantly only once.
	float Distance; // Distance, but squared
	int field_8; // Unknown
	ObjectFuncPtr LoadSub; // The function it is going to call to initialize the object
	const char *Name; // Probably for debug, unused
};

struct ObjectList
{
	int Count;
	ObjectListEntry *List;
};
```

So in order to load a custom object, we need to modify the object function in the object list. For example if we want to replace rings (index 0) in EmeraldCoast by a custom object, we would do `ObjLists[LevelIDs_EmeraldCoast * 8 /* + ACT */]->List[0 /* ID */].LoadSub = CustomFunction;` (there are 8 acts per level so we need to multiply by 8.) If we do this, the game will run our function for every object 0, which is _ring_ in Emerald Coast.

We can also edit the ObjectList entirely:

```
ObjectListEntry CustomObjectList_Entries[] = {
	{ LoadObj_Data1, 2, 1, 1600000, 0, CustomFunction, "RING"},
	{ LoadObj_Data1, 2, 1, 1600000, 0, Spring_Main, "SPRING"},
	{ ... }
}

ObjectList CustomObjectList = { arraylengthandptr(CustomObjectList_Entries) };

ObjLists[LevelIDs_EmeraldCoast * 8 /* + ACT */] = CustomObjectList;
```

Or we can load a custom object ourselves by doing:
`LoadObject(LoadObj_Data1, 3, CustomFunction);`

# Creating the object definition
## General information
Once an object is loaded, an ObjectMaster is created, it contains the data of the object.

```
struct ObjectMaster
{
	ObjectMaster *Next;		// Reserved, next object in the list
	ObjectMaster *Previous;		// Reserved, previous object in the list
	ObjectMaster *Parent;		// Reserved, parent object (if loaded with LoadChildObject)
	ObjectMaster *Child;		// Reserved, child object (if a child was loaded with LoadChildObject)
	ObjectFuncPtr MainSub;		// The function that gets called every unpaused frame
	ObjectFuncPtr DisplaySub;	// The function that gets called every paused frame
	ObjectFuncPtr DeleteSub;	// The function that gets called when the object is automatically/manually deleted
	SETDataUnion SETData;		// Reserved, contains the data from the set file
	EntityData1 *Data1;		// Reserved, necessary for SET objects: contains position, rotation, scale, collision data
	void *Data2;			// Reserved, loaded with LoadObj_Data2
	void *UnknownA_ptr;		// Reserved, loaded with LoadObj_UnknownA
	void *UnknownB_ptr;		// Reserved, laoded with LoadObj_UnknownB
	int field_30;			// Reserved, unique identifier
};
```

The MainSub will be the function you set in the ObjectList / in the LoadObject function, if you change it, it will call the new one instead every other frame. 

Object functions (MainSub, DisplaySub and DeleteSub) have for argument their ObjectMaster, it is unique to every object. In other words, the function is going to get called by every object, but the data it contains will be different.

```
void __cdecl CustomObject_Delete(ObjectMaster* obj) {
	// Remove stuff that the game doesn't automatically
	// (ie. only needed if you allocate stuff manually: new/delete operators, malloc/free, etc.)
}

void __cdecl CustomObject_Display(ObjectMaster* obj) {
	if (!MissedFrames) {
		// Handle display
	}
}

void __cdecl CustomObject_Main(ObjectMaster* obj) {
	obj->DisplaySub(obj); // Call the display function since it's only called automatically on PAUSED frames
}

void __cdecl CustomObject_Init(ObjectMaster* obj) {
	// Do init stuff

	obj->MainSub = CustomObject_Main;
	obj->DisplaySub = CustomObject_Display;
	obj->DeleteSub = CustomObject_Delete;
}
```

If your object is a SET object, it will automatically have an `EntityData1`, with some informations already filled with its SET data. If your object was loaded manually with the LoadObj_Data1 flag, it will have an empty Data1.

```
struct EntityData1
{
	char Action;
	char NextAction;
	char Unknown;
	char Index;
	short Status;
	short InvulnerableTime;
	char CharIndex;
	char CharID;
	short field_A;
	NJS_OBJECT* Object;
	Loop* LoopData;
	Rotation3 Rotation;		// Contains the SET rotation
	NJS_VECTOR Position;		// Contains the SET position
	NJS_VECTOR Scale;		// Contains the SET parameters
	CollisionInfo* CollisionInfo;	// Reserved, collision data allocation
	void *field_3C;			// Reserved, unknown data allocation
};
```

You can edit all the variables as you want, except the reserved ones.

## The Main Function
The Main function should contain the code that affects the object state. For example if you make your object move up every frame, this code should be put in the main function. This is done because there is no need to update the object state if the game is paused.

```
void __cdecl CustomObject_Main(ObjectMaster* obj) {
	EntityData1* data = obj->Data1;

	data->Position.y += 1; // Move 1 unit up every frame

	obj->DisplaySub(obj);
}
```

If your object was loaded from the set file, it won't handle the removal itself. If the object is far away, it should be deleted. SADX provides a function for that: `ClipSetObject`, it the object is far away, it will call `DeleteObject_(obj);` and return true.

Here is a standard Main function for a set object:

```
void __cdecl CustomObject_Main(ObjectMaster* obj) {
	if (!ClipSetObject(obj)) {
		EntityData1* data = obj->Data1;

		obj->DisplaySub(obj);
	}
}
```

List of useful functions:
* `IsPlayerInsideSphere(vector, radius);` // Returns `player id + 1` if it's within the sphere boundaries
* `ClipSetObject(obj)` // Deletes the object if it's too far away (only set objects!)

## The Display Function
### Drawing an object
This should contain the drawing code of the object (the only thing that happens when you pause the game).

Here is a standard drawing function:

```
void __cdecl CustomObject_Display(ObjectMaster* obj) {
	// Only draw if the frame is not skipped for performance
	if (!MissedFrames) { 
		EntityData1* data = obj->Data1;

		njSetTexture(texlist);
		njPushMatrix(0); // Pushes a camera matrix (0 is a matrix at the camera position)
		njTranslateV(0, &data->Position); // Translates (move) the object to the object position (on the current matrix)
		njRotateXYZ(0, data->Rotation.x, data->Rotation.y, data->Rotation.z); // Rotates (on the current matrix)
		DrawObject(model);
		njPopMatrix(1); // Pop (remove) one matrix (because we only pushed one)
	}
}
```

Matrices are used to display things in 3D space easily. The advantage of those is that if you translate, then rotate, the next translation will be in the local direction. So if you translate up after `njRotateXYZ` and that your rotation is facing down, then the object will go down, not up.

List of useful functions:
* `njSetTexture(texlist);` // Set the list of texture it is going to use
* `njPushMatrixEx();` // Pushes a camera matrix
* `njPushMatrix(type);` // 0 is a camera matrix, `_nj_unit_matrix_` is a unit matrix (we will cover that much later)
* `njTranslateEx(vector)` // Translates a vector to the current matrix
* `njTranslateV(matrix, vector)` // Translates a vector to a matrix (0 is current matrix)
* `njTranslate(matrix, x, y, z);` // Translates individual floats to a matrix (0 is current matrix)
* `njRotateXYZ(matrix, x, y, z)` // Rotates Z, then X, then Y to a matrix (0 is current matrix)
* `njRotateZYX(matrix, x, y, z)` // Rotates X, then Y, then Z to a matrix (0 is current matrix)
* `njScale(matrix, x, y, z)` // Scales individual floats to a matrix (0 is current matrix)
* `njScaleV(matrix, vector)` // Scales a vector to a matrix (0 is current matrix)
* `DrawObject` // Draws a basic object
* `njPopMatrix(count)` // Pops a number of matrices
* `njPopMatrixEx()` // Pops one matrix

Matrices are stacked, so if you don't pop the matrix after pushing it, the next matrix will be based on the previous one and it will break the rendering of everything the draws after the object. If you push a new matrix inside a matrix, any changes made to it before popping it will not affect the first matrix. This for example will draw the same object twice, one 5 units up, one 5 units down:

```
njPushMatrixEx();
njTranslateEx(&data->Position);
njRotateXYZ(0, data->Rotation.x, data->Rotation.y, data->Rotation.z);

njPushMatrixEx();
njTranslate(0, 0, 5.0f, 0);
DrawObject(model);
njPopMatrixEx();

njPushMatrixEx();
njTranslate(0, 0, -5.0f, 0);
DrawObject(model);

njPopMatrix(2);
```

### Textures

The texlist is the texture information that the object is going to use. If your object uses the object textures of Emerald Coast, use `OBJ_BEACH_TEXLIST`. The textures the model will use are set in the model's data, you have to set them in SAMDL.

If you are using a custom texture (a pvm/pvmx/prs file in your mod's system folder) you should create your own texture list. If you don't know how to import custom textures, follow this [[guide|Texture-Pack-Replacement]].

```
NJS_TEXNAME CustomTexnames[TEXTURECOUNT];
NJS_TEXLIST CustomTexlist = { arrayptrandlength(CustomTexnames) };
```

Then you should either:
* add this texlist to the level's texture list: `TexLists_Obj[LevelIDs_EmeraldCoast][index] = CustomTexlist;`
* load the pvm manually with `LoadPVM("name", CustomTexlist);`

Finally, you can use `njSetTexture(&CustomTexlist);`

### Object

This is the object that is going to be drawn. You can generate an NJS_OBJECT with SAMDL from [SA Tools](http://mm.reimuhakurei.net/SA%20Tools.7z) and use it with `DrawObject(&CustomObject);`.

If you don't have an object right now, you can draw an object from the game like `DrawObject(&Sphere_Model);`

## The Init Function
### Shape collisions
Shape collision is the most basic collision system of sadx, it does some simple 3D maths to check if the player is within a specific shape. An object can have several shape collisions. Shape collision also come with specific flags that can make them solid, damaging, pickable, etc.

The structure for creating a collision is:

```
struct CollisionData
{
	char field_0; // An ID used to differentiate collisions if there are several
	char field_1; // The Collision Shape
	char field_2; // The solid flag
	char field_3; // The special flags
	int field_4; // Some other flags
	NJS_VECTOR origin; // Position offset from EntityData1->Position
	NJS_VECTOR scale; // Shape parameters, modify according to the shape you chose
	int field_20; // unknown
	Rotation3 rotation; // offset rotation local to EntityData1->Rotation
};
```

Here is the list of collision shapes, along with the parameter used:

```
enum CollisionShapes {
	CollisionShape_Sphere,		// sx
	CollisionShape_Cylinder,	// sx, sy, sx
	CollisionShape_Cylinder2,	// sx, sy, sx
	CollisionShape_Cube,		// sx, sy, sz
	CollisionShape_Cube2,		// sx, sy, sz
	CollisionShape_Capsule,		// idk
	CollisionShape_RCylinder	// sx, sy, sx a cylinder with rounded ends, can be rotated, can't be walked on.
};
```

Here is the list of solid flags:
* 0x77 solid
* 0xF0 not solid

Here is the list of special flags:
* 0x0 nothing
* 0x2F damaging

List of useful functions:
* `CollisionInit(object, collisiondata, count, list);` // there is 8 lists: 2 and 3 are target collisions (gamma, sonic homing attack), 4 is normal, the rest is unknown
* `AddToCollisionList(data1);` // runs the collision for the current object
* `GetCollidingEntityA(data1);` // returns the colliding player EntityData1
* `GetCollidingEntityB(data1);` // returns a colliding object EntityData1
* `SetCollisionInfoRadius(data1->CollisionInfo, radius);` // if the collision is very large, increase this

Example of collision:

```
CollisionData CustomObject_Col[] = {
	{ 0, CollisionShape_Cube, 0x77, 0x2F, 0,{ 0, 40, 0 },{ 100, 120, 30 }, 0, 0 },
	{ ... }
};

void __cdecl CustomObject_Init(ObjectMaster* obj) {
	Collision_Init(obj, arrayptrandlength(CustomObject), 4);

	...
};

void __cdecl CustomObject_Main(ObjectMaster* obj) {
	EntityData1* data = obj->Data1;

	...

	AddToCollisionList(data); // Add the collision for the current frame

	...
};
```

Note: when you initialize a collision, it is put in `data1->CollisionInfo`. You can modify the object collision by going into `data1->CollisionInfo->CollisionArray[index]`.

### Dynamic collisions
These are collisions made out of models, it uses the same system as the level collision but in a different list.

Dynamic collisions use a list of NJS_OBJECTs, to get an empty object from this list do: `NJS_OBJECT* object = ObjectArray_GetFreeObject();`.
Your dyncol is going to use the information on that NJS_OBJECT to work.

* object->pos = position
* object->rot = rotation
* object->scl = scale
* object->basicdxmodel = the collision model in BASIC format.

Once your dyncol object is set up, you need to save it somewhere in your game object for example in `obj->Data1->Object` so that we can either update it or remove it later.

Final step is initializing the dynamic collision:
`DynamicCOL_Add(colflag, entity, object);`

1. colflag = the surface flag that your object will have, you most likely want to use `ColFlags_Solid`. You can combine colflags using `|`. For example if you want a collision to be solid and hurting the player, put `(ColFlags)(ColFlags_Solid | ColFlags_Hurt)`
2. entity = the pointer to the ObjectMaster entity (or "task")
3. object = the dyncol object

You can the list of ColFlags by looking for the enum in the Mod Loader headers.

Finally, you will need to release the collision when your game object is deleted otherwise the game will likely crash. It can be done by adding `DynamicCOL_Remove(GameObjectPtr, DyncolObjectPtr);` in the delete sub of your game object.

Code example of dyncols: [DynamicCollision.cpp](https://github.com/kellsnc/sadx-modding-guide/blob/master/Object%20Editing/DynamicCollision.cpp), [MovingDynamicCollision.cpp](https://github.com/kellsnc/sadx-modding-guide/blob/master/Object%20Editing/MovingDynamicCollision.cpp).