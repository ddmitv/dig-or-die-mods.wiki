
# Unofficial Dig Or Die API documentation

This documentation consists of a descriptions of the game's internal logic.
If you don't want to waste your time looking at decompiled code and thinking about it for hours, you are welcome.

It is, however, way be used as a more detailed wiki than the standard game's one.

> [!IMPORTANT]
> The documentation is incomplete and I don't think it will ever be.
> 
> The classes listed here are **NOT** only contains specified methods.
>
> For more information, look at the game's decompiled code, don't only rely on the description provided here, it is incomplete and may skip aspects that are important to you.

- [Unofficial Dig Or Die API documentation](#unofficial-dig-or-die-api-documentation)
  - [`CItemCell`](#citemcell)
    - [`Init`](#init)
  - [`CBulletDesc`](#cbulletdesc)
    - [Constructor](#constructor)
    - [`m_isPhysical`](#m_isphysical)
  - [`SWorldDll`](#sworlddll)
    - [`DllGetSaveOffset`](#dllgetsaveoffset)
    - [`ResetDll`](#resetdll)
  - [`CInventory`](#cinventory)
    - [`AddToInventory`](#addtoinventory)
    - [`InventorySorting`](#inventorysorting)
  - [`GBullets`](#gbullets)
    - [`CBulletDesc` texture information](#cbulletdesc-texture-information)
  - [`SNetworkCommands`](#snetworkcommands)
    - [`ProcessCommand`](#processcommand)
  - [`CUnit`](#cunit)
    - [`GetRand`](#getrand)
    - [`Push`](#push)
    - [`Update`](#update)
  - [`CUnit.CDesc`](#cunitcdesc)
    - [Fields](#fields)
  - [`SLoc`](#sloc)
    - [`GetText`](#gettext)
    - [`LoadLanguage`](#loadlanguage)
  - [`SLoc.CSentence`](#sloccsentence)
    - [Constructors](#constructors)
    - [`GetText`](#gettext-1)
  - [`SScreenHudChat`](#sscreenhudchat)
    - [`OnInit`](#oninit)
  - [`CItem_MachineAutoBuilder`](#citem_machineautobuilder)
    - [`GetRecipes`](#getrecipes)
  - [`SDataLua`](#sdatalua)
    - [`GetDescList`](#getdesclist)
    - [`GetDesc`](#getdesc)
    - [`ClearAllDescs`](#clearalldescs)
    - [`RegisterDesc`](#registerdesc)
    - [`GetLuaPath`](#getluapath)
    - [`IsUserTable`](#isusertable)
    - [`OnInit`](#oninit-1)
  - [`SDataLua.CDesc_ListOf1Type`](#sdataluacdesc_listof1type)
    - [`Add`](#add)
    - [`Clear`](#clear)
  - [`SMisc`](#smisc)
    - [`GetRandomCorrected`](#getrandomcorrected)
    - [`GetIterators`](#getiterators)
  - [`CUnitMonster`](#cunitmonster)
    - [`UpdateTarget`](#updatetarget)
  - [`CLifeConditions`](#clifeconditions)
    - [`CheckConditionsForPlant`](#checkconditionsforplant)
  - [`CSurface`](#csurface)
    - [Constructor](#constructor-1)
    - [`SpTop`](#sptop)
    - [`InitSprites`](#initsprites)
  - [`SUnits`](#sunits)
    - [`OnUpdateSimu`](#onupdatesimu)
  - [Network Messages IDs](#network-messages-ids)
  - [Items IDs](#items-ids)
  - [`CMode`](#cmode)
    - [Fields](#fields-1)
      - [`m_gridSize`](#m_gridsize)
      - [`m_name`](#m_name)
      - [`m_modParent`](#m_modparent)
      - [`m_isMulti`](#m_ismulti)
      - [`m_spriteClockYOffset`](#m_spriteclockyoffset)
      - [`m_noPeacefulMode`](#m_nopeacefulmode)
    - [Methods](#methods)
      - [`GenerateGround`](#generateground)
      - [`OnNewGame`](#onnewgame)
      - [`CreateInitialPlayerItems`](#createinitialplayeritems)
      - [`OnPresimulationFinished`](#onpresimulationfinished)
      - [`GetMonstersList`](#getmonsterslist)
      - [`OnJoinGame`](#onjoingame)
      - [`OnClientJoinGame`](#onclientjoingame)
      - [`OnStartGame_FinalStep`](#onstartgame_finalstep)
      - [`OnLoadData`](#onloaddata)
      - [`Update`](#update-1)
      - [`OnMonsterHit`](#onmonsterhit)
      - [`GetOrganicRect`](#getorganicrect)
      - [`GetGenerationWater_DtDuration`](#getgenerationwater_dtduration)
      - [`GetGenerationWater_WaterPartMult`](#getgenerationwater_waterpartmult)
      - [`GetNightSpawnMultiplier`](#getnightspawnmultiplier)
      - [`OnEndOfNight`](#onendofnight)
    - [Protected Methods](#protected-methods)
      - [`GetContent`](#getcontent)
      - [`GenerateHeightLine`](#generateheightline)
      - [`CreateVeinsDown`](#createveinsdown)
      - [`CreateVeinDown`](#createveindown)
      - [`CreateVeins_Garantee`](#createveins_garantee)
      - [`CreateVeins`](#createveins)
      - [`CreateVeins`](#createveins-1)
      - [`CreateCircle`](#createcircle)
  - [`SScreen`](#sscreen)
    - [Fields](#fields-2)
      - [`m_screenModal`](#m_screenmodal)
      - [`m_screens`](#m_screens)
      - [`m_guiRoot`](#m_guiroot)
      - [`m_alpha`](#m_alpha)
      - [`m_name`](#m_name-1)
      - [`m_isActive`](#m_isactive)
      - [`m_isModal`](#m_ismodal)
      - [`m_alphaLockEndTime`](#m_alphalockendtime)
      - [`m_activationFrame`](#m_activationframe)
    - [Methods](#methods-1)
      - [`ReactivateAll`](#reactivateall)
      - [`InitScreens`](#initscreens)
      - [`OnUpdateAll`](#onupdateall)
      - [`GetAlpha`](#getalpha)
      - [`GetColorAlphaModified`](#getcoloralphamodified)
      - [`GetName`](#getname)
      - [`IsActive`](#isactive)
      - [`IsInputLocked`](#isinputlocked)
      - [`OnInit_Base`](#oninit_base)
      - [`Activate`](#activate)
      - [`Deactivate`](#deactivate)
      - [`OnInit`](#oninit-2)
      - [`OnActivate`](#onactivate)
      - [`OnDeactivate`](#ondeactivate)
      - [`OnUpdate`](#onupdate)
      - [`OnPostUpdate`](#onpostupdate)
      - [`Start`](#start)

## `CItemCell`

### `Init`

When `this.m_anchor == CItemCell.Anchor.Everywhere_Small`,
a sprite for the case when the object is not attached to anything, is created with `this.m_tile.m_tileIndex.x + 1` (other arguments are passed unchanged).

## `CBulletDesc`

### Constructor

The constructor accepts `spriteTextureName` and `spriteName`, and then creates sprite.

This internally uses the `UnityEngine.Resources.LoadAll` to load all sprites from $`Textures/{spriteTextureName}`.
Each loaded sprite has it's name, which must match with the `spriteName`.

So, you need to patch the `UnityEngine.Resources.LoadAll` (with parameters of types `string` and `Type`)
and return the array of `Sprite`s if `path` is equals to $`Textures/{spriteTextureName}` with each name equal to their `spriteName`.

> [!NOTE]
> You can use `Sprite.Create` to create new sprite with your custom texture.
> The provided sprite's `rect` is starts from the **left bottom** of the provided texture.
> Also, the `pivot` is scaled by `rect`'s `width` and `height` correspondingly, so if you have absolute `pivot` you need to divide it by `rect`'s `width` and `height` to get **relative**.
> The `pixelsPerUnit` and `extrude` are equal to their default values: `100f` and `0`.
> The game uses the `SpriteMeshType.FullRect` in `meshType`, so you might choose to the standard option.
> Other parameters should be defaulted.

### `m_isPhysical`

Not used anywhere in the game, possible scrapped prototype.

## `SWorldDll`

The liquid physics, force processing, electricity processing and lighting processing are happening inside `DigOrDie.dll`.

This file is located in `<Dig or Die root>\DigOrDie_Data\Plugins\DigOrDie.dll`
and compiled and linked with Microsoft Visual C/C++ (2017, v15.9) (Information is obtained with `Detect It Easy`).

If you want to change the behavior related to the things listed above, you're out of luck.
Or you need to modify `DigOrDie.dll` (which is directly the x86 machine code), or patch the wrappers around the `DigOrDie.dll` functions.

The `DigOrDie.dll` exports the following functions:
- `DllSetCallbacks` (accepts a callback for displaying debug information and a callback for calculating electricity production for specific cell)
- `DllInit`
- `DllResetSimu`
- `DllClose`
- `DllGetSaveOffset`
- `GetBestSpawnPoint`
- `DllProcessElectricity`
- `DllProcessForces`
- `DllProcessLightingSquare`
- `DllProcessWaterMT`

### `DllGetSaveOffset`

```csharp
[DllImport("DigOrDie")]
private static extern int DllGetSaveOffset(int build, int x);
```

Computes a pseudo-random value between [0, 10] based on the `x` argument (when `build >= 198`).
Note that the result `10` is only appears once for all `x` values at `x = -1859131240`.

Reverse engineered C code:
```c
uint32_t DllGetSaveOffset(int32_t build, int32_t x) {
    if (build < 198) return 0;

    uint32_t hash = x * 0x9e3779b1U; // Golden Ratio's fractional part
    hash = ((hash >> 15) ^ hash) * 0x85ebca77U; // Some prime number
    hash = ((hash >> 13) ^ hash) * 0xc2b2ae3dU; // Some prime number too
    hash = (hash >> 16) ^ hash;

    // ensures that return value is between [0, 10]
    uint64_t product = (uint64_t)hash * 10ULL;
    return (uint32_t)(product / 0xFFFFFFFFULL);
}
```

The function is used in world data serialization/deserialization to create an offsets between cells that are in the same Y coordinate.
I don't fully understand the reason for this function to exists, perhaps obfuscate the data layout and complicate the reverse engineering process?

Proof that the returned values are between [0, 10] using Z3 solver (and that `10` appears only once):
```python
import z3

x = z3.BitVec("x", 32)

hashV = x * 0x9e3779b1
hashV = (z3.LShR(hashV, 15) ^ hashV) * 0x85ebca77
hashV = (z3.LShR(hashV, 13) ^ hashV) * 0xc2b2ae3d
hashV = z3.LShR(hashV, 16) ^ hashV

product = z3.ZeroExt(32, hashV) * 10
res = z3.Extract(31, 0, product / 0xFFFFFFFF)

z3.solve(z3.Not(
    z3.And(
        z3.UGE(res, 0), # res >= 0
        z3.ULE(res, 10) # res <= 10
    )))
# z3.solve(z3.And(res == 10, x != 2435836056))
```

### `ResetDll`

```csharp
internal void ResetDll(int2 gs);
```
Creates an array of `int2` with size `(SWorld.Gs.x - 8) * (SWorld.Gs.y - 8)` and assigns it to `m_gridOrder`. \
Populates the `m_gridOrder` with coordinates offsetted by 4 for each world's ends (e.g. for **1024x1024** world starts at `(4,4)` and ends at `(1020,1020)`). \
Shuffles the `m_gridOrder` using Fisher–Yates shuffle algorithm.

## `CInventory`

### `AddToInventory`

```csharp
public CStack AddToInventory(CItem item, int nb = 1, bool selectIt = false, bool addItToBarIFN = true);
```
If the player already has this item, adds to the number of this current item.

Otherwise, creates a new stack of items (`CStack`), append it to the list of the inventory items (`m_items.Add`), sort the list of the inventory items by item's id (`m_items.Sort(new Comparison<CStack>(this.InventorySorting))`).

### `InventorySorting`

```csharp
private int InventorySorting(CStack a, CStack b);
```
Returns `(int)(a.m_item.m_id - b.m_item.m_id)`.

## `GBullets`

### `CBulletDesc` texture information

Identical fields/properties.
| pixelsPerUnit | texture   | associatedAlphaSplitTexture | textureRectOffset | packed | border               | hideFlags |
| ------------- | --------- | --------------------------- | ----------------- | ------ | -------------------- | --------- |
| 100           | particles | null                        | (0.0, 0.0)        | false  | (0.0, 0.0, 0.0, 0.0) | None      |

| Name                | textureRect                                      | pivot          | name              | texture           | bounds                                             |
| ------------------- | ------------------------------------------------ | -------------- | ----------------- | ----------------- | -------------------------------------------------- |
| plasma              | (x:119.00, y:386.00, width:137.00, height:80.00) | (89.5, 41.6)   | plasmaBig         | particles         | Center: (-0.2, 0.0, 0.0), Extents: (0.7, 0.4, 0.1) |
| shotgun             | (x:119.00, y:386.00, width:137.00, height:80.00) | (89.5, 41.6)   | plasmaBig         | particles         | Center: (-0.2, 0.0, 0.0), Extents: (0.7, 0.4, 0.1) |
| snipe               | (x:119.00, y:386.00, width:137.00, height:80.00) | (89.5, 41.6)   | plasmaBig         | particles         | Center: (-0.2, 0.0, 0.0), Extents: (0.7, 0.4, 0.1) |
| laser               | (x:61.00, y:115.00, width:111.00, height:19.00)  | (55.5, 9.5)    | laser             | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.6, 0.1, 0.1)  |
| laserDrone          | (x:61.00, y:115.00, width:111.00, height:19.00)  | (55.5, 9.5)    | laser             | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.6, 0.1, 0.1)  |
| rocket              | (x:55.00, y:88.00, width:83.00, height:21.00)    | (61.4, 10.0)   | rocket            | particles         | Center: (-0.2, 0.0, 0.0), Extents: (0.4, 0.1, 0.1) |
| megasnipe           | (x:0.00, y:258.00, width:255.00, height:119.00)  | (178.6, 59.4)  | plasmaHuge        | particles         | Center: (-0.5, 0.0, 0.0), Extents: (1.3, 0.6, 0.1) |
| zf0bullet           | (x:140.00, y:92.00, width:41.00, height:15.00)   | (29.4, 8.0)    | bullet            | particles         | Center: (-0.1, 0.0, 0.0), Extents: (0.2, 0.1, 0.1) |
| laserGatling        | (x:61.00, y:115.00, width:111.00, height:19.00)  | (55.5, 9.5)    | laser             | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.6, 0.1, 0.1)  |
| grenade             | (x:184.00, y:68.00, width:40.00, height:20.00)   | (20.0, 10.0)   | grenade           | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.2, 0.1, 0.1)  |
| grenadeUltimate     | (x:184.00, y:68.00, width:40.00, height:20.00)   | (20.0, 10.0)   | grenade           | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.2, 0.1, 0.1)  |
| particlesShotgun    | (x:265.00, y:98.00, width:163.00, height:82.00)  | (114.3, 39.4)  | particle_medium   | particles         | Center: (-0.3, 0.0, 0.0), Extents: (0.8, 0.4, 0.1) |
| particlesSnipTurret | (x:239.00, y:0.00, width:209.00, height:98.00)   | (143.5, 48.5)  | particle_big      | particles         | Center: (-0.4, 0.0, 0.0), Extents: (1.0, 0.5, 0.1) |
| particlesSnip       | (x:239.00, y:0.00, width:209.00, height:98.00)   | (143.5, 48.5)  | particle_big      | particles         | Center: (-0.4, 0.0, 0.0), Extents: (1.0, 0.5, 0.1) |
| flamethrower        | (x:0.00, y:0.00, width:256.00, height:256.00)    | (128.0, 128.0) | ParticleFirecloud | ParticleFirecloud | Center: (0.0, 0.0, 0.0), Extents: (1.3, 1.3, 0.1)  |
| defenses            | (x:0.00, y:461.00, width:65.00, height:38.00)    | (40.3, 19.0)   | plasma            | particles         | Center: (-0.1, 0.0, 0.0), Extents: (0.3, 0.2, 0.1) |
| firefly             | (x:4.00, y:80.00, width:47.00, height:45.00)     | (23.5, 22.5)   | firefly           | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.2, 0.2, 0.1)  |
| dweller             | (x:108.00, y:3.00, width:51.00, height:35.00)    | (25.5, 17.5)   | mole              | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.3, 0.2, 0.1)  |
| dwellerBig          | (x:9.00, y:1.00, width:90.00, height:75.00)      | (45.0, 37.5)   | mole_big          | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.5, 0.4, 0.1)  |
| particleSmall       | (x:188.00, y:100.00, width:73.00, height:31.00)  | (54.8, 16.0)   | particle_small    | particles         | Center: (-0.2, 0.0, 0.0), Extents: (0.4, 0.2, 0.1) |
| particleMedium      | (x:265.00, y:98.00, width:163.00, height:82.00)  | (114.3, 39.4)  | particle_medium   | particles         | Center: (-0.3, 0.0, 0.0), Extents: (0.8, 0.4, 0.1) |
| fireballSmall       | (x:164.00, y:5.00, width:69.00, height:61.00)    | (34.5, 30.5)   | fireball_big      | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.3, 0.3, 0.1)  |
| fireballBig         | (x:164.00, y:5.00, width:69.00, height:61.00)    | (34.5, 30.5)   | fireball_big      | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.3, 0.3, 0.1)  |
| grenadeLava         | (x:391.00, y:275.00, width:99.00, height:95.00)  | (49.5, 47.5)   | fireball_huge     | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.5, 0.5, 0.1)  |
| meteor              | (x:391.00, y:275.00, width:99.00, height:95.00)  | (49.5, 47.5)   | fireball_huge     | particles         | Center: (0.0, 0.0, 0.0), Extents: (0.5, 0.5, 0.1)  |

## `SNetworkCommands`

### `ProcessCommand`

```csharp
internal void ProcessCommand(string input, CPlayer playerSender = null);
```

Parses `input` string and executes it as a command.

This function is executes on every client in the server with the same `playerSender`.
If the command needs to be executed on only one client, it will be handled and filtered inside the function.

The chat history is also handled inside this function.

List of commands:

| Command            | Description                                                                                                                                                                                                                                                                                                                                          | In-game help string                                                                                                                                                                                                                                                                              |
| ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `/allquitlobby`    | **Only works in multiplayer**. <br/> Immediately closes lobby and exits to the main menu. <br/>*Will not be stored in the command history buffer*                                                                                                                                                                                                    |                                                                                                                                                                                                                                                                                                  |
| `/system`          | If the argument is in form `CHAT_PICKED\|<ITEM_ID>\|<COUNT>` it will display a message like `Picked up: <ITEM_NAME> (<COUNT>)`. <br/> If the argument is in form `CHAT_DEATH_KILLED\|<PLAYER_NAME>\|<UNIT_ID>` it will display a message like `<PLAYER_NAME> was killed be a <UNIT_NAME>`. <br/> *Will not be stored in the command history buffer*. |                                                                                                                                                                                                                                                                                                  |
| `/ban`             | **Host-only**. Adds a player from the argument to ban list and creates a pop-up screen for the banned player in which, after they answers it, they will be kicked                                                                                                                                                                                    | `<color='#afe8f5'>/ban player-name</color>: Ban a player (reset at game restart). Host only. Loop through names with (shift+) Tab key.`                                                                                                                                                          |
| `/cleardaycounter` | Resets the number of survived nights to 0. (`GVars.m_nbNightsSurvived = 0`)                                                                                                                                                                                                                                                                          | `<color='#afe8f5'>/cleardaycounter</color>: Reset the day counter to 1.`                                                                                                                                                                                                                         |
| `/clearminimap`    | Resets minimap to this undiscovered state. (`SWorld.Grid[i, j].SetFlag(CCell.Flag_IsMapped, false)` and `SSingleton<SMinimap>.Inst.ReloadMinimapWorld()`)                                                                                                                                                                                            | `<color='#afe8f5'>/clearminimap</color>: Reset the minimap, everything go back to black (useful for map creation).`                                                                                                                                                                              |
| `/clearminimapfog` | Discover the entire world map. (`SWorld.Grid[i, j].SetFlag(CCell.Flag_IsMapped, false)` and `SSingleton<SMinimap>.Inst.ReloadMinimapWorld()`)                                                                                                                                                                                                        | `<color='#afe8f5'>/clearminimapfog</color>: Remove all the fog from the minimap (useful for map creation).`                                                                                                                                                                                      |
| `/clearbosses`     | Removes bosses respawn area and kills them                                                                                                                                                                                                                                                                                                           | `<color='#afe8f5'>/clearbosses</color>: Kill all bosses, and delete their lair/respawn area (use the Monster Gun in Dev Mode to recreate them).`                                                                                                                                                 |
| `/clearkills`      | Deletes all info about every killed specie except for Firefly (`GUnits.firefly`) and Hound (`GUnits.hound`).                                                                                                                                                                                                                                         | `<color='#afe8f5'>/clearkills</color>: Clear the kill monster list, to reset the monsters spawned at night (keep only hounds and fireflies).`                                                                                                                                                    |
| `/event`           | Overrides current event by the provided one. <br/> *Locks achievements in the current save*.                                                                                                                                                                                                                                                         | `<color='#afe8f5'>/event event-name</color>: Activate a specfic event in 30s, even if the Hazardous Environment option is disabled.`                                                                                                                                                             |
| `/find`            | Searches the world from (13, 13) (inclusive) to (`SWorld.Gs.x - 13`, `SWorld.Gs.y - 13`) (exclusive) and then pickups for cells/items containing provided code name in the argument. <br/> Only displays first 11 found cells/items. Note that it firstly searches for world's cells and then world's pickups.                                       | `<color='#afe8f5'>/find item-name</color>: Find the positions of an item in the world. Item name is a part of the item code name (try 'autobuilder')`                                                                                                                                            |
| `/help`            | Prints all commands and their usage.                                                                                                                                                                                                                                                                                                                 | `<color='#afe8f5'>/help</color>: Display the list of chat commands.`                                                                                                                                                                                                                             |
| `/kick`            | **Host-only**. Creates a pop-up screen for the banned player in which, after they answers it, they will be kicked                                                                                                                                                                                                                                    | `<color='#afe8f5'>/kick player-name</color>: Kick a player. Host only. Loop through names with (shift+) Tab key.`                                                                                                                                                                                |
| `/killme`          | Damages current player by `G.m_player.GetHpMax() + 1000`                                                                                                                                                                                                                                                                                             | `<color='#afe8f5'>/killme</color>: Kill yourself. Could be useful if you manage to get stuck in multiplayer.`                                                                                                                                                                                    |
| `/music`           | Prints current playing music (or its absence if nothing is playing)                                                                                                                                                                                                                                                                                  | `<color='#afe8f5'>/music</color>: Write the name of the currently played music.`                                                                                                                                                                                                                 |
| `/param`           | **Host-only for modifications**. Displays/assigns game's parameters (`SOutgame.Params`)                                                                                                                                                                                                                                                              | `<color='#afe8f5'>/param param-name</color>: Draw a param value. Loop through params with (shift+) Tab key.` <br/> `<color='#afe8f5'>/param param-name = new-value</color>: Change a param value. Host only. Use with extreme caution, please read https://digordie.gamepedia.com/Custom_Params` |

## `CUnit`

### `GetRand`

```csharp
public float GetRand();
```

Returns `m_rand`. This value is always the same for each unit.

It is created for randomizing unit behavior and their animations for creating their uniqueness.

### `Push`

```csharp
public virtual void Push(Vector2 force);
```

Pushes unit with `force`.

- If `this is CUnitBird` applies half (`0.5`) of the `force`.
- If `this is CUnitBoss` applies one tenth (`0.1`) of the `force`.
- If `this is CUnitWall` applies half (`0.5`) of the `force`.

> [!NOTE]
> These conditions can be applied simultaneously.

### `Update`

```csharp
internal virtual bool Update();
```

For every unit in the game the speed is clamped between `-30` and `30` for X and Y axis.

The position is clamped between `0` and `SWorld.GridRectM2.size.x` for X and `0` and `SWorld.GridRectM2.size.y` for Y.

## `CUnit.CDesc`

### Fields

- `public string m_codeName`.
- `public byte m_id`.
- `public int m_tier`. Affects dropped blood tier, game tensions (`SAudio.GetGameTension`) and displays screen message for hitting `>1` tier monster.
- `public string m_locTextId`.
- `public float m_speedMax`.
- `public float m_hpMax`.
- `public int m_armor`.
- `public Vector2 m_size`.
- `public CTilesList m_anims`.
- `public Color24 m_emitLight = default(Color24)`. Light that unit will emit. Default is none.
- `public float m_canDive`. 
- `public bool m_immuneToFire`.
- `public bool m_skipColsOnPlatforms`.
- `public bool m_isSpawnPriority`.

## `SLoc`

The class specialized for text handling for the entire game.

### `GetText`

```csharp
public static string GetText(string id, bool forceRegenDynamic = false, string arg1 = null, string arg2 = null, string arg3 = null, string arg4 = null);
public static string GetText(string id, bool forceRegenDynamic, float arg1, float arg2 = -3.4028235E+38f, float arg3 = -3.4028235E+38f, float arg4 = -3.4028235E+38f);
```

Tries to retrieve text from the ID-text pair dictionary (`SSingleton<SLoc>.Inst.m_dico`).
If it is failed to find one, logs warning and returns `"-"` string.

Also caches any new combinations of text that is using `arg1`, `arg2`, `arg3` and `arg4` in the `SSingleton<SResources>.Inst.m_dicoCachedTexts`.

### `LoadLanguage`

```csharp
private void LoadLanguage(string language, bool isDefault);
```

Reads localization strings and populates them into internal dictionary.

Checks if there is localization file (path `Application.streamingAssetsPath + "/localization/" + language + ".txt"`); if not, logs error and returns.
Parses entire localization file to the internal dictionary to store it's data.

Caches any dynamically generated strings in `SResources.GetCachedTextLoc` in the template form.

## `SLoc.CSentence`

Class that stores text ID and it's template (or static text).

### Constructors

```csharp
public CSentence(string id, string text);
```

Initializes class with `id` and `text`.

Replaces any `\\n` with `\n`.

If `text` contains character `{` it is considered dynamically generated, and it is depending on passed parameters.
Caches template `text` string if it is generated.

### `GetText`

```csharp
public string GetText(bool forceRegenDynamic, string arg1 = null, string arg2 = null, string arg3 = null, string arg4 = null);
public string GetText(bool forceRegenDynamic, float arg1, float arg2 = 0f, float arg3 = 0f, float arg4 = 0f);
```

Retrieves localization string from cached dictionary, which depends on `arg1`, `arg2`, `arg3` and `arg4`.

If the text is not generated (`m_textGenerated == null`) simply returns `m_textStatic`.
Otherwise, uses `SResources.GetCachedTextLoc` to try getting cached text string depending on `arg1`, `arg2`, `arg3` and `arg4`.

If `forceRegenDynamic` is true, will forcibly regenerate cached string (if it is cached) and ignore incomplete string generation (has leftover `{`).

## `SScreenHudChat`

### `OnInit`

```csharp
protected override void OnInit();
```

Initializes `m_txtChatLines` with 15 `CGuiText` to display chat messages in the game.
Sets `m_isRichText` to `true` for each `CGuiText`.
Also initializes `m_txtChatLinesTime` with 15 `float` with the value `float.MinValue`.

Thus, in the game, can only be displayed maximum 15 lines of text in chat.

## `CItem_MachineAutoBuilder`

### `GetRecipes`

```csharp
public List<CRecipe> GetRecipes();
```
Returns recipes that can be crafted using current autobuilder. This also initializes private field `List<CRecipe> recipes`.

Reads a list of `CRecipesGroup` from Lua variable with name `list_recipesgroups`.

## `SDataLua`



### `GetDescList`

```csharp
public static List<T> GetDescList<T>(string id);
```
Returns a list of preinitialized descriptors with Lua variable name `id`.

### `GetDesc`

```csharp
public static T GetDesc<T>(string id) where T : CDesc;
```
Searches the current mode and its parent hierarchy for a descriptor of type `T` with the specified `id` and a matching mod name from the preinitialized list.
Returns the descriptor if found; otherwise, returns `null`.

List of all available descriptors and their types that are defined in Lua scripts.
| Name                    | Type                          |
| ----------------------- | ----------------------------- |
| `list_backgrounds`      | `CDescList` (`CBackground`)   |
| `list_environments`     | `CDescList` (`CEnvironment`)  |
| `mod`                   | `CMode`                       |
| `params`                | `CParams`                     |
| `paramsDefault`         | `CParams`                     |
| `aiMessagesSkipped`     | `CDescList` (`string`)        |
| `list_musics`           | `CDescList` (`CMusic`)        |
| `list_recipesgroups`    | `CDescList` (`CRecipesGroup`) |
| `jump`                  | `CSound`                      |
| `fall`                  | `CSound`                      |
| `fall_water`            | `CSound`                      |
| `hurt`                  | `CSound`                      |
| `outOfAmmo`             | `CSound`                      |
| `plasma`                | `CSound`                      |
| `shotgun`               | `CSound`                      |
| `plasmaSnipe`           | `CSound`                      |
| `laser`                 | `CSound`                      |
| `particle`              | `CSound`                      |
| `particleShotgun`       | `CSound`                      |
| `storm`                 | `CSound`                      |
| `stormLight`            | `CSound`                      |
| `rocketFire`            | `CSound`                      |
| `rocketHit`             | `CSound`                      |
| `defensePlasma`         | `CSound`                      |
| `particleTurret`        | `CSound`                      |
| `mine`                  | `CSound`                      |
| `ceilingTurret`         | `CSound`                      |
| `firefly`               | `CSound`                      |
| `hound`                 | `CSound`                      |
| `dweller`               | `CSound`                      |
| `dwellerBoss`           | `CSound`                      |
| `fish`                  | `CSound`                      |
| `birdBomb`              | `CSound`                      |
| `monsterBat`            | `CSound`                      |
| `ant`                   | `CSound`                      |
| `bossCrab`              | `CSound`                      |
| `bossCrabScream`        | `CSound`                      |
| `bossBird`              | `CSound`                      |
| `miniBalrog`            | `CSound`                      |
| `spiders`               | `CSound`                      |
| `balrog`                | `CSound`                      |
| `monsterParticleGround` | `CSound`                      |
| `monsterParticle`       | `CSound`                      |
| `miniaturizor`          | `CSound`                      |
| `rain`                  | `CSound`                      |
| `rocketCinematic`       | `CSound`                      |
| `rocketExplosion`       | `CSound`                      |
| `jetpack`               | `CSound`                      |
| `waterfall`             | `CSound`                      |
| `lava`                  | `CSound`                      |
| `fireForest`            | `CSound`                      |
| `doorOpen`              | `CSound`                      |
| `doorClose`             | `CSound`                      |
| `teleport`              | `CSound`                      |
| `potions`               | `CSound`                      |
| `fireImpact`            | `CSound`                      |
| `lavaEruption`          | `CSound`                      |
| `alarm`                 | `CSound`                      |

### `ClearAllDescs`

```csharp
private void ClearAllDescs();
```
Iterates over `this.m_descMainTypes` and dynamically creates generic `SDataLua.CDesc_ListOf1Type<>` and calls static method `.Clear()`.

### `RegisterDesc`

```csharp
private void RegisterDesc(CDesc desc);
```
Traverses the inheritance chain of the given type upward, dynamically creating generic `SDataLua.CDesc_ListOf1Type<>` with that deduced type and calling static method `.Add(CDesc)`.

### `GetLuaPath`

```csharp
private string GetLuaPath(SDataLua.PathRoot pathRoot, SDataLua.Subpath subpath, string modName, string file = "?");
```
Returns a path to the Lua scripts location.

The default argument `string file = "?"` is used as Lua module resolution paths, so this placeholder will be used on `require` invocation.

| `pathRoot`  | `subpath` | Path                                                                                |
| ----------- | --------- | ----------------------------------------------------------------------------------- |
| `MyDocs`    | `Mods`    | `C:/Users/<user>/Documents/Dig Or Die/<steam id>/Mods/{modName}/{file}.lua`         |
| `Streaming` | `Mods`    | `<steam apps>/Dig Or Die/DigOrDie_Data/StreamingAssets/Mods/{modName}/{file}.lua`   |
| `MyDocs`    | `Params`  | `C:/Users/<user>/Documents/Dig Or Die/<steam id>/Params/{modName}/{file}.lua`       |
| `Streaming` | `Params`  | `<steam apps>/Dig Or Die/DigOrDie_Data/StreamingAssets/Params/{modName}/{file}.lua` |

### `IsUserTable`

```csharp
private bool IsUserTable(DynValue value);
```
Checks if `value` is a table where all values are strings (`DataType.String`) or all are (`DataType.UserData`, type that represents custom .NET object).

### `OnInit`

```csharp
protected override void OnInit();
```
Loads Lua descriptors for every available mod.

Preparation stage:
- Gathers all type in the current calling assembly:
  - If the type is a subclass of `CDesc`, register it in Lua (e.g. all subclasses of `CDesc` can be used in Lua scripts).
  - If `.BaseType` is `CDesc`, add it to `this.m_descMainTypes` list.
- Set up custom Lua converters for types:
  - `int2`. Impl: `new int2((int)((double)dynVal.Table[1]), (int)((double)dynVal.Table[2])))`.
  - `IList<float>`. Impl: `dynVal.Table.Values.Convert(DataType.Table)`.
- Adds Lua functions:
  - `int2` (`SDataLua.LuaInt2(int x, int y)`). Creates new instance of `int2` vector with `x` and `y` arguments.
  - `Create` (`SDataLua.LuaCreate(string className)`). Create new instance of type with name `className` using parameterless constructor.
  - `Clone` (`SDataLua.LuaClone(CDesc prototype)`). Clones descriptor using `MemberwiseClone()`.
  - `Debug` (`SDataLua.LuaDebug(object prototype)`). Prints object and it's type (or `-` if `prototype` is `null`).

Execution stage:
- Adds two module paths:
  1. Path to game's Mods folder that is located under `DigOrDie_Data/StreamingAssets/Mods/{modName}/`.
  2. Path to user's Mods folder that is located under `Documents/Dig Or Die/<steam id>/Mods/{modName}/`.
- Calls module with name `main`.
  - Note that if `main.lua` exists in **both** places, the first one **executes**, and the second one is **ignore**.
- Invokes string `paramsDefault = Clone(params)`.
- Overwrites two module paths:
  1. Path to game's Params folder that is located under `DigOrDie_Data/StreamingAssets/Params/{modName}/`.
  2. Path to user's Params folder that is located under `Documents/Dig Or Die/<steam id>/Params/{modName}/`.
- Calls module with name `params`.
  - If that modules doesn't exists, does nothing.
  - Note that if `params.lua` exists in **both** places, the first one **executes**, and the second one is **ignore**.
- Copies every global value that is either `DataType.UserData` or satisfies `SDataLua.IsUserTable` in a new table.
- Cleans up (removes) every global value that appears in the new table.
- Assigns a new variable with the mod's name that has the value of the new table.
- Repeat for all available mod's (`SOutgame.m_modNames`, that contains a list `{ "Solo", "Multi", "SkyWorld", "UnderTheSea", "Defense" }`).

Post execution stage:
- Calls method `SDataLua.ClearAllDescs`.
- For every mod:
  - Gets a table in the globals with mod's name.
  - Iterates that table and initializes and registers (`SDataLua.RegisterDesc`) the descriptors (`CDesc`).
- Gathers descriptors for Lua variable `mod` and places them into `SOutgame.ModesList` dictionary with mod's name as a key.
- Calls `SDataLua.WriteDefaultParamsValues` method for every mod name.
- Sets mode to `Solo` (`SOutgame.SetModeIFN("Solo")`).

## `SDataLua.CDesc_ListOf1Type`

```csharp
private static class CDesc_ListOf1Type<T> where T : CDesc;
```
Purpose of this class is to store every instance of descriptor with type `T` gathered from executing every world's Lua config files.

See `SDataLua.RegisterDesc` and `SDataLua.ClearAllDescs`.

### `Add`

```csharp
public static void Add(CDesc desc);
```
Adds `desc as T` to `CDesc_ListOf1Type<T>.m_list`, increments `CDesc_ListOf1Type<T>.m_idNumMax` and sets `desc.m_idNum` to new value of `CDesc_ListOf1Type<T>.m_idNumMax`.

### `Clear`

```csharp
public static void Clear();
```
Clears `CDesc_ListOf1Type<T>.m_list` and sets `CDesc_ListOf1Type<T>.m_idNumMax` to 0.

## `SMisc`

### `GetRandomCorrected`

```csharp
public static bool GetRandomCorrected(float chance, short id, CUnit attacker);
```
Computes a pseudo-random distribution of action succeeds while reducing extreme streaks of success or failure.

Instead of using raw randomness, it adjusts probabilities dynamically based on previous outcomes, making rare events more consistent and frequent events less streaky.

Used in monster loot dropping (`CUnitMonster.GetRandomCorrected`).

### `GetIterators`

```csharp
public static void GetIterators(int n, double t, double dt, float period, out int it0, out int itn);
```
Used to determine which and how much cells to process in the current simulation step, ensuring the game's grid is updated smoothly over time. \
Another way to understand this function is that by iterating through the grid in smaller segments (defined by `it0` for the starting point and `itn` for the number of cells to process) it ensures that every cell in the world is processed exactly once every `period` seconds.

| Name      | Description                                                            |
| --------- | ---------------------------------------------------------------------- |
| `n`       | Total number of cells                                                  |
| `t`       | Current simulation time (e.g. `GVars.m_worldTimeD`)                    |
| `dt`      | Time elapsed since last simulation step (e.g. `SMain.WorldDeltaTimeD`) |
| `period`  | Time to process all cells once                                         |
| `out it0` | Starting index for cell processing                                     |
| `out itn` | Number of cells to process in this step                                |

## `CUnitMonster`

### `UpdateTarget`

```csharp
protected virtual void UpdateTarget();
```
Targets player by factors like:
- Last time player made sound.
- Unit is locking at player's direction.

Other units in 4 cell radius around also targets player and this propagates further on other units and so on. 

If there is an aggressive boss, units also starts to target player regardless of distance.

If the player is 18 cells away, the target is reset (if the unit is not night spawned).

## `CLifeConditions`

| Name            | Min/Max altitude | Min/Max light | Min/Max water above | Min/Max water in mineral | Fire proof | Grows on minerals   | Grow chance <br/> (no nearby plants) | Max nearby plants |
| --------------- | ---------------- | ------------- | ------------------- | ------------------------ | ---------- | ------------------- | ------------------------------------ | ----------------- |
| dirt (grass)    | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | false      |                     | 0.2%                                 |                   |
| dirtRed (grass) | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | false      |                     | 0.2%                                 |                   |
| silt (grass)    | 280/1024         | 64/255        | 0.1/9               | 0.01/9                   | false      |                     | 0.2%                                 |                   |
| tree            | 280/1024         | 95/255        | 0/0.8               | 0.01/1                   | false      | dirt, dirtRed       | 0.2%                                 | 0                 |
| treePine        | 280/1024         | 95/255        | 0/0.8               | 0.01/1                   | false      | dirt                | 0.2%                                 | 0                 |
| treeWater       | 280/1024         | 64/255        | 1.1/90              | 0.01/1                   | false      | silt                | 0.2%                                 | 0                 |
| treeSky         | 0/1024           | 95/255        | 0/0.8               | 0/1                      | false      | dirtSky             | 0.2%                                 | 2                 |
| treeGranit      | 0/280            | 95/255        | 0/1                 | 0/1                      | false      | dirt                | 0.2%                                 | 2                 |
| bush            | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | false      | dirt, dirtRed       | 0.2%                                 | 1                 |
| flowerBlue      | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | false      | dirt                | 0.2%                                 | 1                 |
| flowerWhite     | 0/1024           | 95/255        | 0/0.2               | 0.01/9                   | false      | dirtBlack           | 0.2%                                 | 1                 |
| fernRed         | 280/1024         | 95/255        | 0/1.4               | 0.01/9                   | false      | dirtRed             | 0.2%                                 | 1                 |
| waterBush       | 280/1024         | 64/255        | 0.15/1.7            | 0.01/9                   | false      | dirt, silt, dirtRed | 0.2%                                 | 1                 |
| waterLight      | 280/1024         | 0/255         | 0.15/90             | 0.01/9                   | false      | dirt, silt, dirtRed | 0.2%                                 | 0                 |
| waterCoral      | 280/1024         | 64/255        | 1.7/90              | 0.01/9                   | false      | dirt, silt, dirtRed | 10.2%                                | 1                 |
| blackGrass      | 0/1024           | 0/25          | 0/0.2               | 0/1                      | false      | dirtBlack           | 0.2%                                 | 1                 |
| blackMushroom   | 0/1024           | 0/25          | 0/0.2               | 0/1                      | false      | dirtBlack           | 0.2%                                 | 1                 |
| skyBush         | 0/1024           | 95/255        | 0/0.2               | 0/1                      | false      | dirtSky             | 0.2%                                 | 1                 |
| lavaFlower      | 0/1024           | 0/255         | 1/15                | 0/1                      | true       | lavaOld             | 0.2%                                 | 1                 |
| lavaPlant       | 0/1024           | 0/255         | 15/99               | 0/1                      | true       | lavaOld             | 0.2%                                 | 1                 |
| bushGranit      | 0/280            | 95/255        | 0/1                 | 0/1                      | false      | dirt                | 0.2%                                 | 1                 |
| organicHair     | 0/1024           | 95/255        | 0/1                 | 0/1                      | false      | organicRock         | 0.2%                                 | 12                |

> [!NOTE]
> There is also `okIfNoGrass` and `okIfGrass`, but they are always `true` for all plants.

### `CheckConditionsForPlant`

```csharp
public bool CheckConditionsForGrass(int i, int j);
```
Checks if the conditions are fulfilled for the grass to grow relative to the position of the mineral.

Grass can grow if the conditions below are all satisfied:
1. The cell above is passable (`IsPassable()`).
2. The cell altitude (`j`) is between `m_altMin` and `m_altMax` (inclusive).
3. The blue component of the light (`m_light.b`) in the cell above is between `m_lightMin` and `m_lightMax` (inclusive).
4. The water/lava in cell above is between `m_waterAboveMin` and `m_waterAboveMax` (inclusive).
5. The water/lava in cell is between `m_waterInMineralMin` and `m_waterInMineralMax` (inclusive).
6. The cell is not burning (`CCell.Flag_IsBurning`).

```csharp
public bool CheckConditionsForPlant(int i, int j, CItem_Plant plant, bool checkLava = false);
```
Checks if the conditions are fulfilled for the plant to grow relative to the position of the mineral.

Plant can grow if the condition below are all satisfied:
> [!NOTE]
> "Plant cell" is the cell above (e.g. at coordinates `(i,j+1)`) \
> "Mineral cell" is the current cell (e.g. at coordinates `(i,j)`)

1. The plant cell is empty or contain the same type of plant.
2. The mineral cell altitude (`j`) is between `m_altMin` and `m_altMax` (inclusive).
3. The blue component of light (`m_light.b`) in plant cell is between `m_lightMin` and `m_lightMax` (inclusive).
4. The water/lava in plant cell is between `m_waterAboveMin` and `m_waterAboveMax` (inclusive).
5. If `checkLava` is `true`, then plant cell must contain lava if `m_isFireProof` is `true`, otherwise, it must not.
6. The water/lava in mineral cell is between `m_waterInMineralMin` and `m_waterInMineralMax` (inclusive).
7. If mineral cell has grass, then `m_grass` must be `true`, else `m_nograss` must be `true`.
8. The mineral cell is not burning (`CCell.Flag_IsBurning`).

## `CSurface`

Class for storing sprites (`UnityEngine.Sprite`) for rendering cells tiles.

### Constructor

```csharp
public CSurface(string surfaceTexture, int surfaceSortingOrder, int topTileI = -1, int topTileJ = -1, bool hasAltTop = false, CSurface surfaceGrass = null, CSurface surfaceGrassWet = null, bool isGrassWet = false);
```
Initializes a surface object with texture and rendering properties.

It loads materials for the main surface (material: `Materials/SurfaceOpaque`, texture: `Textures/surfaces/{surfaceTexture}`) and top borders (material: `Materials/SurfaceBorders`, texture: `Textures/surfaces/_surface_tops`),
sets the sorting order, and configures optional grass/wet grass variants.
When top tile coordinates are provided, it creates tile sprites for surface borders (main, left, right, and optional alternate top).

### `SpTop`

```csharp
public Sprite SpTop{ get { ... } }
```
Lazily initialized property that provides the main top border sprite for the surface. If the sprite (`m_spTop`) hasn't been created yet, it triggers `InitSprites()`, which generates the sprite from a texture atlas using predefined coordinates and dimensions (96x64 pixels)

### `InitSprites`

```csharp
public void InitSprites();
```
Initializes the border sprites (`m_spTop`, `m_spTopAlt`, `m_spTopL`, `m_spTopR`) by slicing them from a shared texture atlas (`Textures/surfaces/_surface_tops`).
It calculates their position based on `m_topTileCoords`, but for wet grass variant (`isGrassWet`) it grabs 512 pixels below.
The main top sprite (`m_spTop`) uses a 96x64 region, while left/right borders (`m_spTopL`, `m_spTopR`) are 16x64.
If `m_hasAltTop` is true, an alternate top sprite is also created that is 64 pixels below.
All sprites use a pivot at the bottom center (for proper alignment) and a fixed pixels-per-unit (100).

> [!NOTE]
> The coordinates in `Sprite.Create` starts at the bottom-left corner of the texture, 
> but the game subtracts Y position from `texture.height` so it's actually starts at top-left origin,
> and you need to specify `topTileI` and `topTileJ` in that format.

## `SUnits`

### `OnUpdateSimu`

```csharp
protected override void OnUpdateSimu();
```

Simulation update method handling unit management, monster spawning, boss logic, and defense systems.

- **Unit updates**:
  - Iterates through all units and updating them, if the update was unsuccessful (e.g. dead, decomposed) removes those units
  - Counts alive monsters (`CUnitMonster`)
  - Detects active boss units (`CUnitBoss`) (aggressive/nearby states)
  - Removes player units (`CUnitPlayer`) if their associated network player left/disconnected

- **Monster spawning**:
  - Night/Rocket/Eclipse spawns: spawns monsters using formula: `Gm_nightSpawnFrequency[difficulty] * deltaTime * paramsMult * playerCountMult* environmentMult` (attempts up to 10 spawns per frame when accumulatedspawn)
  - Day spawns: maintains minimum monster count per player with cooldown
  - Handles both normal and "creative spawn" monsters differently

- **Boss management**:
  - Ensures at least 1 living boss per type exists in world/kill records
  - Kills duplicates furthest from home zone
  - Respawns bosses (`CUnitBoss`) after `m_bossRespawnDelay` seconds

- **Defense units**:
  - Removes defense units (`CUnitDefense`) when corresponding grid item on the same cellmissing (`CItem_Defense`)
  - Removes defense units (`CUnitDefense`) when players is not around them (except`m_neverUnspawn` defenses)

- **Cleanup**:
  - Removes `null` unit references and units with invalid id (when`m_unitsById` returns `null`).
  - Sends updated unit position to the network

## Network Messages IDs

| ID      | Message Name                           | Message Size (bytes). <br> `-1` for dynamic size |
| ------- | -------------------------------------- | ------------------------------------------------ |
| 1       | `SMessageTest`                         | 0                                                |
| 2       | `SMessagePing`                         | 8                                                |
| 3       | `SMessagePong`                         | 8                                                |
| 4       | `SMessageCamFormat`                    | 4                                                |
| 5       | `SMessagePlayerInfos`                  | -1                                               |
| 6       | `SMessageItemsBar`                     | 5                                                |
| 7       | `SMessagePlayerPos`                    | 12                                               |
| 8       | `SMessageMonsterChangeTarget`          | 7                                                |
| 9       | `SMessageUnitsPos`                     | -1                                               |
| 10      | `SMessageMonstersAttack`               | 6                                                |
| 11      | `SMessageItemUse`                      | 6                                                |
| 12      | `SMessageItemActivate`                 | 7                                                |
| 13      | `SMessageItemUpdateFlags`              | 12                                               |
| 14      | `SMessageDoDamage`                     | 9                                                |
| 15      | `SMessageRequestMasterDrone`           | 2                                                |
| 16      | `SMessageRequestDig`                   | 6                                                |
| 17      | `SMessageRequestRemoveWire`            | 4                                                |
| 18      | `SMessageRequestRemoveBackwall`        | 4                                                |
| 19      | `SMessageRequestBuildWire`             | 7                                                |
| 20      | `SMessageRequestBuild`                 | 6                                                |
| 21      | `SMessageRequestCraft`                 | 34                                               |
| 22      | `SMessageRequestThrow`                 | 9                                                |
| 23      | `SMessageRequestStormRain`             | 4                                                |
| 24      | `SMessageJoinMe`                       | 12                                               |
| 25      | `SMessageStartInfos`                   | -1                                               |
| 26      | `SMessageInventory`                    | 6                                                |
| 27      | `SMessageServerWorld_OnChange`         | -1                                               |
| 28      | `SMessageServerWorld_Water`            | -1                                               |
| 29      | `SMessagePickups`                      | -1                                               |
| 30      | `SMessageSpawnUnit`                    | -1                                               |
| 31      | `SMessageRemoveUnit`                   | 2                                                |
| 32      | `SMessageRocketChangeStep`             | 2                                                |
| 33      | `SMessageOneBlock`                     | 12                                               |
| 34      | `SMessageFireMeteor`                   | 8                                                |
| 35      | `SMessageChat`                         | -1                                               |
| 36-99   | **UNUSED**                             |                                                  |
| 100     | `SMessageRequestCreative_SetItem`      | 6                                                |
| 101     | `SMessageRequestCreative_SetBg`        | 5                                                |
| 102     | `SMessageRequestCreative_SpawnMonster` | 7                                                |
| 103-252 | **UNUSED**                             |                                                  |
| 253     | `SMessagePing2`                        | 6                                                |
| 254     | `SMessagePong2`                        | 6                                                |

## Items IDs

| ID  | Code Name                     | Localized Name                | Category ID      |
| --- | ----------------------------- | ----------------------------- | ---------------- |
| 0   |                               |                               |                  |
| 1   | `miniaturizorMK1`             | Miniaturizor                  | `CITEM_DEVICE`   |
| 2   | `miniaturizorMK2`             | Miniaturizor MK II            | `CITEM_DEVICE`   |
| 3   | `miniaturizorMK3`             | Miniaturizor MK III           | `CITEM_DEVICE`   |
| 4   | `miniaturizorMK4`             | Miniaturizor MK IV            | `CITEM_DEVICE`   |
| 5   | `miniaturizorMK5`             | Miniaturizor MK V             | `CITEM_DEVICE`   |
| 6   | `miniaturizorUltimate`        | Ultimate Miniaturizor         | `CITEM_DEVICE`   |
| 7   | `potionHp`                    | Health Potion                 | `CITEM_DEVICE`   |
| 8   | `potionHpRegen`               | Health Regeneration Potion    | `CITEM_DEVICE`   |
| 9   | `potionHpBig`                 | Large Health Potion           | `CITEM_DEVICE`   |
| 10  | `potionHpMega`                | Mega Health Potion            | `CITEM_DEVICE`   |
| 11  | `potionArmor`                 | Armor Potion                  | `CITEM_DEVICE`   |
| 12  | `potionPheromones`            | Pheromones Potion             | `CITEM_DEVICE`   |
| 13  | `potionCritics`               | Precision Potion              | `CITEM_DEVICE`   |
| 14  | `potionInvisibility`          | Invisibility Potion           | `CITEM_DEVICE`   |
| 15  | `potionSpeed`                 | Speed Potion                  | `CITEM_DEVICE`   |
| 16  | `armorMk1`                    | Dweller Armor                 | `CITEM_DEVICE`   |
| 17  | `armorMk2`                    | Black Dweller Armor           | `CITEM_DEVICE`   |
| 18  | `armorMk3`                    | Ant Armor                     | `CITEM_DEVICE`   |
| 19  | `armorUltimate`               | Ultimate Armor                | `CITEM_DEVICE`   |
| 20  | `defenseShield`               | Defense Shield                | `CITEM_DEVICE`   |
| 21  | `drone`                       | Drone                         | `CITEM_DEVICE`   |
| 22  | `droneCombat`                 | Combat Drone                  | `CITEM_DEVICE`   |
| 23  | `droneWar`                    | War Drone                     | `CITEM_DEVICE`   |
| 24  | `flashLight`                  | Flashlight                    | `CITEM_DEVICE`   |
| 25  | `minimapper`                  | Minimapper                    | `CITEM_DEVICE`   |
| 26  | `effeilGlasses`               | Eiffel Glasses                | `CITEM_DEVICE`   |
| 27  | `metalDetector`               | Rare Metals Detector          | `CITEM_DEVICE`   |
| 28  | `waterDetector`               | Water Detector                | `CITEM_DEVICE`   |
| 29  | `flashLightMK2`               | Advanced Flashlight           | `CITEM_DEVICE`   |
| 30  | `waterBreather`               | Rebreather                    | `CITEM_DEVICE`   |
| 31  | `jetpack`                     | Jetpack                       | `CITEM_DEVICE`   |
| 32  | `invisibilityDevice`          | Stealth Bracelet              | `CITEM_DEVICE`   |
| 33  | `ultimateJetpack`             | Ultimate Jetpack              | `CITEM_DEVICE`   |
| 34  | `ultimateBrush`               | Ultimate Dimensional Brush    | `CITEM_DEVICE`   |
| 35  | `ultimateRebreather`          | Ultimate Rebreather           | `CITEM_DEVICE`   |
| 36  | `gunRifle`                    | Plasma Rifle                  | `CITEM_WEAPON`   |
| 37  | `gunShotgun`                  | Plasma Shotgun                | `CITEM_WEAPON`   |
| 38  | `gunMachineGun`               | Plasma Machine Gun            | `CITEM_WEAPON`   |
| 39  | `gunSnipe`                    | Plasma Sniper Rifle           | `CITEM_WEAPON`   |
| 40  | `gunLaser`                    | Laser Gun                     | `CITEM_WEAPON`   |
| 41  | `gunRocket`                   | Rocket Launcher               | `CITEM_WEAPON`   |
| 42  | `gunZF0`                      | ZF-0                          | `CITEM_WEAPON`   |
| 43  | `gunMegaSnipe`                | Overcharged Plasma Gun        | `CITEM_WEAPON`   |
| 44  | `gunLaserGatling`             | Gatling Laser                 | `CITEM_WEAPON`   |
| 45  | `gunStorm`                    | Storm Gun                     | `CITEM_WEAPON`   |
| 46  | `gunGrenadeLaunch`            | Grenade Launcher              | `CITEM_WEAPON`   |
| 47  | `gunParticlesShotgun`         | Particle Shotgun              | `CITEM_WEAPON`   |
| 48  | `gunParticlesSniper`          | Particle Sniper Rifle         | `CITEM_WEAPON`   |
| 49  | `gunFlamethrower`             | Flame Thrower                 | `CITEM_WEAPON`   |
| 50  | `gunLightSword`               | -                             | `CITEM_WEAPON`   |
| 51  | `gunUltimateParticlesGatling` | Ultimate Particle Gatling     | `CITEM_WEAPON`   |
| 52  | `gunUltimateGrenadeLauncher`  | Ultimate Grenade Launcher     | `CITEM_WEAPON`   |
| 53  | `ultimateWaterPistol`         | Ultimate Water Pistol         | `CITEM_WEAPON`   |
| 54  | `ultimateLavaPistol`          | Ultimate Lava Pistol          | `CITEM_WEAPON`   |
| 55  | `ultimateSpongePistol`        | Ultimate Sponge Pistol        | `CITEM_WEAPON`   |
| 56  | `ultimateTotoroGun`           | Ultimate Plant Gun            | `CITEM_WEAPON`   |
| 57  | `ultimateMonstersGun`         | Ultimate Monster Gun          | `CITEM_WEAPON`   |
| 58  | `turret360`                   | Rotating Turret               | `CITEM_DEFENSE`  |
| 59  | `turretGatling`               | Gatling Turret                | `CITEM_DEFENSE`  |
| 60  | `turretReparator`             | Auto-Repair Turret            | `CITEM_DEFENSE`  |
| 61  | `turretHeavy`                 | Heavy Turret                  | `CITEM_DEFENSE`  |
| 62  | `turretMine`                  | Lightning Mine                | `CITEM_DEFENSE`  |
| 63  | `turretSpikes`                | Electrified Spikes            | `CITEM_DEFENSE`  |
| 64  | `turretReparatorMK2`          | Advanced Auto-Repair Turret   | `CITEM_DEFENSE`  |
| 65  | `turretCeiling`               | Death Pulse Turret            | `CITEM_DEFENSE`  |
| 66  | `turretLaser`                 | Laser Turret                  | `CITEM_DEFENSE`  |
| 67  | `turretTesla`                 | Tesla Turret                  | `CITEM_DEFENSE`  |
| 68  | `turretFlame`                 | Flamethrower Turret           | `CITEM_DEFENSE`  |
| 69  | `turretParticles`             | Particle Turret               | `CITEM_DEFENSE`  |
| 70  | `explosive`                   | Explosive                     | `CITEM_DEFENSE`  |
| 71  | `wallWood`                    | Wooden Wall                   | `CITEM_WALL`     |
| 72  | `platform`                    | Wooden Platform               | `CITEM_WALL`     |
| 73  | `wallConcrete`                | Concrete Wall                 | `CITEM_WALL`     |
| 74  | `wallIronSupport`             | Iron Support                  | `CITEM_WALL`     |
| 75  | `backwall`                    | Concrete Back Wall            | `CITEM_WALL`     |
| 76  | `wallReinforced`              | Reinforced Concrete Wall      | `CITEM_WALL`     |
| 77  | `wallDoor`                    | Armored Door                  | `CITEM_WALL`     |
| 78  | `platformSteel`               | Steel Platform                | `CITEM_WALL`     |
| 79  | `generatorWater`              | Hydroelectric Power Generator | `CITEM_WALL`     |
| 80  | `waterPump`                   | Water Pump                    | `CITEM_WALL`     |
| 81  | `wallComposite`               | Composite Wall                | `CITEM_WALL`     |
| 82  | `wallCompositeSupport`        | Composite Metal Support       | `CITEM_WALL`     |
| 83  | `wallCompositeLight`          | Composite Light Wall          | `CITEM_WALL`     |
| 84  | `wallCompositeDoor`           | Composite Door                | `CITEM_WALL`     |
| 85  | `wallUltimate`                | Ultimate Wall                 | `CITEM_WALL`     |
| 86  | `autoBuilderMK1`              | Auto-Builder                  | `CITEM_MACHINE`  |
| 87  | `autoBuilderMK2`              | Auto-Builder MK II            | `CITEM_MACHINE`  |
| 88  | `light`                       | Lamp                          | `CITEM_MACHINE`  |
| 89  | `autoBuilderMK3`              | Auto-Builder MK III           | `CITEM_MACHINE`  |
| 90  | `lightSticky`                 | Wall Light                    | `CITEM_MACHINE`  |
| 91  | `electricWire`                | Electric Wire                 | `CITEM_MACHINE`  |
| 92  | `generatorSun`                | Solar Panel                   | `CITEM_MACHINE`  |
| 93  | `lightSun`                    | Sun Light                     | `CITEM_MACHINE`  |
| 94  | `teleport`                    | Teleporter                    | `CITEM_MACHINE`  |
| 95  | `elecSwitch`                  | Toggle Switch                 | `CITEM_MACHINE`  |
| 96  | `autoBuilderMK4`              | Auto-Builder MK IV            | `CITEM_MACHINE`  |
| 97  | `autoBuilderMK5`              | Auto-Builder MK V             | `CITEM_MACHINE`  |
| 98  | `elecSwitchPush`              | Push Switch                   | `CITEM_MACHINE`  |
| 99  | `elecSwitchRelay`             | Relay Switch                  | `CITEM_MACHINE`  |
| 100 | `elecCross`                   | Wire Crossing                 | `CITEM_MACHINE`  |
| 101 | `elecSignal`                  | Signal Generator              | `CITEM_MACHINE`  |
| 102 | `elecClock`                   | Clock Signal Generator        | `CITEM_MACHINE`  |
| 103 | `elecToggle`                  | Flip-flop                     | `CITEM_MACHINE`  |
| 104 | `elecDelay`                   | Delay Gate                    | `CITEM_MACHINE`  |
| 105 | `elecWaterSensor`             | Water Sensor                  | `CITEM_MACHINE`  |
| 106 | `elecProximitySensor`         | Proximity Sensor              | `CITEM_MACHINE`  |
| 107 | `elecDistanceSensor`          | Distance Sensor               | `CITEM_MACHINE`  |
| 108 | `elecAND`                     | AND Gate                      | `CITEM_MACHINE`  |
| 109 | `elecOR`                      | OR Gate                       | `CITEM_MACHINE`  |
| 110 | `elecXOR`                     | XOR Gate                      | `CITEM_MACHINE`  |
| 111 | `elecNOT`                     | NOT Gate                      | `CITEM_MACHINE`  |
| 112 | `elecLight`                   | Light Signal                  | `CITEM_MACHINE`  |
| 113 | `elecAlarm`                   | Alarm Signal                  | `CITEM_MACHINE`  |
| 114 | `reactor`                     | Thorium Reactor               | `CITEM_MACHINE`  |
| 115 | `rocketTop`                   | Rocket Top                    | `CITEM_MACHINE`  |
| 116 | `rocketTank`                  | Rocket Tank                   | `CITEM_MACHINE`  |
| 117 | `rocketEngine`                | Rocket Engine                 | `CITEM_MACHINE`  |
| 118 | `autoBuilderUltimate`         | Ultimate Auto-Builder         | `CITEM_MACHINE`  |
| 119 | `dirt`                        | Dirt                          | `CITEM_MINERAL`  |
| 120 | `dirtRed`                     | Red Dirt                      | `CITEM_MINERAL`  |
| 121 | `silt`                        | Silt                          | `CITEM_MINERAL`  |
| 122 | `dirtBlack`                   | Black Dirt                    | `CITEM_MINERAL`  |
| 123 | `dirtSky`                     | Cactus Dirt                   | `CITEM_MINERAL`  |
| 124 | `rock`                        | Stone                         | `CITEM_MINERAL`  |
| 125 | `iron`                        | Iron                          | `CITEM_MINERAL`  |
| 126 | `coal`                        | Coal                          | `CITEM_MINERAL`  |
| 127 | `copper`                      | Copper                        | `CITEM_MINERAL`  |
| 128 | `gold`                        | Gold                          | `CITEM_MINERAL`  |
| 129 | `aluminium`                   | Aluminum                      | `CITEM_MINERAL`  |
| 130 | `rockFlying`                  | Lightweight Rock              | `CITEM_MINERAL`  |
| 131 | `rockGaz`                     | Gas Rock                      | `CITEM_MINERAL`  |
| 132 | `crystal`                     | Crystals                      | `CITEM_MINERAL`  |
| 133 | `crystalLight`                | Light Crystals                | `CITEM_MINERAL`  |
| 134 | `crystalBlack`                | Black Crystals                | `CITEM_MINERAL`  |
| 135 | `granit`                      | Granite Rock                  | `CITEM_MINERAL`  |
| 136 | `uranium`                     | Uranium                       | `CITEM_MINERAL`  |
| 137 | `titanium`                    | Titanium                      | `CITEM_MINERAL`  |
| 138 | `lightonium`                  | Lightonium                    | `CITEM_MINERAL`  |
| 139 | `thorium`                     | Thorium                       | `CITEM_MINERAL`  |
| 140 | `sulfur`                      | Sulfur                        | `CITEM_MINERAL`  |
| 141 | `sapphire`                    | Sapphire                      | `CITEM_MINERAL`  |
| 142 | `organicRock`                 | Strange Rock                  | `CITEM_MINERAL`  |
| 143 | `organicRockHeart`            | Strange Rock Heart            | `CITEM_MINERAL`  |
| 144 | `lava`                        | Basalt                        | `CITEM_MINERAL`  |
| 145 | `lavaOld`                     | Ancient Basalt                | `CITEM_MINERAL`  |
| 146 | `diamonds`                    | Diamond                       | `CITEM_MINERAL`  |
| 147 | `organicRockDefenseLead`      | -                             | `CITEM_MINERAL`  |
| 148 | `organicRockDefense`          | Strange Rock Defense          | `CITEM_MINERAL`  |
| 149 | `wood`                        | Log                           | `CITEM_MATERIAL` |
| 150 | `woodwater`                   | Water Tree Log                | `CITEM_MATERIAL` |
| 151 | `woodSky`                     | Cactus Log                    | `CITEM_MATERIAL` |
| 152 | `woodGranit`                  | Deep Caves Log                | `CITEM_MATERIAL` |
| 153 | `deadPlant`                   | Dead Plant                    | `CITEM_MATERIAL` |
| 154 | `tree`                        | Tree Seed                     | `CITEM_MATERIAL` |
| 155 | `treePine`                    | Tree Pine Seed                | `CITEM_MATERIAL` |
| 156 | `treeWater`                   | Sea Tree Seed                 | `CITEM_MATERIAL` |
| 157 | `treeSky`                     | Giant Cactus Seed             | `CITEM_MATERIAL` |
| 158 | `treeGranit`                  | Deep Cave Tree Seed           | `CITEM_MATERIAL` |
| 159 | `bush`                        | Bush                          | `CITEM_MATERIAL` |
| 160 | `flowerBlue`                  | Blue Flower                   | `CITEM_MATERIAL` |
| 161 | `flowerWhite`                 | White Flower                  | `CITEM_MATERIAL` |
| 162 | `fernRed`                     | Red Fern                      | `CITEM_MATERIAL` |
| 163 | `waterBush`                   | Water Flower                  | `CITEM_MATERIAL` |
| 164 | `waterLight`                  | Flower of Light               | `CITEM_MATERIAL` |
| 165 | `waterCoral`                  | Coral                         | `CITEM_MATERIAL` |
| 166 | `blackGrass`                  | Black Grass                   | `CITEM_MATERIAL` |
| 167 | `blackMushroom`               | Black Mushroom                | `CITEM_MATERIAL` |
| 168 | `skyBush`                     | Small Cactus                  | `CITEM_MATERIAL` |
| 169 | `lavaFlower`                  | Lava Bush                     | `CITEM_MATERIAL` |
| 170 | `lavaPlant`                   | Lava Flower                   | `CITEM_MATERIAL` |
| 171 | `bushGranit`                  | Deep Caves Bush               | `CITEM_MATERIAL` |
| 172 | `organicHair`                 | Hairy Plant                   | `CITEM_MATERIAL` |
| 173 | `metalScrap`                  | Scrap Metal                   | `CITEM_MATERIAL` |
| 174 | `lightGem`                    | Blue Energy Gem               | `CITEM_MATERIAL` |
| 175 | `energyGem`                   | Red Energy Gem                | `CITEM_MATERIAL` |
| 176 | `darkGem`                     | Dark Energy Gem               | `CITEM_MATERIAL` |
| 177 | `dogHorn`                     | Hound Horn                    | `CITEM_MATERIAL` |
| 178 | `dogHorn3`                    | Black Hound Horn              | `CITEM_MATERIAL` |
| 179 | `moleShell`                   | Dweller Shell                 | `CITEM_MATERIAL` |
| 180 | `moleShellBlack`              | Black Dweller Shell           | `CITEM_MATERIAL` |
| 181 | `fish2Regen`                  | Piranha Regen Organ           | `CITEM_MATERIAL` |
| 182 | `fish3Regen`                  | Black Piranha Regen Organ     | `CITEM_MATERIAL` |
| 183 | `bat2Sonar`                   | Bat Sonar                     | `CITEM_MATERIAL` |
| 184 | `bat3Sonar`                   | Precise Bat Sonar             | `CITEM_MATERIAL` |
| 185 | `antShell`                    | Ant Shell                     | `CITEM_MATERIAL` |
| 186 | `sharkSkin`                   | Shark Fish Skin               | `CITEM_MATERIAL` |
| 187 | `unstableGemResidue`          | Unstable Gem Residue          | `CITEM_MATERIAL` |
| 188 | `lootDwellerLord`             | Dweller Lord Shell Spike      | `CITEM_MATERIAL` |
| 189 | `lootParticleGround`          | Small Particle Emitor         | `CITEM_MATERIAL` |
| 190 | `lootParticleBirds`           | Particle Emitor               | `CITEM_MATERIAL` |
| 191 | `lootLargeParticleBirds`      | Powerful Particle Emitor      | `CITEM_MATERIAL` |
| 192 | `lootLavaSpider`              | Lava Spider's Igniter         | `CITEM_MATERIAL` |
| 193 | `lootLavaBat`                 | Lava Bat's Igniter            | `CITEM_MATERIAL` |
| 194 | `lootMiniBalrog`              | Hell Hound's Horns            | `CITEM_MATERIAL` |
| 195 | `bloodyFlesh1`                | Radioactive Blood             | `CITEM_MATERIAL` |
| 196 | `bloodyFlesh2`                | High Radioactive Blood        | `CITEM_MATERIAL` |
| 197 | `bloodyFlesh3`                | Deadly Radioactive Blood      | `CITEM_MATERIAL` |
| 198 | `bossMadCrabSonar`            | Mad Crab Sonar                | `CITEM_MATERIAL` |
| 199 | `bossMadCrabMaterial`         | Mad Crab Material             | `CITEM_MATERIAL` |
| 200 | `masterGem`                   | Energy Master Gem             | `CITEM_MATERIAL` |
| 201 | `lootBalrog`                  | Demon's Skin                  | `CITEM_MATERIAL` |

## `CMode`

```csharp
public abstract class CMode : CDesc;
```

Defines interface for game modes and utility methods for world terrain generation.

### Fields

#### `m_gridSize`

```csharp
public int2 m_gridSize = new int2(1024, 1024);
```

Dimensions for generated world grid in cells: `x` = width (horizontal size in cells), `y` = height (vertical size in cells).
The built-in modes do not change this field's value.

You can change this field value and the game should adapt to non-standard world size but be aware that changing grid size to lower
dimensions than 1024x1024 can result in game crashes since there's many hardcoded positions (e.g. boss spawn positions) in the world that may become out of bounds
with non-default world size. 

#### `m_name`

```csharp
public string m_name = null;
```

Unique identifier for the mode.
Must be assigned to a non-`null` value in Lua initialization stage.

The directory will be created at `<My Documents>/Dig or Die/<Steam ID>/Saves/<Mode Name>` when saving is occurs.
The mode name will be stored in save file header, although never used from save file data.

#### `m_modParent`

```csharp
public string m_modParent = null;
```

Identifier for the parent mode (must be one of the mode names).
When set, the child mode reuses descriptor from the parent mode if it is not already defined by child mode. 

#### `m_isMulti`

```csharp
public bool m_isMulti = false;
```

Flag indicating whether the mode enables multiplayer functionality.
When `true`, allows other players to join the game mode.

#### `m_spriteClockYOffset`

```csharp
public int m_spriteClockYOffset = 0;
```

Vertical offset applied to the clock day counter UI.

Only the "Base Defense" mode sets this field to `20` due to day counter number overlapping with clock day/night separation line and making it hard to read.

#### `m_noPeacefulMode`

```csharp
public bool m_noPeacefulMode = false;
```

Disables the peaceful difficulty for this mode.
When `true`, hides the "Peaceful" difficulty from difficulty selection menu at the game start.
`true` in "Base Defense" mode because it doesn't make sense to have monsters disabled in this mode.

### Methods

#### `GenerateGround`

```csharp
public abstract void GenerateGround();
```

Generates the entire world terrain, including elevation layers, mineral veins, water bodies, caves, and special structures.

#### `OnNewGame`

```csharp
public abstract void OnNewGame();
```

Called after world generation is finished.

Usually sets up game state:
- Player unit spawning
- Spawning initial dead monsters
- Creating initial player items
- Creating initial metal scrap pickups

#### `CreateInitialPlayerItems`

```csharp
public abstract void CreateInitialPlayerItems(CPlayer player, bool addInInventory = false);
```

Gives the player's starting equipment based on game progression state and difficulty.

**`CModeSolo` implementation**:
- If `GVars.m_postGame` or param `m_startCheated` is `true`:
  - Clears inventory and bar items and adds to inventory:
    - 1x `gunUltimateParticlesGatling`
    - 1x `gunUltimateGrenadeLauncher`
    - 1x `miniaturizorUltimate`
    - 1x `autoBuilderUltimate`
    - 1x `ultimateJetpack`
    - 1x `ultimateBrush` (since v1.0)
    - 1x `ultimateWaterPistol` (since v1.0)
    - 1x `ultimateLavaPistol` (since v1.0)
    - 1x `ultimateSpongePistol` (since v1.0)
    - 1x `ultimateTotoroGun` (since v1.0)
    - 1x `ultimateMonstersGun` (since v1.0)
    - 1x `armorUltimate`
    - 1x `ultimateRebreather` (since v1.1)
    - 1000x `wallUltimate`
    - 1x `flashLightMK2`
- If `addInInventory` is `true`, adds to inventory:
  - 1x `gunRifle`
  - 1x `miniaturizorMK1`
  - 1x `autoBuilderMK1`
  - 10x `metalScrap`
  - 1x `flashLight` (if difficulty is "Peaceful")
- Otherwise, creates pickups:
  - `gunRifle` at 4 cells right to player's center position
  - `miniaturizorMK1` at 4.5 cells right to player's center position
  - `autoBuilderMK1` at 5.5 cells right to player's center position
  - `flashLight` at 6 cells right to player's center position (if difficulty is "Peaceful")

**`CModeDefense` implementation**:
- If `GVars.m_postGame` or param `m_startCheated` is `true`:
  - Same as the `CModeSolo` implementation
- Otherwise, adds to inventory (the `addInInventory` argument is ignored):
  - 1x `gunRifle`
  - 1x `miniaturizorMK1`
  - 1x `autoBuilderMK1`
  - 3x `turret360`
  - 10x `light`
  - 1x `flashLight` (if difficulty is "Peaceful", although it isn't intended to have this difficulty set)

#### `OnPresimulationFinished`

```csharp
public abstract void OnPresimulationFinished();
```

Runs right after world generation and initial simulation is finished.
Usually prepares crash site location.

#### `GetMonstersList`

```csharp
public abstract CUnitMonster.CDesc[] GetMonstersList(Vector2 pos);
```

Returns an array of monsters eligible to spawn at the given world position.

#### `OnJoinGame`

```csharp
public virtual void OnJoinGame();
```

Called when a player joins an existing multiplayer session.
Default implementation does nothing.

#### `OnClientJoinGame`

```csharp
public virtual void OnClientJoinGame(CPlayer player, bool alreadyRegistered);
```

Server-side callback when a client connects.
Default implementation does nothing.

`alreadyRegistered` is `true` when the player had entered current world (i.e. it's not their first time joining server).

#### `OnStartGame_FinalStep`

```csharp
public virtual void OnStartGame_FinalStep();
```

Final initialization step after all systems are loaded but before first frame update.
Default implementation does nothing.

Can be used for overriding boss zone locations.

#### `OnLoadData`

```csharp
public virtual void OnLoadData(int build);
```

Handles savegame version migration. Called right before save data loading is finished (and when world cell data is loaded).
Default implementation does nothing.

Can be used to patch world generation errors.

#### `Update`

```csharp
public virtual void Update();
```

Per-frame update logic for mode-specific systems when game is not paused.
Default implementation does nothing.

#### `OnMonsterHit`

```csharp
public virtual void OnMonsterHit(CUnitMonster cUnitMonster, CUnit attacker);
```

Called when any monster (`CUnitMonster`) takes damage.
Default implementation does nothing.

#### `GetOrganicRect`

```csharp
public virtual RectInt GetOrganicRect();
```

Defines the rectangular region where organic rocks generate. 
Default implementation returns `new RectInt(0, 0, 0, 0)`.

> [!NOTE]
> This method is not called anywhere else, except in classes' methods where it was already overridden in standard class modes.

#### `GetGenerationWater_DtDuration`

```csharp
public virtual float GetGenerationWater_DtDuration();
```

Returns simulation/world time step for initial water simulation.
Default implementation returns `2f`.

> [!NOTE]
> The number of steps is always equal to `42` regardless of the returned value.

#### `GetGenerationWater_WaterPartMult`

```csharp
public virtual float GetGenerationWater_WaterPartMult();
```

Returns factor that determines how many ticks will the rain go for initial water simulation.
Default implementation returns `1f`.

If `(tick number) < 15 * GetGenerationWater_WaterPartMult()` is `true`, when for current tick it's going to rain.

#### `GetNightSpawnMultiplier`

```csharp
public virtual float GetNightSpawnMultiplier();
```

Global multiplier applied to night-time monster spawn rates.
Default implementation returns `1f`.

#### `OnEndOfNight`

```csharp
public virtual void OnEndOfNight();
```

Called when night ends.
Default implementation does nothing.

### Protected Methods

#### `GetContent`

```csharp
protected CItem GetContent(int i, int j);
```

Returns item at cell `(i, j)`.
Simply a wrapper for `SWorld.Grid[i, j].GetContent()`.

#### `GenerateHeightLine`

```csharp
protected int[] GenerateHeightLine(int min, int max, float slopeVariability, float slopeMax, bool specialMiddleFlat = false);
```

Generates a naturalistic 1D elevation profile (Y-values per X-coordinate) using constrained random walk.

Returns array of length `SWorld.Gs.x` (world width) containing Y-coordinates for each X-position. Values clamped to `[min; max]`.

| Parameter           | Description                                                                          |
| ------------------- | ------------------------------------------------------------------------------------ |
| `min`               | Minimum allowable Y-value for the line                                               |
| `max`               | Maximum allowable Y-value for the line                                               |
| `slopeVariability`  | Magnitude of random slope changes per step (higher = rougher terrain)                |
| `slopeMax`          | Absolute maximum slope steepness                                                     |
| `specialMiddleFlat` | When `true`, flattens terrain near world center (`\|0.5 * SWorld.Gs.x - x\| < 32f`)  |

**Algorithm**:
1. Let `h` be current height of the array and `Δh` be height slope.
2. Assign `h` to random value within `[min, max)` and `Δh = 0`.
3. For each `x ∈ [0, SWorld.Gs.x)`:
   - `Δh += Random.Range(-slopeVariability, slopeVariability)`
   - Clamp `Δh` to `[-slopeMax, slopeMax]`
   - `h += Δh`
   - If `h < min` or `h > max`, invert `Δh`:
     - `Δh = -Δh`
   - Clamp `h` to `[min, max]`
   - Apply special flattening near center (`|0.5 * SWorld.Gs.x - x| < 32f`) if enabled:
     - `h = lerp(h, max + 3, 1.28 - 0.04 * |0.5 * SWorld.Gs.x - x|)`
   - Save `h` to current array position at `x`.

#### `CreateVeinsDown`

```csharp
protected void CreateVeinsDown(CItem item, RectInt r, int period, float radiusMin, float radiusMax, CSurfaceBg newBgSurface = null, bool fillWithWater = false, int yBelowEnlarge = -1);
```

Batch-generates multiple vertically descending veins (`CreateVeinDown` instances) spaced across a rectangular region.

#### `CreateVeinDown`

```csharp
protected void CreateVeinDown(CItem item, int jMin, int jMax, int iMin, int iMax, float radiusMin, float radiusMax, CSurfaceBg newBgSurface = null, bool fillWithWater = false, int yBelowEnlarge = -1);
```

Generates vertically descending vein using path tracing with boundary reflection.

| Parameter               | Description                                                              |
| ----------------------- | ------------------------------------------------------------------------ |
| `item`                  | Content to place along vein path (`null` for empty cell)                 |
| `jMin`/`jMax`           | Vertical bounds (Y-axis) for vein descent                                |
| `iMin`/`iMax`           | Horizontal bounds (X-axis) constraining lateral movement                 |
| `radiusMin`/`radiusMax` | Minimum/maximum vein thickness during descent                            |
| `newBgSurface`          | Background surface for vein interior                                     |
| `fillWithWater`         | When `true` and `item` is `null`, fills vein with water (`m_water = 2f`) |
| `yBelowEnlarge`         | Y-coordinate below which vein radius dynamically expands                 |

#### `CreateVeins_Garantee`

```csharp
protected void CreateVeins_Garantee(float nbCreatedMin, CItem item, RectInt r, int period, float lengthMax, float radiusMax, CItem itemToReplace = null, CSurfaceBg newBgSurface = null, bool skipIfBg = false);
```

TODO

#### `CreateVeins`

```csharp
protected int CreateVeins(CItem item, RectInt r, int period, float lengthMax, float radiusMax, CItem itemToReplace = null, CSurfaceBg newBgSurface = null, bool skipIfBg = false);
```

TODO

#### `CreateVeins`

```csharp
protected int CreateVeins(CItem item, int jMin, int jMax, int period, float lengthMax, float radiusMax, CItem itemToReplace = null, CSurfaceBg newBgSurface = null, int iMin = 0, int iMax = -1, bool skipIfBg = false);
```

TODO

#### `CreateCircle`

```csharp
protected int CreateCircle(CItem item, Vector2 pos, float radius, CItem itemToReplace = null, CSurfaceBg newBgSurface = null, bool fillWithWater = false);
```

TODO

## `SScreen`

```csharp
public abstract class SScreen : MonoBehaviour;
```

Abstract base class for all UI screens. All in-game screens inherit from this class.

### Fields

#### `m_screenModal`

```csharp
private static SScreen m_screenModal = null;
```
Currently active modal screen (blocks input to all other screens). Updated during `OnUpdateAll()`. Only screens with `m_isModal = true` can become modal.

#### `m_screens`

```csharp
private static List<SScreen> m_screens = new List<SScreen>();
```
Global list of all registered screens. Populated during `InitScreens()` from children of `_Screens` GameObject.

#### `m_guiRoot`

```csharp
protected CGuiBasic m_guiRoot = new CGuiBasic();
```
Root GUI container for all screen elements.
Childrens are populated during `Start()` method via reflection and calling `CGui.Init()` on each of them with `m_guiRoot` as parent GUI element.

#### `m_alpha`

```csharp
private float m_alpha = 0f;
```
Current screen opacity (0.0 = fully transparent, 1.0 = fully opaque). Managed automatically during fade transitions in `OnUpdate_Base()`.

#### `m_name`

```csharp
private string m_name = null;
```
Screen identifier (copied from GameObject name during `OnInit_Base()`). Used for debugging purposes and as unique screen id for caching meshes.

#### `m_isActive`

```csharp
private bool m_isActive = false;
```
Whether screen is logically active (receives updates). Modified via `Activate()` and `Deactivate()` methods.

#### `m_isModal`

```csharp
public bool m_isModal = false;
```
When `true`, screen blocks input to all screens (except current screen) while active.

#### `m_alphaLockEndTime`

```csharp
protected float m_alphaLockEndTime = 0f;
```
Timestamp until which fade transitions are locked.
Used to lock fade transition for 0.1 seconds when parameter `fadeDelay = true` in `Activate()` and `Deactivate()` is called.

#### `m_activationFrame`

```csharp
protected int m_activationFrame;
```
Frame number when screen was last activated (ignoring consecutive re-activations). Used by `IsInputLocked()` to block input during first frame of activation.

### Methods

#### `ReactivateAll`

```csharp
public static void ReactivateAll();
```
Re-activates all screens that were previously active (`IsActive(false) == true`).
Used after game options/controls are changed.

#### `InitScreens`

```csharp
internal static void InitScreens();
```
Initializes all screens under `_Screens` GameObject:
1. Finds the `_Screens` GameObject (`GameObject.Find("_Screens")`).
2. Iterates all childrens, gets `SScreen` component (`Transform.GetComponent<SScreen>()`) for each and adds it to `m_screens`.
3. Calls `OnInit_Base()` on each screen component.

#### `OnUpdateAll`

```csharp
internal static void OnUpdateAll();
```
Global screen update loop (called once per frame):
1. Updates all screens via `OnUpdate_Base()`.
2. Computes current modal screen (`m_screenModal`) from active modal screens.

#### `GetAlpha`

```csharp
public float GetAlpha();
```
Returns `m_alpha` field value.

#### `GetColorAlphaModified`

```csharp
public Color GetColorAlphaModified(Color c);
public Color GetColorAlphaModified(Color c, float alpha);
```
Returns color with alpha multiplied by screen's current opacity (`m_alpha`).
Second overload additionaly multiplies color's alpha with `alpha` parameter.

#### `GetName`

```csharp
public string GetName();
```
Returns `m_name` field value.

#### `IsActive`

```csharp
public bool IsActive(bool andAlphaFull = true);
```
Checks if screen is active and visually fully opaque (if `andAlphaFull` is `true`).

#### `IsInputLocked`

```csharp
public bool IsInputLocked();
```
Determines if screen should ignore input. Returns `true` if:
- Another modal screen is active (`m_screenModal != null && m_screenModal != this`)
- Screen was just activated this frame (`m_activationFrame == Time.frameCount`)
- Screen is not active (`!m_isActive`)

#### `OnInit_Base`

```csharp
public void OnInit_Base();
```
Sets `m_name` to GameObject name and calls `OnInit()`.

#### `Activate`

```csharp
public void Activate(bool fadeDelay = false);
```
Activates screen and begins fade-in:
- Sets `m_isActive` to `true`
- If `fadeDelay == true`, locks fade for 0.1 seconds
- Calls `m_guiRoot.OnActivateBase()` and then `OnActivate()`
- First activation sets `m_activationFrame` to `Time.frameCount`

#### `Deactivate`

```csharp
public void Deactivate(bool fadeDelay = true);
```
Deactivates screen and begins fade-out:
- Sets `m_isActive` to `false`
- If `fadeDelay == true`, locks fade for 0.1 seconds
- Calls `m_guiRoot.OnDeactivateBase()` and then `OnDeactivate()`

#### `OnInit`

```csharp
protected virtual void OnInit();
```
Does nothing by default. Called during `InitScreens()`.

#### `OnActivate`

```csharp
protected virtual void OnActivate();
```
Does nothing by default. Called during `Activate()`.

#### `OnDeactivate`

```csharp
protected virtual void OnDeactivate();
```
Does nothing by default. Called during `Deactivate()`.

#### `OnUpdate`

```csharp
protected virtual void OnUpdate();
```
Does nothing by default. Called during `OnUpdate_Base()` if `m_alpha > 0f` and the behavior is enabled (`Behaviour.enabled`).

#### `OnPostUpdate`

```csharp
protected virtual void OnPostUpdate();
```
Does nothing by default. Called during `OnUpdate_Base()` and always after `OnUpdate()`.

#### `Start`

```csharp
protected virtual void Start();
```
Unity lifecycle method. Performs initialization:
- Validates Steam initialization (skips if failed)
- Uses reflection to find all `CGui`-derived fields in current object.
- Calls `CGui.Init(this, m_guiRoot)` for each field.
  - If field value is `null`, logs warning.

> [!IMPORTANT]
> Every single field `CGui`-derived in current object hierarchy must be non-`null`.
