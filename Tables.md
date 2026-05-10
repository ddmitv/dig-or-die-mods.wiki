
# Tables

- [Tables](#tables)
  - [`GBullets` texture information](#gbullets-texture-information)
  - [Commands](#commands)
  - [Lua descriptors](#lua-descriptors)
  - [Plant life conditions](#plant-life-conditions)
  - [Network Messages IDs](#network-messages-ids)
  - [Items IDs](#items-ids)
  - [Background Surfaces](#background-surfaces)
  - [Units](#units)
    - [Unit Attacks](#unit-attacks)
    - [Unit Drops](#unit-drops)
  - [Bullets](#bullets)
  - [Screens](#screens)
  - [CItemCell Items](#citemcell-items)
  - [Weapons](#weapons)
  - [Defenses](#defenses)
  - [Devices](#devices)
  - [Walls](#walls)
  - [Localization strings](#localization-strings)
  - [Environments](#environments)

## `GBullets` texture information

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

## Commands

> [!NOTE]
> The command handling is done inside `SNetworkCommands.ProcessCommand` method.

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

## Lua descriptors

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

## Plant life conditions

| Name            | Min/Max altitude | Min/Max light | Min/Max water above | Min/Max water in mineral | Fire proof? | Grows on minerals         | Grow chance <br/> (no nearby plants) | Max nearby plants |
| --------------- | ---------------- | ------------- | ------------------- | ------------------------ | ----------- | ------------------------- | ------------------------------------ | ----------------- |
| dirt (grass)    | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌           |                           | 0.2%                                 |                   |
| dirtRed (grass) | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌           |                           | 0.2%                                 |                   |
| silt (grass)    | 280/1024         | 64/255        | 0.1/9               | 0.01/9                   | ❌           |                           | 0.2%                                 |                   |
| tree            | 280/1024         | 95/255        | 0/0.8               | 0.01/1                   | ❌           | `dirt`, `dirtRed`         | 0.2%                                 | 0                 |
| treePine        | 280/1024         | 95/255        | 0/0.8               | 0.01/1                   | ❌           | `dirt`                    | 0.2%                                 | 0                 |
| treeWater       | 280/1024         | 64/255        | 1.1/90              | 0.01/1                   | ❌           | `silt`                    | 0.2%                                 | 0                 |
| treeSky         | 0/1024           | 95/255        | 0/0.8               | 0/1                      | ❌           | `dirtSky`                 | 0.2%                                 | 2                 |
| treeGranit      | 0/280            | 95/255        | 0/1                 | 0/1                      | ❌           | `dirt`                    | 0.2%                                 | 2                 |
| bush            | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌           | `dirt`, `dirtRed`         | 0.2%                                 | 1                 |
| flowerBlue      | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌           | `dirt`                    | 0.2%                                 | 1                 |
| flowerWhite     | 0/1024           | 95/255        | 0/0.2               | 0.01/9                   | ❌           | `dirtBlack`               | 0.2%                                 | 1                 |
| fernRed         | 280/1024         | 95/255        | 0/1.4               | 0.01/9                   | ❌           | `dirtRed`                 | 0.2%                                 | 1                 |
| waterBush       | 280/1024         | 64/255        | 0.15/1.7            | 0.01/9                   | ❌           | `dirt`, `silt`, `dirtRed` | 0.2%                                 | 1                 |
| waterLight      | 280/1024         | 0/255         | 0.15/90             | 0.01/9                   | ❌           | `dirt`, `silt`, `dirtRed` | 0.2%                                 | 0                 |
| waterCoral      | 280/1024         | 64/255        | 1.7/90              | 0.01/9                   | ❌           | `dirt`, `silt`, `dirtRed` | 10.2%                                | 1                 |
| blackGrass      | 0/1024           | 0/25          | 0/0.2               | 0/1                      | ❌           | `dirtBlack`               | 0.2%                                 | 1                 |
| blackMushroom   | 0/1024           | 0/25          | 0/0.2               | 0/1                      | ❌           | `dirtBlack`               | 0.2%                                 | 1                 |
| skyBush         | 0/1024           | 95/255        | 0/0.2               | 0/1                      | ❌           | `dirtSky`                 | 0.2%                                 | 1                 |
| lavaFlower      | 0/1024           | 0/255         | 1/15                | 0/1                      | ✔️           | `lavaOld`                 | 0.2%                                 | 1                 |
| lavaPlant       | 0/1024           | 0/255         | 15/99               | 0/1                      | ✔️           | `lavaOld`                 | 0.2%                                 | 1                 |
| bushGranit      | 0/280            | 95/255        | 0/1                 | 0/1                      | ❌           | `dirt`                    | 0.2%                                 | 1                 |
| organicHair     | 0/1024           | 95/255        | 0/1                 | 0/1                      | ❌           | `organicRock`             | 0.2%                                 | 12                |

> [!NOTE]
> All value ranges are inclusive (i.e., the min/max altitude 0/280 means that plant can grow at y=0 **and** y=280).
>
> There is also `okIfNoGrass` and `okIfGrass`, but they are always `true` for all plants.

## Network Messages IDs

| ID                  | Message Name                           | Message Size (bytes). <br> `-1` for dynamic size |
| ------------------- | -------------------------------------- | ------------------------------------------------ |
| 1 (0x1)             | `SMessageTest`                         | 0                                                |
| 2 (0x2)             | `SMessagePing`                         | 8                                                |
| 3 (0x3)             | `SMessagePong`                         | 8                                                |
| 4 (0x4)             | `SMessageCamFormat`                    | 4                                                |
| 5 (0x5)             | `SMessagePlayerInfos`                  | -1                                               |
| 6 (0x6)             | `SMessageItemsBar`                     | 5                                                |
| 7 (0x7)             | `SMessagePlayerPos`                    | 12                                               |
| 8 (0x8)             | `SMessageMonsterChangeTarget`          | 7                                                |
| 9 (0x9)             | `SMessageUnitsPos`                     | -1                                               |
| 10 (0xA)            | `SMessageMonstersAttack`               | 6                                                |
| 11 (0xB)            | `SMessageItemUse`                      | 6                                                |
| 12 (0xC)            | `SMessageItemActivate`                 | 7                                                |
| 13 (0xD)            | `SMessageItemUpdateFlags`              | 12                                               |
| 14 (0xE)            | `SMessageDoDamage`                     | 9                                                |
| 15 (0xF)            | `SMessageRequestMasterDrone`           | 2                                                |
| 16 (0x10)           | `SMessageRequestDig`                   | 6                                                |
| 17 (0x11)           | `SMessageRequestRemoveWire`            | 4                                                |
| 18 (0x12)           | `SMessageRequestRemoveBackwall`        | 4                                                |
| 19 (0x13)           | `SMessageRequestBuildWire`             | 7                                                |
| 20 (0x14)           | `SMessageRequestBuild`                 | 6                                                |
| 21 (0x15)           | `SMessageRequestCraft`                 | 34                                               |
| 22 (0x16)           | `SMessageRequestThrow`                 | 9                                                |
| 23 (0x17)           | `SMessageRequestStormRain`             | 4                                                |
| 24 (0x18)           | `SMessageJoinMe`                       | 12                                               |
| 25 (0x19)           | `SMessageStartInfos`                   | -1                                               |
| 26 (0x1A)           | `SMessageInventory`                    | 6                                                |
| 27 (0x1B)           | `SMessageServerWorld_OnChange`         | -1                                               |
| 28 (0x1C)           | `SMessageServerWorld_Water`            | -1                                               |
| 29 (0x1D)           | `SMessagePickups`                      | -1                                               |
| 30 (0x1E)           | `SMessageSpawnUnit`                    | -1                                               |
| 31 (0x1F)           | `SMessageRemoveUnit`                   | 2                                                |
| 32 (0x20)           | `SMessageRocketChangeStep`             | 2                                                |
| 33 (0x21)           | `SMessageOneBlock`                     | 12                                               |
| 34 (0x22)           | `SMessageFireMeteor`                   | 8                                                |
| 35 (0x23)           | `SMessageChat`                         | -1                                               |
| 36-99 (0x24-0x63)   | **UNUSED**                             |                                                  |
| 100 (0x64)          | `SMessageRequestCreative_SetItem`      | 6                                                |
| 101 (0x65)          | `SMessageRequestCreative_SetBg`        | 5                                                |
| 102 (0x66)          | `SMessageRequestCreative_SpawnMonster` | 7                                                |
| 103-252 (0x67-0xFC) | **UNUSED**                             |                                                  |
| 253 (0xFD)          | `SMessagePing2`                        | 6                                                |
| 254 (0xFE)          | `SMessagePong2`                        | 6                                                |

## Items IDs

| ID  | Code Name                     | Localized Name                | C# Type                    |
| --- | ----------------------------- | ----------------------------- | -------------------------- |
| 0   |                               |                               |                            |
| 1   | `miniaturizorMK1`             | Miniaturizor                  | `CItem_Device`             |
| 2   | `miniaturizorMK2`             | Miniaturizor MK II            | `CItem_Device`             |
| 3   | `miniaturizorMK3`             | Miniaturizor MK III           | `CItem_Device`             |
| 4   | `miniaturizorMK4`             | Miniaturizor MK IV            | `CItem_Device`             |
| 5   | `miniaturizorMK5`             | Miniaturizor MK V             | `CItem_Device`             |
| 6   | `miniaturizorUltimate`        | Ultimate Miniaturizor         | `CItem_Device`             |
| 7   | `potionHp`                    | Health Potion                 | `CItem_Device`             |
| 8   | `potionHpRegen`               | Health Regeneration Potion    | `CItem_Device`             |
| 9   | `potionHpBig`                 | Large Health Potion           | `CItem_Device`             |
| 10  | `potionHpMega`                | Mega Health Potion            | `CItem_Device`             |
| 11  | `potionArmor`                 | Armor Potion                  | `CItem_Device`             |
| 12  | `potionPheromones`            | Pheromones Potion             | `CItem_Device`             |
| 13  | `potionCritics`               | Precision Potion              | `CItem_Device`             |
| 14  | `potionInvisibility`          | Invisibility Potion           | `CItem_Device`             |
| 15  | `potionSpeed`                 | Speed Potion                  | `CItem_Device`             |
| 16  | `armorMk1`                    | Dweller Armor                 | `CItem_Device`             |
| 17  | `armorMk2`                    | Black Dweller Armor           | `CItem_Device`             |
| 18  | `armorMk3`                    | Ant Armor                     | `CItem_Device`             |
| 19  | `armorUltimate`               | Ultimate Armor                | `CItem_Device`             |
| 20  | `defenseShield`               | Defense Shield                | `CItem_Device`             |
| 21  | `drone`                       | Drone                         | `CItem_Device`             |
| 22  | `droneCombat`                 | Combat Drone                  | `CItem_Device`             |
| 23  | `droneWar`                    | War Drone                     | `CItem_Device`             |
| 24  | `flashLight`                  | Flashlight                    | `CItem_Device`             |
| 25  | `minimapper`                  | Minimapper                    | `CItem_Device`             |
| 26  | `effeilGlasses`               | Eiffel Glasses                | `CItem_Device`             |
| 27  | `metalDetector`               | Rare Metals Detector          | `CItem_Device`             |
| 28  | `waterDetector`               | Water Detector                | `CItem_Device`             |
| 29  | `flashLightMK2`               | Advanced Flashlight           | `CItem_Device`             |
| 30  | `waterBreather`               | Rebreather                    | `CItem_Device`             |
| 31  | `jetpack`                     | Jetpack                       | `CItem_Device`             |
| 32  | `invisibilityDevice`          | Stealth Bracelet              | `CItem_Device`             |
| 33  | `ultimateJetpack`             | Ultimate Jetpack              | `CItem_Device`             |
| 34  | `ultimateBrush`               | Ultimate Dimensional Brush    | `CItem_Device`             |
| 35  | `ultimateRebreather`          | Ultimate Rebreather           | `CItem_Device`             |
| 36  | `gunRifle`                    | Plasma Rifle                  | `CItem_Weapon`             |
| 37  | `gunShotgun`                  | Plasma Shotgun                | `CItem_Weapon`             |
| 38  | `gunMachineGun`               | Plasma Machine Gun            | `CItem_Weapon`             |
| 39  | `gunSnipe`                    | Plasma Sniper Rifle           | `CItem_Weapon`             |
| 40  | `gunLaser`                    | Laser Gun                     | `CItem_Weapon`             |
| 41  | `gunRocket`                   | Rocket Launcher               | `CItem_Weapon`             |
| 42  | `gunZF0`                      | ZF-0                          | `CItem_Weapon`             |
| 43  | `gunMegaSnipe`                | Overcharged Plasma Gun        | `CItem_Weapon`             |
| 44  | `gunLaserGatling`             | Gatling Laser                 | `CItem_Weapon`             |
| 45  | `gunStorm`                    | Storm Gun                     | `CItem_Weapon`             |
| 46  | `gunGrenadeLaunch`            | Grenade Launcher              | `CItem_Weapon`             |
| 47  | `gunParticlesShotgun`         | Particle Shotgun              | `CItem_Weapon`             |
| 48  | `gunParticlesSniper`          | Particle Sniper Rifle         | `CItem_Weapon`             |
| 49  | `gunFlamethrower`             | Flame Thrower                 | `CItem_Weapon`             |
| 50  | `gunLightSword`               | -                             | `CItem_Weapon`             |
| 51  | `gunUltimateParticlesGatling` | Ultimate Particle Gatling     | `CItem_Weapon`             |
| 52  | `gunUltimateGrenadeLauncher`  | Ultimate Grenade Launcher     | `CItem_Weapon`             |
| 53  | `ultimateWaterPistol`         | Ultimate Water Pistol         | `CItem_Weapon`             |
| 54  | `ultimateLavaPistol`          | Ultimate Lava Pistol          | `CItem_Weapon`             |
| 55  | `ultimateSpongePistol`        | Ultimate Sponge Pistol        | `CItem_Weapon`             |
| 56  | `ultimateTotoroGun`           | Ultimate Plant Gun            | `CItem_Weapon`             |
| 57  | `ultimateMonstersGun`         | Ultimate Monster Gun          | `CItem_Weapon`             |
| 58  | `turret360`                   | Rotating Turret               | `CItem_Defense`            |
| 59  | `turretGatling`               | Gatling Turret                | `CItem_Defense`            |
| 60  | `turretReparator`             | Auto-Repair Turret            | `CItem_Defense`            |
| 61  | `turretHeavy`                 | Heavy Turret                  | `CItem_Defense`            |
| 62  | `turretMine`                  | Lightning Mine                | `CItem_Defense`            |
| 63  | `turretSpikes`                | Electrified Spikes            | `CItem_Defense`            |
| 64  | `turretReparatorMK2`          | Advanced Auto-Repair Turret   | `CItem_Defense`            |
| 65  | `turretCeiling`               | Death Pulse Turret            | `CItem_Defense`            |
| 66  | `turretLaser`                 | Laser Turret                  | `CItem_Defense`            |
| 67  | `turretTesla`                 | Tesla Turret                  | `CItem_Defense`            |
| 68  | `turretFlame`                 | Flamethrower Turret           | `CItem_Defense`            |
| 69  | `turretParticles`             | Particle Turret               | `CItem_Defense`            |
| 70  | `explosive`                   | Explosive                     | `CItem_Defense`            |
| 71  | `wallWood`                    | Wooden Wall                   | `CItem_Wall`               |
| 72  | `platform`                    | Wooden Platform               | `CItem_Wall`               |
| 73  | `wallConcrete`                | Concrete Wall                 | `CItem_Wall`               |
| 74  | `wallIronSupport`             | Iron Support                  | `CItem_Wall`               |
| 75  | `backwall`                    | Concrete Back Wall            | `CItem_Wall`               |
| 76  | `wallReinforced`              | Reinforced Concrete Wall      | `CItem_Wall`               |
| 77  | `wallDoor`                    | Armored Door                  | `CItem_Wall`               |
| 78  | `platformSteel`               | Steel Platform                | `CItem_Wall`               |
| 79  | `generatorWater`              | Hydroelectric Power Generator | `CItem_Wall`               |
| 80  | `waterPump`                   | Water Pump                    | `CItem_Wall`               |
| 81  | `wallComposite`               | Composite Wall                | `CItem_Wall`               |
| 82  | `wallCompositeSupport`        | Composite Metal Support       | `CItem_Wall`               |
| 83  | `wallCompositeLight`          | Composite Light Wall          | `CItem_Wall`               |
| 84  | `wallCompositeDoor`           | Composite Door                | `CItem_Wall`               |
| 85  | `wallUltimate`                | Ultimate Wall                 | `CItem_Wall`               |
| 86  | `autoBuilderMK1`              | Auto-Builder                  | `CItem_MachineAutoBuilder` |
| 87  | `autoBuilderMK2`              | Auto-Builder MK II            | `CItem_MachineAutoBuilder` |
| 88  | `light`                       | Lamp                          | `CItem_Machine`            |
| 89  | `autoBuilderMK3`              | Auto-Builder MK III           | `CItem_MachineAutoBuilder` |
| 90  | `lightSticky`                 | Wall Light                    | `CItem_Machine`            |
| 91  | `electricWire`                | Electric Wire                 | `CItem_MachineWire`        |
| 92  | `generatorSun`                | Solar Panel                   | `CItem_Machine`            |
| 93  | `lightSun`                    | Sun Light                     | `CItem_Machine`            |
| 94  | `teleport`                    | Teleporter                    | `CItem_MachineTeleport`    |
| 95  | `elecSwitch`                  | Toggle Switch                 | `CItem_Machine`            |
| 96  | `autoBuilderMK4`              | Auto-Builder MK IV            | `CItem_MachineAutoBuilder` |
| 97  | `autoBuilderMK5`              | Auto-Builder MK V             | `CItem_MachineAutoBuilder` |
| 98  | `elecSwitchPush`              | Push Switch                   | `CItem_Machine`            |
| 99  | `elecSwitchRelay`             | Relay Switch                  | `CItem_Machine`            |
| 100 | `elecCross`                   | Wire Crossing                 | `CItem_Machine`            |
| 101 | `elecSignal`                  | Signal Generator              | `CItem_Machine`            |
| 102 | `elecClock`                   | Clock Signal Generator        | `CItem_Machine`            |
| 103 | `elecToggle`                  | Flip-flop                     | `CItem_Machine`            |
| 104 | `elecDelay`                   | Delay Gate                    | `CItem_Machine`            |
| 105 | `elecWaterSensor`             | Water Sensor                  | `CItem_Machine`            |
| 106 | `elecProximitySensor`         | Proximity Sensor              | `CItem_Machine`            |
| 107 | `elecDistanceSensor`          | Distance Sensor               | `CItem_Machine`            |
| 108 | `elecAND`                     | AND Gate                      | `CItem_Machine`            |
| 109 | `elecOR`                      | OR Gate                       | `CItem_Machine`            |
| 110 | `elecXOR`                     | XOR Gate                      | `CItem_Machine`            |
| 111 | `elecNOT`                     | NOT Gate                      | `CItem_Machine`            |
| 112 | `elecLight`                   | Light Signal                  | `CItem_Machine`            |
| 113 | `elecAlarm`                   | Alarm Signal                  | `CItem_Machine`            |
| 114 | `reactor`                     | Thorium Reactor               | `CItem_Machine`            |
| 115 | `rocketTop`                   | Rocket Top                    | `CItem_Machine`            |
| 116 | `rocketTank`                  | Rocket Tank                   | `CItem_Machine`            |
| 117 | `rocketEngine`                | Rocket Engine                 | `CItem_Machine`            |
| 118 | `autoBuilderUltimate`         | Ultimate Auto-Builder         | `CItem_MachineAutoBuilder` |
| 119 | `dirt`                        | Dirt                          | `CItem_MineralDirt`        |
| 120 | `dirtRed`                     | Red Dirt                      | `CItem_MineralDirt`        |
| 121 | `silt`                        | Silt                          | `CItem_MineralDirt`        |
| 122 | `dirtBlack`                   | Black Dirt                    | `CItem_MineralDirt`        |
| 123 | `dirtSky`                     | Cactus Dirt                   | `CItem_MineralDirt`        |
| 124 | `rock`                        | Stone                         | `CItem_Mineral`            |
| 125 | `iron`                        | Iron                          | `CItem_Mineral`            |
| 126 | `coal`                        | Coal                          | `CItem_Mineral`            |
| 127 | `copper`                      | Copper                        | `CItem_Mineral`            |
| 128 | `gold`                        | Gold                          | `CItem_Mineral`            |
| 129 | `aluminium`                   | Aluminum                      | `CItem_Mineral`            |
| 130 | `rockFlying`                  | Lightweight Rock              | `CItem_Mineral`            |
| 131 | `rockGaz`                     | Gas Rock                      | `CItem_Mineral`            |
| 132 | `crystal`                     | Crystals                      | `CItem_Mineral`            |
| 133 | `crystalLight`                | Light Crystals                | `CItem_Mineral`            |
| 134 | `crystalBlack`                | Black Crystals                | `CItem_Mineral`            |
| 135 | `granit`                      | Granite Rock                  | `CItem_Mineral`            |
| 136 | `uranium`                     | Uranium                       | `CItem_Mineral`            |
| 137 | `titanium`                    | Titanium                      | `CItem_Mineral`            |
| 138 | `lightonium`                  | Lightonium                    | `CItem_Mineral`            |
| 139 | `thorium`                     | Thorium                       | `CItem_Mineral`            |
| 140 | `sulfur`                      | Sulfur                        | `CItem_Mineral`            |
| 141 | `sapphire`                    | Sapphire                      | `CItem_Mineral`            |
| 142 | `organicRock`                 | Strange Rock                  | `CItem_Mineral`            |
| 143 | `organicRockHeart`            | Strange Rock Heart            | `CItem_Mineral`            |
| 144 | `lava`                        | Basalt                        | `CItem_Mineral`            |
| 145 | `lavaOld`                     | Ancient Basalt                | `CItem_Mineral`            |
| 146 | `diamonds`                    | Diamond                       | `CItem_Mineral`            |
| 147 | `organicRockDefenseLead`      | -                             | `CItem_Mineral`            |
| 148 | `organicRockDefense`          | Strange Rock Defense          | `CItem_Mineral`            |
| 149 | `wood`                        | Log                           | `CItem_Material`           |
| 150 | `woodwater`                   | Water Tree Log                | `CItem_Material`           |
| 151 | `woodSky`                     | Cactus Log                    | `CItem_Material`           |
| 152 | `woodGranit`                  | Deep Caves Log                | `CItem_Material`           |
| 153 | `deadPlant`                   | Dead Plant                    | `CItem_Material`           |
| 154 | `tree`                        | Tree Seed                     | `CItem_Tree`               |
| 155 | `treePine`                    | Tree Pine Seed                | `CItem_Tree`               |
| 156 | `treeWater`                   | Sea Tree Seed                 | `CItem_Tree`               |
| 157 | `treeSky`                     | Giant Cactus Seed             | `CItem_Tree`               |
| 158 | `treeGranit`                  | Deep Cave Tree Seed           | `CItem_Tree`               |
| 159 | `bush`                        | Bush                          | `CItem_Plant`              |
| 160 | `flowerBlue`                  | Blue Flower                   | `CItem_Plant`              |
| 161 | `flowerWhite`                 | White Flower                  | `CItem_Plant`              |
| 162 | `fernRed`                     | Red Fern                      | `CItem_Plant`              |
| 163 | `waterBush`                   | Water Flower                  | `CItem_Plant`              |
| 164 | `waterLight`                  | Flower of Light               | `CItem_Plant`              |
| 165 | `waterCoral`                  | Coral                         | `CItem_Plant`              |
| 166 | `blackGrass`                  | Black Grass                   | `CItem_Plant`              |
| 167 | `blackMushroom`               | Black Mushroom                | `CItem_Plant`              |
| 168 | `skyBush`                     | Small Cactus                  | `CItem_Plant`              |
| 169 | `lavaFlower`                  | Lava Bush                     | `CItem_Plant`              |
| 170 | `lavaPlant`                   | Lava Flower                   | `CItem_Plant`              |
| 171 | `bushGranit`                  | Deep Caves Bush               | `CItem_Plant`              |
| 172 | `organicHair`                 | Hairy Plant                   | `CItem_Plant`              |
| 173 | `metalScrap`                  | Scrap Metal                   | `CItem_Material`           |
| 174 | `lightGem`                    | Blue Energy Gem               | `CItem_Material`           |
| 175 | `energyGem`                   | Red Energy Gem                | `CItem_Material`           |
| 176 | `darkGem`                     | Dark Energy Gem               | `CItem_Material`           |
| 177 | `dogHorn`                     | Hound Horn                    | `CItem_Material`           |
| 178 | `dogHorn3`                    | Black Hound Horn              | `CItem_Material`           |
| 179 | `moleShell`                   | Dweller Shell                 | `CItem_Material`           |
| 180 | `moleShellBlack`              | Black Dweller Shell           | `CItem_Material`           |
| 181 | `fish2Regen`                  | Piranha Regen Organ           | `CItem_Material`           |
| 182 | `fish3Regen`                  | Black Piranha Regen Organ     | `CItem_Material`           |
| 183 | `bat2Sonar`                   | Bat Sonar                     | `CItem_Material`           |
| 184 | `bat3Sonar`                   | Precise Bat Sonar             | `CItem_Material`           |
| 185 | `antShell`                    | Ant Shell                     | `CItem_Material`           |
| 186 | `sharkSkin`                   | Shark Fish Skin               | `CItem_Material`           |
| 187 | `unstableGemResidue`          | Unstable Gem Residue          | `CItem_Material`           |
| 188 | `lootDwellerLord`             | Dweller Lord Shell Spike      | `CItem_Material`           |
| 189 | `lootParticleGround`          | Small Particle Emitor         | `CItem_Material`           |
| 190 | `lootParticleBirds`           | Particle Emitor               | `CItem_Material`           |
| 191 | `lootLargeParticleBirds`      | Powerful Particle Emitor      | `CItem_Material`           |
| 192 | `lootLavaSpider`              | Lava Spider's Igniter         | `CItem_Material`           |
| 193 | `lootLavaBat`                 | Lava Bat's Igniter            | `CItem_Material`           |
| 194 | `lootMiniBalrog`              | Hell Hound's Horns            | `CItem_Material`           |
| 195 | `bloodyFlesh1`                | Radioactive Blood             | `CItem_Material`           |
| 196 | `bloodyFlesh2`                | High Radioactive Blood        | `CItem_Material`           |
| 197 | `bloodyFlesh3`                | Deadly Radioactive Blood      | `CItem_Material`           |
| 198 | `bossMadCrabSonar`            | Mad Crab Sonar                | `CItem_Material`           |
| 199 | `bossMadCrabMaterial`         | Mad Crab Material             | `CItem_Material`           |
| 200 | `masterGem`                   | Energy Master Gem             | `CItem_Material`           |
| 201 | `lootBalrog`                  | Demon's Skin                  | `CItem_Material`           |

## Background Surfaces

> [!NOTE]
> ID 0 is used for background-less cell state.

| ID  | Name        | Color     | `Flag_BgSurface` bits |
| --- | ----------- | --------- | --------------------- |
| 0   |             |           | `000`                 |
| 1   | `bgDirt`    | `#5B4B3B` | `001`                 |
| 2   | `bgRock`    | `#383B46` | `010`                 |
| 3   | `bgGranit`  | `#2A2A30` | `011`                 |
| 4   | `bgCrystal` | `#53808E` | `100`                 |
| 5   | `bgLava`    | `#393939` | `101`                 |
| 6   | `bgOrganic` | `#330F0E` | `110`                 |

## Units

> [!NOTE]
> Note that some characteristics may be multiplied with some coeficient.
> For example, monster HP is multiplied by difficulty factor and number of players in lobby factor

| ID  | Code Name          | Tier | Speed | HP    | Armor | Size       | Emit Light | Regen Speed | Can Dive? | Immune To Fire? | Skip Cols On Platforms? | Spawn Priority? |
| --- | ------------------ | ---- | ----- | ----- | ----- | ---------- | ---------- | ----------- | --------- | --------------- | ----------------------- | --------------- |
| 1   | `player`           | -1   | 5     | 50    | 0     | (0.6, 0.8) | #000000    | 0.005       | ❌         | ❌               | ❌                       | ✔️               |
| 2   | `playerLocal`      | -1   | 5     | 50    | 0     | (0.6, 0.8) | #000000    | 0.005       | ❌         | ❌               | ❌                       | ✔️               |
| 3   | `defense`          | -1   | 5     | 10    | 0     | (0.0, 0.0) | #000000    | 0           | ❌         | ❌               | ❌                       | ❌               |
| 4   | `drone`            | -1   | 8     | 200   | 2     | (0.3, 0.3) | #000000    | 0           | ❌         | ❌               | ✔️                       | ❌               |
| 5   | `droneCombat`      | -1   | 8     | 300   | 4     | (0.4, 0.4) | #000000    | 0           | ❌         | ❌               | ✔️                       | ❌               |
| 6   | `droneWar`         | -1   | 8     | 400   | 6     | (0.6, 0.6) | #000000    | 0           | ❌         | ❌               | ✔️                       | ❌               |
| 7   | `hound`            | 1    | 4     | 10    | 0     | (0.8, 0.5) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 8   | `firefly`          | 1    | 2     | 10    | 0     | (0.5, 0.8) | #3FDDFF    | 0.02        | ❌         | ❌               | ❌                       | ❌               |
| 9   | `fireflyRed`       | 2    | 2     | 50    | 0     | (0.5, 0.8) | #FAD5CE    | 0.02        | ❌         | ❌               | ❌                       | ❌               |
| 10  | `dweller`          | 2    | 2     | 35    | 2     | (0.8, 0.5) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 11  | `fish`             | 2    | 1.5   | 35    | 2     | (0.8, 0.7) | #000000    | 0.3         | ✔️         | ❌               | ❌                       | ❌               |
| 12  | `bat`              | 2    | 7     | 50    | 0     | (0.5, 0.8) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 13  | `houndBlack`       | 3    | 4     | 85    | 0     | (0.8, 0.5) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 14  | `fireflyBlack`     | 3    | 2     | 100   | 0     | (0.6, 0.9) | #A2A2A2    | 0.02        | ❌         | ❌               | ❌                       | ❌               |
| 15  | `dwellerBlack`     | 3    | 2.5   | 70    | 3     | (0.8, 0.5) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 16  | `fishBlack`        | 3    | 1.5   | 60    | 3     | (0.8, 0.7) | #000000    | 0.3         | ✔️         | ❌               | ❌                       | ❌               |
| 17  | `batBlack`         | 3    | 7     | 100   | 0     | (0.5, 0.8) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 18  | `bossMadCrab`      | 3    | 2     | 3000  | 6     | (3.8, 4.8) | #000000    | 0.003       | ❌         | ❌               | ✔️                       | ✔️               |
| 19  | `shark`            | 4    | 4.5   | 120   | 2     | (0.8, 0.5) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 20  | `fireflyExplosive` | 4    | 4     | 120   | 0     | (0.7, 0.8) | #3FDDFF    | 0.02        | ❌         | ❌               | ❌                       | ❌               |
| 21  | `antClose`         | 4    | 4     | 200   | 4     | (0.7, 0.7) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 22  | `antDist`          | 4    | 3.5   | 200   | 2     | (0.7, 0.7) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 23  | `bossFirefly`      | 4    | 2     | 5000  | 0     | (3.8, 3.8) | #3FDDFF    | 0.003       | ❌         | ❌               | ✔️                       | ✔️               |
| 24  | `bossDweller`      | 4    | 2     | 4000  | 10    | (5.0, 3.0) | #000000    | 0.003       | ❌         | ✔️               | ✔️                       | ✔️               |
| 25  | `lavaAnt`          | 5    | 4     | 300   | 0     | (0.7, 0.7) | #000000    | 0.02        | ✔️         | ✔️               | ❌                       | ❌               |
| 26  | `lavaBat`          | 5    | 5     | 400   | 0     | (0.5, 0.8) | #000000    | 0.02        | ✔️         | ✔️               | ❌                       | ❌               |
| 27  | `particleGround`   | 5    | 2.5   | 400   | 5     | (0.8, 0.5) | #000000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 28  | `particleBird`     | 5    | 2     | 300   | 5     | (0.6, 0.9) | #000000    | 0.02        | ❌         | ❌               | ❌                       | ❌               |
| 29  | `particleBird2`    | 5    | 2     | 400   | 7     | (0.6, 0.9) | #000000    | 0.02        | ❌         | ❌               | ❌                       | ❌               |
| 30  | `balrogMini`       | 5    | 4     | 500   | 5     | (0.8, 0.5) | #AA0000    | 0.02        | ✔️         | ❌               | ❌                       | ❌               |
| 31  | `bossBalrog`       | 5    | 8     | 10000 | 10    | (2.8, 5.8) | #000000    | 0.003       | ❌         | ✔️               | ✔️                       | ✔️               |
| 32  | `bossBalrog2`      | 5    | 8     | 13000 | 15    | (2.8, 5.8) | #000000    | 0.003       | ❌         | ✔️               | ✔️                       | ✔️               |

### Unit Attacks

| ID  | Code Name          | Range | Damage | Nb Attacks | Cooldown | Knockback Own | Knockback Target | Bullet Type      | Sound Name            |
| --- | ------------------ | ----- | ------ | ---------- | -------- | ------------- | ---------------- | ---------------- | --------------------- |
| 5   | `droneCombat`      | 10    | 30     | 1          | 1        | 0             | 0                | `laserDrone`     | "laser"                 |
| 6   | `droneWar`         | 10    | 40     | 1          | 0.5      | 0             | 0                | `laserDrone`     | "laser"                 |
| 7   | `hound`            | 0     | 4      | 1          | 1        | 0             | 10               |                  | "hound"                 |
| 8   | `firefly`          | 6     | 6      | 1          | 1        | 1             | 5                | `firefly`        | "firefly"               |
| 9   | `fireflyRed`       | 7     | 6      | 3          | 1        | 1             | 5                | `firefly`        | "firefly"               |
| 10  | `dweller`          | 6     | 6      | 1          | 1        | 0             | 10               | `dweller`        | "dweller"               |
| 11  | `fish`             | 0     | 8      | 1          | 1        | 2             | 10               |                  | "fish"                  |
| 12  | `bat`              | 0     | 10     | 1          | 0.7      | 2             | 5                |                  | "monsterBat"            |
| 13  | `houndBlack`       | 0     | 10     | 1          | 1        | 0             | 10               |                  | "hound"                 |
| 14  | `fireflyBlack`     | 8     | 6      | 5          | 1        | 1             | 5                | `firefly`        | "firefly"               |
| 15  | `dwellerBlack`     | 7     | 6      | 3          | 1.2      | 0             | 10               | `dweller`        | "dweller"               |
| 16  | `fishBlack`        | 0     | 15     | 1          | 1        | 2             | 10               |                  | "fish"                  |
| 17  | `batBlack`         | 0     | 10     | 1          | 0.7      | 2             | 5                |                  | "monsterBat"            |
| 18  | `bossMadCrab`      | 2     | 30     | 1          | 1        | 0             | 20               |                  | "bossCrab"              |
| 19  | `shark`            | 0     | 15     | 1          | 0.6      | 2             | 5                |                  | "fish"                  |
| 20  | `fireflyExplosive` | 1     | 50     | 0          | 99       | 0             | 0                |                  | "birdBomb"              |
| 21  | `antClose`         | 0     | 20     | 1          | 0.8      | 2             | 10               |                  | "ant"                   |
| 22  | `antDist`          | 3     | 20     | 1          | 0.5      | 2             | 5                | `dweller`        | "ant"                   |
| 23  | `bossFirefly`      | 27    | 12     | 3          | 1.5      | 0             | 5                | `firefly`        | "firefly"               |
| 24  | `bossDweller`      | 30    | 20     | 1          | 1        | 0             | 20               | `dwellerBig`     | "dwellerBoss"           |
| 25  | `lavaAnt`          | 5     | 15     | 1          | 1        | 2             | 10               | `fireballSmall`  | "spiders"               |
| 26  | `lavaBat`          | 5     | 15     | 1          | 0.7      | 2             | 10               | `fireballBig`    | "spiders"               |
| 27  | `particleGround`   | 5     | 10     | 1          | 0.5      | 0             | 10               | `particleSmall`  | "monsterParticleGround" |
| 28  | `particleBird`     | 8     | 20     | 1          | 1.5      | 1             | 10               | `particleMedium` | "monsterParticle"       |
| 29  | `particleBird2`    | 8     | 30     | 1          | 1.5      | 1             | 10               | `particleMedium` | "monsterParticle"       |
| 30  | `balrogMini`       | 0     | 20     | 1          | 1        | 0             | 10               |                  | "miniBalrog"            |
| 31  | `bossBalrog`       | 40    | 15     | 3          | 2        | 0             | 20               | `fireballBig`    | "spiders"               |
| 32  | `bossBalrog2`      | 40    | 15     | 5          | 1.5      | 0             | 20               | `fireballBig`    | "spiders"               |

### Unit Drops

| ID  | Code Name          | Loot Drops                                                         |
| --- | ------------------ | ------------------------------------------------------------------ |
| 7   | `hound`            | `dogHorn` (`177`) 50%                                              |
| 8   | `firefly`          | `lightGem` (`174`) 30%                                             |
| 9   | `fireflyRed`       | `energyGem` (`175`) 30%                                            |
| 10  | `dweller`          | `moleShell` (`179`) 30%                                            |
| 11  | `fish`             | `fish2Regen` (`181`) 30%                                           |
| 12  | `bat`              | `bat2Sonar` (`183`) 30%                                            |
| 13  | `houndBlack`       | `dogHorn3` (`178`) 50%                                             |
| 14  | `fireflyBlack`     | `darkGem` (`176`) 30%                                              |
| 15  | `dwellerBlack`     | `moleShellBlack` (`180`) 30%                                       |
| 16  | `fishBlack`        | `fish3Regen` (`182`) 30%                                           |
| 17  | `batBlack`         | `bat3Sonar` (`184`) 30%                                            |
| 18  | `bossMadCrab`      | `bossMadCrabSonar` (`198`) x1,<br>`bossMadCrabMaterial` (`199`) x1 |
| 19  | `shark`            | `sharkSkin` (`186`) 30%                                            |
| 20  | `fireflyExplosive` | `unstableGemResidue` (`187`) 30%                                   |
| 21  | `antClose`         | `antShell` (`185`) 30%                                             |
| 23  | `bossFirefly`      | `masterGem` (`200`) x1                                             |
| 24  | `bossDweller`      | `lootDwellerLord` (`188`) x1                                       |
| 25  | `lavaAnt`          | `lootLavaSpider` (`192`) 30%                                       |
| 26  | `lavaBat`          | `lootLavaBat` (`193`) 30%                                          |
| 27  | `particleGround`   | `lootParticleGround` (`189`) 30%                                   |
| 28  | `particleBird`     | `lootParticleBirds` (`190`) 30%                                    |
| 29  | `particleBird2`    | `lootLargeParticleBirds` (`191`) 30%                               |
| 30  | `balrogMini`       | `lootMiniBalrog` (`194`) 30%                                       |
| 31  | `bossBalrog`       | `lootBalrog` (`201`) x1,<br>`sapphire` (`141`) x7                  |
| 32  | `bossBalrog2`      | `lootBalrog` (`201`) x1,<br>`sapphire` (`141`) x14                 |

## Bullets

> [!NOTE]
> - Radius - size of bullet's collision
> - Speed Start and Speed End - bullet's speed is calculated by interpolating start and end speeds by distance traveled

| Name                  | Radius | Dispersion Angle | Speed Start | Speed End | Light (HEX) | Go Through Enemies? | Trail? | Smoke? | Pierce Armor? | Explosion Radius | Inflame? | Grenade Y Speed | Lava Quantity | Explosion Set Fire? | Explosion Max Block Hp | Critics Rate |
| --------------------- | ------ | ---------------- | ----------- | --------- | ----------- | ------------------- | ------ | ------ | ------------- | ---------------- | -------- | --------------- | ------------- | ------------------- | ---------------------- | ------------ |
| `plasma`              | 0.25   | 0π               | 30          | 20        | #AD52CE     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `shotgun`             | 0.25   | 0.7π (40.107°)   | 35          | 15        | #AD52CE     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `snipe`               | 0.25   | 0π               | 50          | 40        | #AD52CE     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 25%          |
| `laser`               | 0.15   | 0.05π (2.865°)   | 35          | 35        | #FF5656     | ✔️                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `laserDrone`          | 0.15   | 0π               | 35          | 35        | #FF5656     | ✔️                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `rocket`              | 0.3    | 0.1π (5.73°)     | 20          | 30        | #CFCFCF     | ❌                   | ❌      | ✔️      | ❌             | 4                | ❌        | 0               | 0             | ❌                   | 0                      | 5%           |
| `megasnipe`           | 0.35   | 0π               | 50          | 40        | #AD52CE     | ✔️                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `zf0bullet`           | 0.15   | 0.1π (5.73°)     | 30          | 20        | #CFCFCF     | ❌                   | ✔️      | ❌      | ✔️             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `laserGatling`        | 0.15   | 0.15π (8.594°)   | 35          | 35        | #FF5656     | ✔️                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `grenade`             | 0.3    | 0π               | 30          | 10        | #000000     | ❌                   | ❌      | ❌      | ❌             | 4                | ❌        | -40             | 0             | ❌                   | 350                    | 5%           |
| `grenadeUltimate`     | 0.3    | 0π               | 30          | 10        | #000000     | ❌                   | ❌      | ❌      | ❌             | 4                | ❌        | -40             | 0             | ❌                   | -1                     | 5%           |
| `particlesShotgun`    | 0.35   | 0.7π (40.107°)   | 35          | 15        | #7BFFDF     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `particlesSnipTurret` | 0.45   | 0π               | 30          | 20        | #7BFFDF     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `particlesSnip`       | 0.45   | 0π               | 30          | 20        | #7BFFDF     | ✔️                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `flamethrower`        | 0.5    | 0.1π (5.73°)     | 25          | 15        | #FDEB75     | ✔️                   | ❌      | ❌      | ✔️             | 0                | ✔️        | 0               | 0             | ❌                   | -1                     | 5%           |
| `defenses`            | 0.2    | 0.1π (5.73°)     | 30          | 20        | #000000     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `firefly`             | 0.1    | 0.1π (5.73°)     | 8           | 6         | #D7F0FE     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `dweller`             | 0.1    | 0.1π (5.73°)     | 10          | 8         | #000000     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `dwellerBig`          | 0.3    | 0.1π (5.73°)     | 10          | 8         | #000000     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `particleSmall`       | 0.15   | 0.1π (5.73°)     | 10          | 8         | #7BFFDF     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `particleMedium`      | 0.3    | 0.1π (5.73°)     | 10          | 8         | #7BFFDF     | ❌                   | ❌      | ❌      | ❌             | 0                | ❌        | 0               | 0             | ❌                   | -1                     | 5%           |
| `fireballSmall`       | 0.15   | 0.1π (5.73°)     | 10          | 8         | #FF9D4E     | ❌                   | ❌      | ❌      | ❌             | 0                | ✔️        | 0               | 0             | ❌                   | -1                     | 5%           |
| `fireballBig`         | 0.3    | 0.1π (5.73°)     | 10          | 8         | #FF9D4E     | ❌                   | ❌      | ❌      | ❌             | 3                | ✔️        | 0               | 0             | ❌                   | -1                     | 5%           |
| `grenadeLava`         | 0.4    | 0π               | 25          | 20        | #FF9D4E     | ❌                   | ❌      | ❌      | ❌             | 4                | ❌        | -12             | 0.5           | ❌                   | -1                     | 5%           |
| `meteor`              | 0.4    | 0π               | 15          | 15        | #FF9D4E     | ❌                   | ❌      | ❌      | ❌             | 2                | ❌        | 0               | 0             | ✔️                   | -1                     | 5%           |

## Screens

> [!IMPORTANT]
> The rendering order of the screens is preserved in the table.
> **Note that the numeric prefixes do not determine order** and are purely visual.

| Name                           | Modal? |
| ------------------------------ | ------ |
| `1_SScreenHudChat`             | ❌      |
| `2_SScreenHudWorld`            | ❌      |
| `3_SScreenInventory`           | ❌      |
| `4_SScreenCrafting`            | ❌      |
| `5_SScreenHud`                 | ❌      |
| `6_SScreenHudNetwork`          | ❌      |
| `7_SScreenMessages`            | ❌      |
| `20_SScreenHome`               | ❌      |
| `8_SScreenCharacter`           | ❌      |
| `22_SScreenLauncher`           | ❌      |
| `30_SScreenPause`              | ✔️      |
| `31_SScreenOptions`            | ✔️      |
| `32_SScreenControls`           | ✔️      |
| `36_SScreenChooseDifficulty`   | ✔️      |
| `37_SScreenHelp`               | ✔️      |
| `38_SScreenLobbies`            | ✔️      |
| `39_SScreenChooseMultiOptions` | ✔️      |
| `50_SScreenSave`               | ✔️      |
| `58_SScreenTooltip`            | ❌      |
| `59_SScreenPopup`              | ✔️      |
| `80_SScreenLoading`            | ✔️      |
| `90_SScreenCredits`            | ✔️      |
| `100_SScreenDebug`             | ❌      |

## CItemCell Items

| ID  | Name                     | HP   | Color     | Anchor              | Special Properties                                                              |
| --- | ------------------------ | ---- | --------- | ------------------- | ------------------------------------------------------------------------------- |
| 58  | `turret360`              | 25   | `#878787` | `Everyside_Small`   |                                                                                 |
| 59  | `turretGatling`          | 75   | `#878787` | `Bottom_Small`      | modeChangeable=`True`, reversable=`True`                                        |
| 60  | `turretReparator`        | 75   | `#878787` | `Everyside_Small`   |                                                                                 |
| 61  | `turretHeavy`            | 150  | `#878787` | `Everyside_Small`   |                                                                                 |
| 62  | `turretMine`             | 150  | `#878787` | `Bottom_Small`      | light=`#94608F`                                                                 |
| 63  | `turretSpikes`           | 150  | `#878787` | `Bottom_Small`      | electricValue=`-1`, outletFlags=`0b1`, light=`#94608F`                          |
| 64  | `turretReparatorMK2`     | 150  | `#878787` | `Bottom_Small`      | electricValue=`-1`, outletFlags=`0b1`, light=`#9D9E6E`                          |
| 65  | `turretCeiling`          | 250  | `#878787` | `Top_Small`         |                                                                                 |
| 66  | `turretLaser`            | 250  | `#878787` | `Bottom_Small`      | modeChangeable=`True`, reversable=`True`                                        |
| 67  | `turretTesla`            | 250  | `#878787` | `Bottom_Small`      | electricValue=`-3`, outletFlags=`0b1`, light=`#94608F`                          |
| 68  | `turretFlame`            | 400  | `#878787` | `Everyside_Small`   |                                                                                 |
| 69  | `turretParticles`        | 250  | `#878787` | `Everyside_Small`   |                                                                                 |
| 70  | `explosive`              | 250  | `#878787` | `Bottom_Small`      | activable=`True`                                                                |
| 71  | `wallWood`               | 50   | `#BA683C` | `Everywhere_Big`    |                                                                                 |
| 72  | `platform`               | 50   | `#BA683C` | `LeftRightBack_Big` |                                                                                 |
| 73  | `wallConcrete`           | 150  | `#C0BDB5` | `Everywhere_Big`    |                                                                                 |
| 74  | `wallIronSupport`        | 150  | `#B0BAC1` | `Everywhere_Big`    |                                                                                 |
| 75  | `backwall`               | 75   | `#7D7B74` | `Special`           |                                                                                 |
| 76  | `wallReinforced`         | 300  | `#ABA8A2` | `Everywhere_Big`    |                                                                                 |
| 77  | `wallDoor`               | 300  | `#BFC8CA` | `Everywhere_Big`    | activable=`True`, electricValue=`-255`, outletFlags=`0b10`                      |
| 78  | `platformSteel`          | 50   | `#BFC8CA` | `LeftRightBack_Big` |                                                                                 |
| 79  | `generatorWater`         | 300  | `#D08417` | `Everywhere_Big`    | electricValue=`50`, outletFlags=`0b1`, variablePower=`True`                     |
| 80  | `waterPump`              | 300  | `#D08417` | `Everywhere_Big`    | modeChangeable=`True`, reversable=`True`, electricValue=`-4`, outletFlags=`0b1` |
| 81  | `wallComposite`          | 500  | `#B6B5BF` | `Everywhere_Big`    |                                                                                 |
| 82  | `wallCompositeSupport`   | 400  | `#BFC8CA` | `Everywhere_Big`    |                                                                                 |
| 83  | `wallCompositeLight`     | 500  | `#B8BEC2` | `Everywhere_Big`    |                                                                                 |
| 84  | `wallCompositeDoor`      | 500  | `#BFC8CA` | `Everywhere_Big`    | activable=`True`, electricValue=`-255`, outletFlags=`0b10`                      |
| 85  | `wallUltimate`           | 1000 | `#B6B5BF` | `Everywhere_Big`    |                                                                                 |
| 86  | `autoBuilderMK1`         | 50   | `#989898` | `Bottom_Small`      | activable=`True`, light=`#646446`                                               |
| 87  | `autoBuilderMK2`         | 50   | `#989898` | `Bottom_Small`      | activable=`True`, light=`#646446`                                               |
| 88  | `light`                  | 30   | `#989898` | `Bottom_Small`      | light=`#96965F`                                                                 |
| 89  | `autoBuilderMK3`         | 50   | `#989898` | `Bottom_Small`      | activable=`True`, light=`#646446`                                               |
| 90  | `lightSticky`            | 100  | `#989898` | `Everywhere_Small`  | light=`#96965F`                                                                 |
| 91  | `electricWire`           | 0    | `#989898` | `Special`           |                                                                                 |
| 92  | `generatorSun`           | 100  | `#989898` | `Bottom_Small`      | electricValue=`1`, outletFlags=`0b1`                                            |
| 93  | `lightSun`               | 100  | `#989898` | `Top_Small`         | electricValue=`-1`, outletFlags=`0b10`, light=`#8C8C8C`                         |
| 94  | `teleport`               | 100  | `#989898` | `Bottom_Small`      | activable=`True`, electricValue=`-3`, outletFlags=`0b1`, light=`#82ACA0`        |
| 95  | `elecSwitch`             | 100  | `#989898` | `Back_Small`        | activable=`True`, outletFlags=`0b11`                                            |
| 96  | `autoBuilderMK4`         | 50   | `#989898` | `Bottom_Small`      | activable=`True`, light=`#646446`                                               |
| 97  | `autoBuilderMK5`         | 50   | `#989898` | `Bottom_Small`      | activable=`True`, light=`#646446`                                               |
| 98  | `elecSwitchPush`         | 100  | `#989898` | `Back_Small`        | activable=`True`, outletFlags=`0b11`                                            |
| 99  | `elecSwitchRelay`        | 100  | `#989898` | `Back_Small`        | outletFlags=`0b1011`                                                            |
| 100 | `elecCross`              | 100  | `#989898` | `Back_Small`        | outletFlags=`0b1111`, fireProof=`True`                                          |
| 101 | `elecSignal`             | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1`                                          |
| 102 | `elecClock`              | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1`                                          |
| 103 | `elecToggle`             | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1001`                                       |
| 104 | `elecDelay`              | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1001`                                       |
| 105 | `elecWaterSensor`        | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1`, fireProof=`True`                        |
| 106 | `elecProximitySensor`    | 100  | `#989898` | `Back_Small`        | activable=`True`, electricValue=`255`, outletFlags=`0b1`, fireProof=`True`      |
| 107 | `elecDistanceSensor`     | 100  | `#989898` | `Back_Small`        | activable=`True`, electricValue=`255`, outletFlags=`0b1`, fireProof=`True`      |
| 108 | `elecAND`                | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1101`                                       |
| 109 | `elecOR`                 | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1101`                                       |
| 110 | `elecXOR`                | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1101`                                       |
| 111 | `elecNOT`                | 100  | `#989898` | `Back_Small`        | electricValue=`255`, outletFlags=`0b1001`                                       |
| 112 | `elecLight`              | 100  | `#989898` | `Back_Small`        | electricValue=`-255`, outletFlags=`0b10`, light=`#FF0000`                       |
| 113 | `elecAlarm`              | 100  | `#989898` | `Back_Small`        | electricValue=`-255`, outletFlags=`0b10`, light=`#FF0000`                       |
| 114 | `reactor`                | 100  | `#989898` | `Bottom_Small`      | electricValue=`5`, outletFlags=`0b1`, light=`#8481A7`                           |
| 115 | `rocketTop`              | 100  | `#989898` | `Special`           | activable=`True`                                                                |
| 116 | `rocketTank`             | 100  | `#989898` | `Special`           |                                                                                 |
| 117 | `rocketEngine`           | 100  | `#989898` | `Bottom_Small`      |                                                                                 |
| 118 | `autoBuilderUltimate`    | 50   | `#989898` | `Bottom_Small`      | activable=`True`, light=`#646446`                                               |
| 119 | `dirt`                   | 30   | `#8F6F4F` | `Special`           |                                                                                 |
| 120 | `dirtRed`                | 30   | `#B65E40` | `Special`           |                                                                                 |
| 121 | `silt`                   | 30   | `#B4964A` | `Special`           |                                                                                 |
| 122 | `dirtBlack`              | 30   | `#35322F` | `Special`           |                                                                                 |
| 123 | `dirtSky`                | 30   | `#50877A` | `Special`           |                                                                                 |
| 124 | `rock`                   | 120  | `#6E717C` | `NotPlacable`       |                                                                                 |
| 125 | `iron`                   | 120  | `#CCAB97` | `NotPlacable`       |                                                                                 |
| 126 | `coal`                   | 140  | `#303A45` | `NotPlacable`       |                                                                                 |
| 127 | `copper`                 | 140  | `#E98A50` | `NotPlacable`       |                                                                                 |
| 128 | `gold`                   | 140  | `#F6DF95` | `NotPlacable`       |                                                                                 |
| 129 | `aluminium`              | 250  | `#DDDDDD` | `NotPlacable`       |                                                                                 |
| 130 | `rockFlying`             | 250  | `#9BBAC4` | `NotPlacable`       |                                                                                 |
| 131 | `rockGaz`                | 250  | `#CFF4F2` | `NotPlacable`       |                                                                                 |
| 132 | `crystal`                | 400  | `#90DFF2` | `NotPlacable`       |                                                                                 |
| 133 | `crystalLight`           | 400  | `#CCF5FA` | `NotPlacable`       | light=`#7CB3B4`                                                                 |
| 134 | `crystalBlack`           | 400  | `#575757` | `NotPlacable`       |                                                                                 |
| 135 | `granit`                 | 400  | `#63626D` | `NotPlacable`       |                                                                                 |
| 136 | `uranium`                | 400  | `#B4F1E1` | `NotPlacable`       |                                                                                 |
| 137 | `titanium`               | 600  | `#E5E5E5` | `NotPlacable`       |                                                                                 |
| 138 | `lightonium`             | 600  | `#DDDDDD` | `NotPlacable`       | light=`#DDDDDD`                                                                 |
| 139 | `thorium`                | 600  | `#E349FA` | `NotPlacable`       |                                                                                 |
| 140 | `sulfur`                 | 600  | `#FEF7B4` | `NotPlacable`       |                                                                                 |
| 141 | `sapphire`               | 600  | `#413ECA` | `NotPlacable`       | light=`#453060`                                                                 |
| 142 | `organicRock`            | 600  | `#70201E` | `NotPlacable`       |                                                                                 |
| 143 | `organicRockHeart`       | 600  | `#A3283B` | `NotPlacable`       | light=`#660000`                                                                 |
| 144 | `lava`                   | 600  | `#4D4C4C` | `NotPlacable`       |                                                                                 |
| 145 | `lavaOld`                | 1000 | `#5C5B5B` | `NotPlacable`       |                                                                                 |
| 146 | `diamonds`               | 1000 | `#E68C8C` | `NotPlacable`       |                                                                                 |
| 147 | `organicRockDefenseLead` | 1000 | `#FEFEFE` | `NotPlacable`       | light=`#555555`                                                                 |
| 148 | `organicRockDefense`     | 1000 | `#FEFEFE` | `NotPlacable`       | light=`#555555`                                                                 |
| 149 | `wood`                   | 50   | `#BA6837` | `NotPlacable`       |                                                                                 |
| 150 | `woodwater`              | 50   | `#BA6837` | `NotPlacable`       |                                                                                 |
| 151 | `woodSky`                | 50   | `#65DABE` | `NotPlacable`       |                                                                                 |
| 152 | `woodGranit`             | 50   | `#65DABE` | `NotPlacable`       |                                                                                 |
| 153 | `deadPlant`              | 50   | `#7C7C7C` | `NotPlacable`       |                                                                                 |
| 154 | `tree`                   | 50   | `#9F5C2A` | `Special`           |                                                                                 |
| 155 | `treePine`               | 50   | `#9F5C2A` | `Special`           |                                                                                 |
| 156 | `treeWater`              | 50   | `#E5512D` | `Special`           |                                                                                 |
| 157 | `treeSky`                | 50   | `#59D0AF` | `Special`           |                                                                                 |
| 158 | `treeGranit`             | 50   | `#28719E` | `Special`           |                                                                                 |
| 159 | `bush`                   | 30   | `#F1C516` | `Special`           |                                                                                 |
| 160 | `flowerBlue`             | 30   | `#5CA6FE` | `Special`           |                                                                                 |
| 161 | `flowerWhite`            | 30   | `#D7D7D7` | `Special`           |                                                                                 |
| 162 | `fernRed`                | 30   | `#F94343` | `Special`           |                                                                                 |
| 163 | `waterBush`              | 30   | `#E22B13` | `Special`           |                                                                                 |
| 164 | `waterLight`             | 30   | `#FEC365` | `Special`           | light=`#A09464`                                                                 |
| 165 | `waterCoral`             | 30   | `#F16748` | `Special`           |                                                                                 |
| 166 | `blackGrass`             | 7    | `#453C37` | `Special`           |                                                                                 |
| 167 | `blackMushroom`          | 7    | `#342923` | `Special`           |                                                                                 |
| 168 | `skyBush`                | 30   | `#1E5F8C` | `Special`           |                                                                                 |
| 169 | `lavaFlower`             | 30   | `#F14D1C` | `Special`           | fireProof=`True`                                                                |
| 170 | `lavaPlant`              | 30   | `#CB4103` | `Special`           | fireProof=`True`                                                                |
| 171 | `bushGranit`             | 30   | `#195683` | `Special`           |                                                                                 |
| 172 | `organicHair`            | 30   | `#84644F` | `Special`           |                                                                                 |
| 173 | `metalScrap`             | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 174 | `lightGem`               | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 175 | `energyGem`              | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 176 | `darkGem`                | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 177 | `dogHorn`                | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 178 | `dogHorn3`               | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 179 | `moleShell`              | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 180 | `moleShellBlack`         | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 181 | `fish2Regen`             | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 182 | `fish3Regen`             | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 183 | `bat2Sonar`              | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 184 | `bat3Sonar`              | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 185 | `antShell`               | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 186 | `sharkSkin`              | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 187 | `unstableGemResidue`     | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 188 | `lootDwellerLord`        | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 189 | `lootParticleGround`     | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 190 | `lootParticleBirds`      | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 191 | `lootLargeParticleBirds` | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 192 | `lootLavaSpider`         | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 193 | `lootLavaBat`            | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 194 | `lootMiniBalrog`         | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 195 | `bloodyFlesh1`           | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 196 | `bloodyFlesh2`           | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 197 | `bloodyFlesh3`           | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 198 | `bossMadCrabSonar`       | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 199 | `bossMadCrabMaterial`    | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 200 | `masterGem`              | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |
| 201 | `lootBalrog`             | 0    | `#FEFEFE` | `NotPlacable`       |                                                                                 |

> [!NOTE]
> `outletFlags` is a 4-bit mask defining which corners of a cell have electrical outlets.
> Bit 0 (`1`) = bottom‑right corner (+X, -Y), Bit 1 (`2`) = top‑right corner (+X, +Y), Bit 2 (`4`) = top‑left corner (-X, +Y), Bit 3 (`8`) = bottom‑left corner (-X, -Y).

## Weapons

| ID  | Code Name                     | Heating per shot | Auto? | Range | Damage | Nb Attacks | Cooldown | Knockback Own | Knockback Target | Fire Rate | DPS      | Bullet Type        | Sound Name        |
| --- | ----------------------------- | ---------------- | ----- | ----- | ------ | ---------- | -------- | ------------- | ---------------- | --------- | -------- | ------------------ | ----------------- |
| 36  | `gunRifle`                    | 0.15             | ❌     | 15    | 4      | 1          | 0.1      | 2             | 5                | 3.571429  | 40       | `plasma`           | `plasma`          |
| 37  | `gunShotgun`                  | 0.3              | ❌     | 9     | 4      | 8          | 0.13     | 10            | 5                | 1.968504  | 246.1539 | `shotgun`          | `shotgun`         |
| 38  | `gunMachineGun`               | 0.02             | ✔️     | 15    | 5      | 1          | 0.11     | 2             | 5                | 7.440476  | 45.45454 | `plasma`           | `plasma`          |
| 39  | `gunSnipe`                    | 0.4              | ❌     | 20    | 35     | 1          | 0.25     | 10            | 30               | 1.176471  | 140      | `snipe`            | `plasmaSnipe`     |
| 40  | `gunLaser`                    | 0                | ✔️     | 15    | 10     | 1          | 0.22     | 0             | 0                | 4.545455  | 45.45454 | `laser`            | `laser`           |
| 41  | `gunRocket`                   | 0.5              | ❌     | 25    | 50     | 1          | 0.3      | 5             | 30               | 0.9090909 | 166.6667 | `rocket`           | `rocketFire`      |
| 42  | `gunZF0`                      | 0.01             | ✔️     | 25    | 7      | 1          | 0.08     | 0             | 2                | 10.91703  | 87.5     | `zf0bullet`        | `plasmaSnipe`     |
| 43  | `gunMegaSnipe`                | 0.8              | ❌     | 20    | 200    | 1          | 0.75     | 30            | 70               | 0.3636364 | 266.6667 | `megasnipe`        | `plasmaSnipe`     |
| 44  | `gunLaserGatling`             | 0                | ✔️     | 15    | 10     | 1          | 0.1      | 0             | 0                | 10        | 100      | `laserGatling`     | `laser`           |
| 45  | `gunStorm`                    | 0.2              | ✔️     | 25    | 65     | 1          | 0.8      | 0             | 30               | 0.7575758 | 81.25    |                    | `storm`           |
| 46  | `gunGrenadeLaunch`            | 0.2              | ❌     | 20    | 50     | 1          | 0.2      | 0             | 30               | 2.083333  | 250      | `grenade`          |                   |
| 47  | `gunParticlesShotgun`         | 0.3              | ❌     | 7     | 40     | 8          | 0.1      | 12            | 7                | 2.173913  | 3200     | `particlesShotgun` | `particleShotgun` |
| 48  | `gunParticlesSniper`          | 0.3              | ✔️     | 20    | 100    | 1          | 0.15     | 8             | 20               | 1.851852  | 666.6666 | `particlesSnip`    | `particle`        |
| 49  | `gunFlamethrower`             | 0                | ✔️     | 12    | 12     | 1          | 0.1      | 0             | 0                | 10        | 120      | `flamethrower`     |                   |
| 50  | `gunLightSword`               | 0                | ✔️     | 1     | 100    | 1          | 0.3      | 0             | 0                | 3.333333  | 333.3333 |                    |                   |
| 51  | `gunUltimateParticlesGatling` | 0                | ✔️     | 20    | 500    | 1          | 0.08     | 2             | 50               | 12.5      | 6250     | `particlesSnip`    | `particle`        |
| 52  | `gunUltimateGrenadeLauncher`  | 0                | ❌     | 20    | 1010   | 1          | 0.2      | 0             | 50               | 5         | 5050     | `grenadeUltimate`  |                   |
| 53  | `ultimateWaterPistol`         | 0                | ✔️     | 0     | 0      | 1          | 0.2      | 0             | 0                | 5         | 0        |                    |                   |
| 54  | `ultimateLavaPistol`          | 0                | ✔️     | 0     | 0      | 1          | 0.2      | 0             | 0                | 5         | 0        |                    |                   |
| 55  | `ultimateSpongePistol`        | 0                | ✔️     | 0     | 0      | 1          | 0.2      | 0             | 0                | 5         | 0        |                    |                   |
| 56  | `ultimateTotoroGun`           | 0                | ✔️     | 0     | 0      | 1          | 0.1      | 0             | 0                | 10        | 0        |                    |                   |
| 57  | `ultimateMonstersGun`         | 0                | ❌     | 0     | 0      | 1          | 0.1      | 0             | 0                | 10        | 0        |                    |                   |

> [!NOTE]
> For Bullet Type see [Bullets](#bullets) section

## Defenses 

| ID  | Code Name            | Range | Damage | Nb Attacks | Cooldown | Knockback Target | Bullet Type           | Range Detection | Angle (min/max)                | Never Unspawn? | Collision         | Display Range On Cells? | Sound Name        |
| --- | -------------------- | ----- | ------ | ---------- | -------- | ---------------- | --------------------- | --------------- | ------------------------------ | -------------- | ----------------- | ----------------------- | ----------------- |
| 58  | `turret360`          | 8     | 4      | 1          | 0.6      | 1                | `defenses`            | 10              | ∞                              | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `defensePlasma`   |
| 59  | `turretGatling`      | 8     | 4      | 1          | 0.2      | 1                | `defenses`            | 10              | -1°/1° (-0.0056π/0.0056π)      | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `defensePlasma`   |
| 60  | `turretReparator`    | 3.5   | -2     | 0          | 0.5      | 0                |                       | 3.5             | ∞                              | ✔️              | (0.1,0,0.8,0.8)   | ✔️                       |                   |
| 61  | `turretHeavy`        | 8     | 20     | 1          | 1        | 3                | `plasma`              | 10              | ∞                              | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `defensePlasma`   |
| 62  | `turretMine`         | 15    | 150    | 0          | -1       | 0                |                       | 2               | 0°/360° (0π/2π)                | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `storm`           |
| 63  | `turretSpikes`       | 0.9   | 20     | 1          | 0.5      | 0                |                       | 0.9             | 0°/180° (0π/π)                 | ❌              | (0.1,0,0.8,0.3)   | ❌                       | `stormLight`      |
| 64  | `turretReparatorMK2` | 5.5   | -6     | 0          | 0.5      | 0                |                       | 6.5             | ∞                              | ✔️              | (0.1,0,0.8,0.8)   | ✔️                       |                   |
| 65  | `turretCeiling`      | 3.1   | 30     | 1          | 1        | 0                |                       | 2.9             | -105°/-75° (-0.5833π/-0.4167π) | ❌              | (0.1,0.6,0.8,0.4) | ❌                       | `ceilingTurret`   |
| 66  | `turretLaser`        | 10    | 20     | 1          | 0.3      | 0                | `laser`               | 10              | -1°/1° (-0.0056π/0.0056π)      | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `laser`           |
| 67  | `turretTesla`        | 8.1   | 100    | 1          | 2        | 10               |                       | 8.9             | ∞                              | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `storm`           |
| 68  | `turretFlame`        | 6     | 8      | 1          | 0.15     | 0                | `flamethrower`        | 10              | ∞                              | ❌              | (0.1,0,0.8,0.8)   | ❌                       |                   |
| 69  | `turretParticles`    | 12    | 30     | 1          | 0.5      | 3                | `particlesSnipTurret` | 10              | ∞                              | ❌              | (0.1,0,0.8,0.8)   | ❌                       | `particleTurret`  |
| 70  | `explosive`          | 5     | 2000   | 0          | -1       | 10               |                       | 0               | 0°/360° (0π/2π)                | ✔️              | (0.1,0,0.8,0.8)   | ❌                       | `rocketExplosion` |

> [!NOTE]
> The `∞` symbol in the Angle column represents an angle range of -9999° to 9999°.
>
> Collision rectangles are given as `(offset_x, offset_y, width, height)`.  
> The offsets (`offset_x`, `offset_y`) are measured from the bottom‑left corner of the cell the defense is placed in, with the X axis pointing to the right and the Y axis pointing upward.
>
> The Knockback Own column is omitted because its value is 0 for every defense.
>
> For Bullet Type see [Bullets](#bullets) section

## Devices

| ID  | Code Name              | Group ID             | Type       | Custom Value | Cooldown | Duration |
| --- | ---------------------- | -------------------- | ---------- | ------------ | -------- | -------- |
| 1   | `miniaturizorMK1`      | `Miniaturizor`       | None       | 80           | 0s       | 0s       |
| 2   | `miniaturizorMK2`      | `Miniaturizor`       | None       | 160          | 0s       | 0s       |
| 3   | `miniaturizorMK3`      | `Miniaturizor`       | None       | 310          | 0s       | 0s       |
| 4   | `miniaturizorMK4`      | `Miniaturizor`       | None       | 510          | 0s       | 0s       |
| 5   | `miniaturizorMK5`      | `Miniaturizor`       | None       | 810          | 0s       | 0s       |
| 6   | `miniaturizorUltimate` | `Miniaturizor`       | None       | 1500         | 0s       | 0s       |
| 7   | `potionHp`             | `PotionHP`           | Consumable | 0.3          | 15s      | 0s       |
| 8   | `potionHpRegen`        | `PotionHPRegen`      | Consumable | 1.5          | 120s     | 60s      |
| 9   | `potionHpBig`          | `PotionHP`           | Consumable | 0.5          | 15s      | 0s       |
| 10  | `potionHpMega`         | `PotionHP`           | Consumable | 1            | 15s      | 0s       |
| 11  | `potionArmor`          | `PotionArmor`        | Consumable | 0.7          | 120s     | 60s      |
| 12  | `potionPheromones`     | `PotionPheromones`   | Consumable | 0            | 120s     | 60s      |
| 13  | `potionCritics`        | `PotionCritics`      | Consumable | 0.2          | 120s     | 60s      |
| 14  | `potionInvisibility`   | `PotionInvisibility` | Consumable | 0.3          | 120s     | 60s      |
| 15  | `potionSpeed`          | `PotionSpeed`        | Consumable | 1.5          | 120s     | 60s      |
| 16  | `armorMk1`             | `Armor`              | Passive    | 2            | 0s       | 0s       |
| 17  | `armorMk2`             | `Armor`              | Passive    | 4            | 0s       | 0s       |
| 18  | `armorMk3`             | `Armor`              | Passive    | 6            | 0s       | 0s       |
| 19  | `armorUltimate`        | `Armor`              | Passive    | 100          | 0s       | 0s       |
| 20  | `defenseShield`        | `Shield`             | Passive    | 0.5          | 0s       | 0s       |
| 21  | `drone`                | `Drone`              | Activable  | 0            | 0s       | 0s       |
| 22  | `droneCombat`          | `Drone`              | Activable  | 1            | 0s       | 0s       |
| 23  | `droneWar`             | `Drone`              | Activable  | 2            | 0s       | 0s       |
| 24  | `flashLight`           | `FlashLight`         | Passive    | 4            | 0s       | 0s       |
| 25  | `minimapper`           | `Minimapper`         | Passive    | 0            | 0s       | 0s       |
| 26  | `effeilGlasses`        | `EffeilGlasses`      | Passive    | 0            | 0s       | 0s       |
| 27  | `metalDetector`        | `MetalDetector`      | Activable  | 100          | 2s       | 0s       |
| 28  | `waterDetector`        | `WaterDetector`      | Passive    | 0            | 0s       | 0s       |
| 29  | `flashLightMK2`        | `FlashLight`         | Passive    | 7            | 0s       | 0s       |
| 30  | `waterBreather`        | `WaterBreather`      | Passive    | 3            | 0s       | 0s       |
| 31  | `jetpack`              | `Jetpack`            | Passive    | 0            | 0s       | 0s       |
| 32  | `invisibilityDevice`   | `Invisibility`       | Activable  | 0            | 60s      | 30s      |
| 33  | `ultimateJetpack`      | `Jetpack`            | Passive    | 1            | 0s       | 0s       |
| 34  | `ultimateBrush`        | `Brush`              | None       | 0            | 0s       | 0s       |
| 35  | `ultimateRebreather`   | `WaterBreather`      | Passive    | 3.402823E+38 | 0s       | 0s       |

## Walls

| ID  | Code Name              | Force Resist | Weight | Type         | Door? |
| --- | ---------------------- | ------------ | ------ | ------------ | ----- |
| 71  | `wallWood`             | 2500         | 350    | WallBlock    | ❌     |
| 72  | `platform`             | 0            | 0      | Platform     | ❌     |
| 73  | `wallConcrete`         | 5000         | 500    | WallBlock    | ❌     |
| 74  | `wallIronSupport`      | 4000         | 360    | WallPassable | ❌     |
| 75  | `backwall`             | 0            | 0      | Backwall     | ❌     |
| 76  | `wallReinforced`       | 7000         | 560    | WallBlock    | ❌     |
| 77  | `wallDoor`             | 7000         | 650    | WallBlock    | ✔️     |
| 78  | `platformSteel`        | 0            | 0      | Platform     | ❌     |
| 79  | `generatorWater`       | 7000         | 750    | WallBlock    | ❌     |
| 80  | `waterPump`            | 7000         | 750    | WallBlock    | ❌     |
| 81  | `wallComposite`        | 9000         | 560    | WallBlock    | ❌     |
| 82  | `wallCompositeSupport` | 6000         | 350    | WallPassable | ❌     |
| 83  | `wallCompositeLight`   | 4500         | 280    | WallBlock    | ❌     |
| 84  | `wallCompositeDoor`    | 9000         | 700    | WallBlock    | ✔️     |
| 85  | `wallUltimate`         | 12000        | 500    | WallBlock    | ❌     |

## Localization strings

| ID                    | Text                                                                               |
| --------------------- | ---------------------------------------------------------------------------------- |
| `GAMEMODE_Solo` | Solo |
| `GAMEMODE_Multi` | Multi |
| `GAMEMODE_SkyWorld` | Sky World |
| `GAMEMODE_UnderTheSea` | Under The Sea |
| `GAMEMODE_Defense` | Base Defense |
| `GAMEMODEDESC_SkyWorld` | : An unpredictable random world composed of a multitude of floating islands&nbsp; |
| `GAMEMODEDESC_UnderTheSea` | : Start in a cavern under an ocean 300 blocks deep |
| `GAMEMODEDESC_Defense` | : 100% base building and defense without any exploration |
| `INPUT_LEFT_CLICK` | Left-Click |
| `INPUT_RIGHT_CLICK` | Right-Click |
| `INPUT_Left` | Left |
| `INPUT_Right` | Right |
| `INPUT_Up` | Up / Jump |
| `INPUT_Down` | Down |
| `INPUT_Jump` | Jump |
| `INPUT_Fire` | Fire |
| `INPUT_Use` | Use |
| `INPUT_Mode` | Item mode |
| `INPUT_Miniaturizor` | Miniaturizor |
| `INPUT_Inventory` | Inventory |
| `INPUT_Heal` | Heal |
| `INPUT_LastSelection` | Previous Selection |
| `INPUT_Item1` | Item Slot 1 |
| `INPUT_Item2` | Item Slot 2 |
| `INPUT_Item3` | Item Slot 3 |
| `INPUT_Item4` | Item Slot 4 |
| `INPUT_Item5` | Item Slot 5 |
| `INPUT_Item6` | Item Slot 6 |
| `INPUT_Item7` | Item Slot 7 |
| `INPUT_Item8` | Item Slot 8 |
| `INPUT_Item9` | Item Slot 9 |
| `INPUT_Item0` | Item Slot 0 |
| `INPUT_ItemsRight` | Right Items Slots |
| `INPUT_QuickSave` | Quick Save |
| `INPUT_QuickLoad` | Quick Load |
| `INPUT_Help` | Help |
| `INPUT_PlayersList` | Player list |
| `INPUT_HideUI` | Toggle UI |
| `INPUT_Shift` | Shift Modifier |
| `INPUT_Enter` | Confirm |
| `INPUT_Zoom` | Zoom |
| `INPUT_Escape` | Escape |
| `INPUT_DeleteItem` | Delete item |
| `U_player` | Player |
| `U_defense` | Defense |
| `U_hound` | Hound |
| `U_firefly` | Firefly |
| `U_fireflyRed` | Red Firefly |
| `U_dweller` | Dweller |
| `U_fish` | Piranha |
| `U_bat` | Bat |
| `U_houndBlack` | Black Hound |
| `U_fireflyBlack` | Black Firefly |
| `U_dwellerBlack` | Black Dweller |
| `U_fishBlack` | Black Piranha |
| `U_batBlack` | Black Bat |
| `U_bossMadCrab` | Mad Crab |
| `U_shark` | Shark |
| `U_fireflyExplosive` | Explosive Firefly |
| `U_antClose` | Armored Ant |
| `U_antDist` | Acid Ant |
| `U_bossFirefly` | Firefly Queen |
| `U_bossDweller` | Dweller Lord |
| `U_lavaAnt` | Lava Spider |
| `U_lavaBat` | Lava Bat |
| `U_particleGround` | Particle Bug |
| `U_particleBird` | Particle Bird |
| `U_particleBird2` | Heavy Particle Bird |
| `U_balrogMini` | Hell Hound |
| `U_bossBalrog` | Demon |
| `U_bossBalrog2` | Demoness |
| `CITEM_MINERAL` | MINERALS |
| `I1000` | Grass \| Requires Light and water to grow. |
| `I_dirt` | Dirt \| Most plants grow on this. Can also absorb water. |
| `I_dirtRed` | Red Dirt \| The red color of this dirt comes from its high oxidation. |
| `I_silt` | Silt \| Deposit of sediment found at the bottom of a body of water. |
| `I_dirtBlack` | Black Dirt \| Ancient sediment deposit, very dark. |
| `I_dirtSky` | Cactus Dirt \| Dirt made of decayed cactus. |
| `I_rock` | Stone \| A durable ancient material. |
| `I_iron` | Iron \| Most common metal ore. |
| `I_coal` | Coal \| Can be used as a base ingredient for creating polymers. |
| `I_copper` | Copper \| Useful for creating electric wires. |
| `I_gold` | Gold \| Very rare mineral that is not only shiny but also very useful in building electronic devices. |
| `I_aluminium` | Aluminum \| A light silvery-gray metal used in high-tech devices. |
| `I_rockFlying` | Lightweight Rock \| A very lightweight rock. |
| `I_rockGaz` | Gas Rock \| A porous rock with a high volume of gas. |
| `I_granit` | Granite Rock \| A very hard rock that is tough to excavate. |
| `I_uranium` | Uranium \| A rare metal that can be used as a concentrated energy source. |
| `I_crystal` | Crystals \| A beautiful and shiny crystal that has a strong chemical reaction with water. |
| `I_crystalLight` | Light Crystals \| A rare crystal that emits some light. |
| `I_crystalBlack` | Black Crystals \| The rarest form of crystal. |
| `I_lava` | Basalt \| Recently formed from cooled lava. |
| `I_organicRock` | Strange Rock \| What the hell is this... rock? |
| `I_organicRockHeart` | Strange Rock Heart \| That is definitely a very strange material. |
| `I_titanium` | Titanium \| Very useful metal for high tech products. |
| `I_lightonium` | Lightonium \| This rock emits a very powerful light... probably enough to power Solar Panels! |
| `I_thorium` | Thorium \| A radioactive metal that is more energetic than Uranium. |
| `I_sulfur` | Sulfur \| Basic component for some explosive reactions. |
| `I_sapphire` | Sapphire \| Very rare and precious rock with special light properties. |
| `I_lavaOld` | Ancient Basalt \| Very strong hard rock with a glassy volcanic appearance. |
| `I_diamonds` | Diamond \| Formed at high pressure and temperature in the planet's mantle. |
| `I_organicRockDefenseLead` | - \| - |
| `I_organicRockDefense` | Strange Rock Defense \| This thing seems impossible to dig. |
| `IITEM_MINERALMATERIAL` | MINERALS / MATERIALS |
| `CITEM_MATERIAL` | MATERIALS |
| `I_wood` | Log \| A log from an alien tree. Useful for crafting. |
| `I_woodwater` | Water Tree Log \| A log from a water tree. |
| `I_woodSky` | Cactus Log \| A log from a giant cactus. The needles give a painful sting. |
| `I_woodGranit` | Deep Caves Log \| A log from the deep cave trees. |
| `I_deadPlant` | Dead Plant \| Dead plant remains. Who forgot to water the flowers?&nbsp; |
| `I_tree` | Tree Seed \| Common alien tree seed. |
| `I_treePine` | Tree Pine Seed \| Another boring alien tree seed. |
| `I_treeWater` | Sea Tree Seed \| A tree that grows in the water. |
| `I_treeSky` | Giant Cactus Seed \| These cactuses can only be found at very high altitudes. |
| `I_treeGranit` | Deep Cave Tree Seed \| A tree that grow only in very deep caves. |
| `I_bush` | Bush \| A strange yellow bush of alien goodness. |
| `I_flowerBlue` | Blue Flower \| Common flower. |
| `I_flowerWhite` | White Flower \| Contains unique enzymes. Grows only at high altitudes. |
| `I_fernRed` | Red Fern \| Contains unique enzymes. Grows only on red dirt. |
| `I_waterBush` | Water Flower \| Aquatic common plant. |
| `I_waterLight` | Flower of Light \| Aquatic plant that glows faintly. |
| `I_waterCoral` | Coral \| Colonies of living organisms that grow only under high water pressure. |
| `I_blackGrass` | Black Grass \| Giant black grass that is extremely fragile. It's very unstable but it can be used to produce explosive material. |
| `I_blackMushroom` | Black Mushroom \| A very dark mushroom that is extremely fragile. It requires a completely dark environment to grow. |
| `I_skyBush` | Small Cactus \| Can only be found in extremely high altitudes. |
| `I_lavaFlower` | Lava Bush \| This plant grows under liquid lava. I must escape from this crazy planet! |
| `I_lavaPlant` | Lava Flower \| This flower seems to grow under liquid lava. I may have spent too much time alone on this planet. |
| `I_bushGranit` | Deep Caves Bush \| A bush that lives in the deepest caves. |
| `I_organicHair` | Hairy Plant \| Looks like some sort of giant hair. |
| `I_metalScrap` | Scrap Metal \| A piece of metal scrap. It must have come from the ship when it crashed. |
| `I_lightGem` | Blue Energy Gem \| A luminescent gem that periodically discharges small amounts of energy. It emits a soothing blue light. |
| `I_dogHorn` | Hound Horn \| A pointed horn with its poison gland still intact. Potentially useful with a bit of chemistry! |
| `I_energyGem` | Red Energy Gem \| A luminescent gem that emits large amounts of unstable energy. Its red glow is not very reassuring... |
| `I_moleShell` | Dweller Shell \| The shell of a Dweller monster. Quite a durable material. |
| `I_fish2Regen` | Piranha Regen Organ \| A unique part of the Piranha that contains its incredible bio-regeneration organ. |
| `I_dogHorn3` | Black Hound Horn \| A deadlier pointed horn with a stronger poison gland for better results! |
| `I_moleShellBlack` | Black Dweller Shell \| The shell of a Black Dweller monster. Very heavy and durable. |
| `I_bossMadCrabSonar` | Mad Crab Sonar \| An organ that emits sound vibrations used by the Mad Crab to call for help. |
| `I_bossMadCrabMaterial` | Mad Crab Material \| A biological material that can be used as a catalyst for producing highly concentrated plasma bursts. |
| `I_bat2Sonar` | Bat Sonar \| Bio-Locator used by Bats to scan their nearby environment. |
| `I_darkGem` | Dark Energy Gem \| A gem that strangely emits a black light.&nbsp; |
| `I_fish3Regen` | Black Piranha Regen Organ \| An important part of a Black Piranha that contains its incredible bio-regeneration organ. |
| `I_antShell` | Ant Shell \| An incredibly strong material that comprises the exoskeleton of native giant ants. |
| `I_bat3Sonar` | Precise Bat Sonar \| An advanced Bio-Locator that is very precise. |
| `I_masterGem` | Energy Master Gem \| A large gem that only the gigantic leaders of the fireflies have. |
| `I_sharkSkin` | Shark Fish Skin \| A very smooth but strong bio-material that is also very sticky. |
| `I_unstableGemResidue` | Unstable Gem Residue \| Part of a very powerful but unstable gem. |
| `I_lootDwellerLord` | Dweller Lord Shell Spike \| This spike emits a defensive electromagnetic field, making it extremely resistant to all energetic attacks. |
| `I_lootParticleGround` | Small Particle Emitor \| These leg components are able to emit a natural basic energetic particle. |
| `I_lootParticleBirds` | Particle Emitor \| These leg components are able to emit a natural energetic particle. |
| `I_lootLargeParticleBirds` | Powerful Particle Emitor \| These leg components are able to emit a natural powerful energetic particle. |
| `I_lootLavaSpider` | Lava Spider's Igniter \| Contains an organ that is able to generate flame using atmospheric gas. |
| `I_lootLavaBat` | Lava Bat's Igniter \| Contains an organ that is able to generate fireballs using atmosphere gas. |
| `I_lootMiniBalrog` | Hell Hound's Horns \| Contains a very strong chemical poison that could be used to boost metabolism. |
| `I_lootBalrog` | Demon's Skin \| Demons external hide that is extremely resistant to heat. |
| `I_bloodyFlesh1` | Radioactive Blood \| Bloody flesh containing radioactive particles that can be used to produce energy. Gathered from life forms active at night. This probably explains their aggressive behavior. |
| `I_bloodyFlesh2` | High Radioactive Blood \| Bloody flesh containing more radioactive particles. |
| `I_bloodyFlesh3` | Deadly Radioactive Blood \| Bloody flesh containing massive amounts of radioactive particles. |
| `CITEM_DEVICE` | DEVICES |
| `I_miniaturizorMK1` | Miniaturizor \| Extracts, removes and miniaturizes objects and blocks for ease of transportation. {Input_Miniaturizor} to extract (no need to select it) and {Input_Fire} to repair (when selected). |
| `I_miniaturizorMK2` | Miniaturizor MK II \| Stronger deatomizer beam. Should work on rocks. |
| `I_miniaturizorMK3` | Miniaturizor MK III \| Mark III, now THAT is high-tech. Try it, you'll love it! |
| `I_miniaturizorMK4` | Miniaturizor MK IV \| Feel the power in your hands. |
| `I_miniaturizorMK5` | Miniaturizor MK V \| The best Miniaturizor ever invented. |
| `I_miniaturizorUltimate` | Ultimate Miniaturizor \| One more cheated device! |
| `I_flashLight` | Flashlight \| Provides a decent amount of light around you. A must-have for spelunkers! |
| `I_flashLightMK2` | Advanced Flashlight \| More light! |
| `I_potionHp` | Health Potion \| A gross tasting mixture of regenerative concentrate. Heals 30% of your max HP. |
| `I_potionHpRegen` | Health Regeneration Potion \| The low radioactivity mixed with a special chemical ingredient helps the tissues to regenerate. Heals 200% of your HP over 60s. |
| `I_potionHpBig` | Large Health Potion \| An even worse tasting mixture. More disgusting is more efficient, they say! Heals 50% of your max HP. |
| `I_potionHpMega` | Mega Health Potion \| Fully restores your HP. |
| `I_potionCritics` | Precision Potion \| This mixture will help you hit your targets weakest point with more precision. Increases critical hits by +20% over 60s. |
| `I_potionPheromones` | Pheromones Potion \| Attract monsters from far and wide. This potion is very dangerous, but useful for hunters! |
| `I_armorMk1` | Dweller Armor \| Stylish! Reduces damage by 2. |
| `I_armorMk2` | Black Dweller Armor \| Now comes in classic black. Reduces damage by 4. |
| `I_minimapper` | Minimapper \| Display the map of the surroundings. You must first explore the areas for them to be scanned. |
| `I_electricWire` | Electric Wire \| Use it to power electric machines. Click on a cell to add it or remove it. |
| `I_metalDetector` | Rare Metals Detector \| This detection device is calibrated to detect only rare metals like gold, uranium or thorium up to 100m away. |
| `I_drone` | Drone \| This drone should be able to serve as a body for the AI of your ship. Comes with an integrated self-teleporting device so it can follow you everywhere you go. Sorry. |
| `I_waterDetector` | Water Detector \| Display the amount of water in a block of ground. |
| `I_effeilGlasses` | Eiffel Glasses \| Those Augmented-Reality glasses that display the forces applied to structures. |
| `I_waterBreather` | Rebreather \| This small device can get a little oxygen from the water. Be careful, it doesn't last long. |
| `I_jetpack` | Jetpack \| Portable mini-rockets attached to a pack. Very heavy when walking or swimming. Doesn't work very well near volcanic Basalt (radiations and heat causing  |interferences).
| `I_armorMk3` | Ant Armor \| With impressive little spikes on the shoulders. Reduces damage by 6. |
| `I_droneCombat` | Combat Drone \| This laser-armed drone should be able to make your ship's AI actually useful. |
| `I_potionSpeed` | Speed Potion \| Gives more speed and jump force (+50% over 60s). |
| `I_defenseShield` | Defense Shield \| Creates a magnetic field around you that can absorb half of your maximum health points from projectiles. Refreshes in 2s. |
| `I_droneWar` | War Drone \| Now be careful, such a drone could make the AI become a little arrogant. As if this was not already the case... |
| `I_ultimateJetpack` | Ultimate Jetpack \| Integrated nuclear mini-reactor, can run continuously for 50 years in any terrain! |
| `I_armorUltimate` | Ultimate Armor \| Reduce damages by 100. Now the challenge is to die. |
| `I_ultimateBrush` | Ultimate Dimensional Brush \| Each hair of this brush is able to pull some matter from extra-dimensional planes and reform any mineral or background in this dimension. I know it's a bit far fetched... but do you have any better explanation? (hold {Input_Shift} for bigger brush) |
| `I_ultimateWaterPistol` | Ultimate Water Pistol \| Condense water from air (hold {Input_Shift} for more water!) |
| `I_ultimateLavaPistol` | Ultimate Lava Pistol \| Condense lava from... hum... sorry, I give up on those descriptions. Just enjoy! (hold {Input_Shift} for more joy!) |
| `I_ultimateSpongePistol` | Ultimate Sponge Pistol \| Absorbs liquids |
| `I_ultimateTotoroGun` | Ultimate Plant Gun \| Enables anything that could grow in certain conditions (type of dirt, water, etc.) to grow instantly |
| `I_ultimateMonstersGun` | Ultimate Monster Gun \| Teleport a monster of this world to right in front of you. Use at your own risk. |
| `I_invisibilityDevice` | Stealth Bracelet \| Renders you partially invisible, so monsters will have a tougher time tracking you down. When they are not in night berserker mode, they will have to be closer than normal to detect you. Using a weapon cancels your invisibility. |
| `I_ultimateRebreather` | Ultimate Rebreather \| Gives you infinite oxygen from the water. |
| `I_potionInvisibility` | Invisibility Potion \| When they are not in night berserker mode, monsters will be unable to detect you for 1 min. Using weapons or items cancels the invisibility field. |
| `I_potionArmor` | Armor Potion \| Strengthens human tissue so it takes much less damage from external forces. Reduces damage by 30% over 60s. |
| `DEVICE_ACTIVABLE_DESC` | \nTo trigger this item, right-click on its icon or select it and left-click anywhere. |
| `DEVICE_TOGGABLE_DESC` | \nTo toggle this item on/off, right-click on its icon or select it and left click anywhere. |
| `CITEM_WEAPON` | WEAPONS |
| `I_gunRifle` | Plasma Rifle \| Still better than a wooden sword. Medium bullet range, high accuracy but low damage. |
| `I_gunShotgun` | Plasma Shotgun \| Most effective at close range. Low accuracy and bullet range. |
| `I_gunMachineGun` | Plasma Machine Gun \| Low damage, but a pleasantly high rate of fire! |
| `I_gunSnipe` | Plasma Sniper Rifle \| Very high damage with a Long range. A timeless classic. |
| `I_gunLaser` | Laser Gun \| Craft & Co at the pinnacle of their technology! Concentrated laser beams that burn through any organic material. |
| `I_gunRocket` | Rocket Launcher \| Very powerful explosive impact. |
| `I_gunZF0` | ZF-0 \| With the replay button, it's even easier. One shot... and replay sends every following shot to the same location. Packaged with Armor-Piercing rounds. |
| `I_gunMegaSnipe` | Overcharged Plasma Gun \| This is what happens when you push plasma technology to its ultimate level. Be extremely careful with the recoil! |
| `I_gunLaserGatling` | Gatling Laser \| Did you like the Laser Gun? Then you'll love this one with a much higher rate of fire! |
| `I_gunStorm` | Storm Gun \| Ionize an area to create rain and lightning. It has a large area of effect. |
| `I_gunGrenadeLaunch` | Grenade Launcher \| Launch grenades that explode on contact. Damages any construction and terrain. Do not think about using it inside your home! |
| `I_gunParticlesShotgun` | Particle Shotgun \| Deadly at close range with a strong knockback |
| `I_gunParticlesSniper` | Particle Sniper Rifle \| Very powerful at long range |
| `I_gunFlamethrower` | Flame Thrower \| A classic fiery death! |
| `I_gunLightSword` | - \| - |
| `I_gunUltimateParticlesGatling` | Ultimate Particle Gatling \| Do you even have time to see your enemy with that thing? |
| `I_gunUltimateGrenadeLauncher` | Ultimate Grenade Launcher \| Master of destroyers. |
| `WEAPON_ADD_DESC` | \n- Damage: {1}\n- Fire rate: {2}/s |
| `WEAPON_ADD_DESC2` | \n- Damage: {1} (x{2})\n- Fire rate: {3}/s |
| `CITEM_DEFENSE` | DEFENSES |
| `I_turret360` | Rotating Turret \| Has 360° line of sight for targeting. |
| `I_turretGatling` | Gatling Turret \| Static turret. Use {Input_Mode} to change the direction it is facing. |
| `I_turretReparator` | Auto-Repair Turret \| Slowly repairs nearby walls, turrets and machines that have been damaged. |
| `I_turretHeavy` | Heavy Turret \| Slow rate of fire, but very powerful! |
| `I_turretMine` | Lightning Mine \| Releases heavy damage to all nearby enemies in the blast radius. Activated on close proximity. Single use. |
| `I_turretSpikes` | Electrified Spikes \| Electrocute monsters passing just above it. Consumes 1kW. |
| `I_turretReparatorMK2` | Advanced Auto-Repair Turret \| Repairs nearby damaged walls, turrets and machines. Consumes 1kW. |
| `I_turretCeiling` | Death Pulse Turret \| Low energy death pulse defensive weapon. Ceiling mount only. |
| `I_turretLaser` | Laser Turret \| Much more efficient than plasma technology. Burn through all organic material. |
| `I_turretTesla` | Tesla Turret \| Creates a powerful lightning strike on nearby monsters, with a small area damage effect. Consumes 3kW. |
| `I_turretFlame` | Flamethrower Turret \| Autonomous flame-thrower weapon to burn any incoming enemies. |
| `I_turretParticles` | Particle Turret \| Long range and incredibly powerful turret. |
| `I_explosive` | Explosive \| Powerful explosive that will destroy even the strongest materials. Nothing can resist it. |
| `TURRET_ADD_DESC` | \n- HP: {1}\n- Damage: {2}\n- Fire rate: {3}/s |
| `CITEM_WALL` | WALLS |
| `I_platform` | Wooden Platform \| Can be built on background surfaces. Used to walk or place machines on while still being possible to move over. |
| `I_platformSteel` | Steel Platform \| Much more modern-looking platforms than the wooden ones. |
| `I_wallWood` | Wooden Wall \| A fragile building block. |
| `I_wallConcrete` | Concrete Wall \| A solid and durable concrete building block. |
| `I_wallReinforced` | Reinforced Concrete Wall \| A much harder and more durable concrete building block. |
| `I_wallDoor` | Armored Door \| A very resistant reinforced door. Great for air locks! If attached to an electric wire, cannot be opened manually but by electric signal. |
| `I_waterPump` | Water Pump \| Transfer water from one side to the other. Consumes 4kW. |
| `I_wallComposite` | Composite Wall \| Fiber-reinforced composite concrete wall. |
| `I_wallCompositeLight` | Composite Light Wall \| A low-density high resistant concrete wall. |
| `I_wallIronSupport` | Iron Support \| A scaffolding support structure that you can move through! |
| `I_wallCompositeSupport` | Composite Metal Support \| Advanced alloy girder supports. |
| `I_backwall` | Concrete Back Wall \| Built on the background layer. Supports only itself. Prevent monsters to spawn. |
| `I_wallUltimate` | Ultimate Wall \| This must be made of Ultimatonium, or something like that.&nbsp; |
| `I_wallCompositeDoor` | Composite Door \| Ultra robust and heavy door. If attached to an electric wire, it cannot be opened manually but only by an electric signal. |
| `I_generatorWater` | Hydroelectric Power Generator \| This generator produces electricity if there's enough water pressure. Water must flow from one side to the other, at least 3 blocks below the water surface on the input side. The more pressure, the more electricity is generated. |
| `WALL_ADD_DESC` | \n- Resistance: {1}\n- Weight: {2} |
| `CITEM_MACHINE` | MACHINES |
| `I_autoBuilderMK1` | Auto-Builder \| Once placed, use {Input_Use} to interact with it to craft a variety of Tier 1 items. |
| `I_autoBuilderMK2` | Auto-Builder MK II \| To craft a variety of Tier 2 items. |
| `I_autoBuilderMK3` | Auto-Builder MK III \| To craft a variety of Tier 3 items. |
| `I_autoBuilderMK4` | Auto-Builder MK IV \| To craft a variety of Tier 4 items. |
| `I_autoBuilderMK5` | Auto-Builder MK V \| To craft a variety of Tier 5 items. |
| `I_autoBuilderUltimate` | Ultimate Auto-Builder \| Includes a matter generator to create atoms from scratch. No need for materials anymore! |
| `I_light` | Lamp \| Shiny, waterproof lighting! Place them nearby if you are afraid of what might be hiding in the dark. |
| `I_lightSticky` | Wall Light \| You can attach this lamp to any surface. |
| `I_generatorSun` | Solar Panel \| Produces electricity from sun light (1kW). |
| `I_lightSun` | Sun Light \| This ceiling light emits enough power to make plants able to grow where no sunlight is available. Consumes 1kW. |
| `I_teleport` | Teleporter \| State of the art Craft & Co transportation technology! Consumes 3kW. Only the entrance needs to be powered. \nPress {Input_Use} to show arrows pointing to the exit teleporters (unpowered ones are displayed in dark blue), then press {Input_Use} over an arrow to teleport. |
| `I_reactor` | Thorium Reactor \| Autonomous Thorium mini-reactor. Produces 5kW of energy, with at least 10 years of autonomy. |
| `I_elecSwitch` | Toggle Switch \| Press the button to open or close the circuit between the two outlets on its right. |
| `I_elecSwitchPush` | Push Switch \| Press the button to close the circuit between the two outlets on its right, for a very short time. |
| `I_elecSwitchRelay` | Relay Switch \| Closes the circuit between the two right outlets if the bottom-left outlet is powered. |
| `I_elecCross` | Wire Crossing \| Enables you to cross two independent wire circuits. |
| `I_elecSignal` | Signal Generator \| Emits a static electric signal |
| `I_elecClock` | Clock Signal Generator \| Emits a square wave electric signal (2s frequency). |
| `I_elecToggle` | Flip-flop \| Toggle its output (bottom-right) each time its input (bottom-left) goes from 0 to powered (rising edge). |
| `I_elecDelay` | Delay Gate \| Set its output (bottom-right) as its input (bottom-left) after 1s of delay. |
| `I_elecWaterSensor` | Water Sensor \| Generate a signal if some water is detected (more than 20% of the cell). |
| `I_elecAND` | AND Gate \| Generates a signal if both of its inputs on the left are not 0. |
| `I_elecOR` | OR Gate \| Generates a signal if one of its inputs on the left are not 0. |
| `I_elecXOR` | XOR Gate \| Generates a signal if (only) one of its inputs on the left is 0. |
| `I_elecNOT` | NOT Gate \| Generates a signal if its input (bottom-left) is 0. |
| `I_elecLight` | Light Signal \| Turns on when its outlet is powered. |
| `I_rocketTop` | Rocket Top \| Top stage of your salvation. |
| `I_rocketTank` | Rocket Tank \| Middle stage of your salvation. You'll need 5 of them. |
| `I_rocketEngine` | Rocket Engine \| First stage of your salvation. |
| `I_elecProximitySensor` | Proximity Sensor \| Generates a signal if a unit is detected in front of the sensor. The 3 modes are: detect players (green), monsters (red), or both (blue). |
| `I_elecAlarm` | Alarm Signal \| Flashes and emits sound when its outlet is powered. |
| `I_elecDistanceSensor` | Distance Sensor \| Generates a signal if a unit is detected around the sensor. The 3 modes are: detect players (green), monsters (red), or both (blue).&nbsp; |
| `DAMAGE_CRITICAL` | {1} critical! |
| `WATER_PERCENT` | {1}% |
| `WATER_PRESSURE` | Pressure={1} |
| `HP_BAR` | HP:{1}/{2} |
| `USE_TIPS` | {Input_Use} |
| `MODE_TIPS` | {Input_Mode} |
| `MESSAGE_CANNOT_SAVE` | You cannot save during the night. Hold out until dawn! |
| `MESSAGE_CANNOT_SAVE_BOSS` | You cannot save near a boss. Move away or kill it! |
| `MESSAGE_CANNOT_SAVE_LAUNCH` | You cannot save during the rocket launch. Hold on! |
| `MESSAGE_CANNOT_SAVE_CLIENT` | Only the host can save or load in a multiplayer game. |
| `MESSAGE_SAVING` | Save game... |
| `MESSAGE_SAVED` | Game successfully saved as '{1}'. |
| `MESSAGE_GAME_OVER` | Game over.\nPlease reload a saved game. ({Input_QuickLoad} to reload the last one). |
| `MESSAGE_GAME_DEAD` | Respawning in {1}... |
| `MESSAGE_GAME_DEAD_ALL` | All players are dead: game over.\nThe host must reload a saved game. |
| `MESSAGE_INTRO1` | You are a representative of CRAFT & Co.\nYou are selling automated fabrication tools across the galaxy. |
| `MESSAGE_INTRO2` | Until the day you crash on a dangerous wild planet... |
| `MESSAGE_CANNOT_DIG` | You can't dig that, it's too resistant.\nUpgrade your Miniaturizor! |
| `MESSAGE_CANNOT_DIG_BASALT` | You can't dig that, it's incredibly resistant. \nOnly a powerful explosive could break it. |
| `MESSAGE_TELEPORTER_UNPOWERED` | The teleport entrance must be powered. |
| `MESSAGE_TELEPORT_NOT_FOUND` | Impossible to teleport, no other teleport was found. |
| `MESSAGE_ROCKET_UNFINISHED` | Your rocket is not complete. It needs 1 engine, 5 tanks and 1 top section. |
| `MESSAGE_FINAL` | Congratulations, you have escaped the planet! |
| `MESSAGE_KILL_TIER2` | Caution! If you kill a new species, they will attack you at night! |
| `MESSAGE_ERROR_SAVE` | Error! Cannot write the save file. Please check the disk access rights, free disk space, antivirus...\n\nError message: {1} |
| `ROCKET_XXP` | {1}% |
| `ROCKET_50P` | {1}%\nWaiting for pilot... |
| `ROCKET_50P2` | {1}%\nWaiting for {2} pilots... |
| `MESSAGE_BONUS_1` | A few years have passed.\nThanks to your personal experience, you have become a great salesman for Craft & Co. |
| `MESSAGE_BONUS_2` | And one day, you decide to go back to this infernal planet, with the latest Craft & Co inventions.\nNow it's your time to have fun! |
| `MESSAGE_KICKED` | You have been kicked by the host |
| `MESSAGE_BANNED` | You have been banned by the host |
| `MESSAGE_HOST_NO_ANSWER` | No answer from host. Please try again in a few second... |
| `MESSAGE_NO_LOBBY` | Waiting for lobby creation... |
| `CHAT_DEATH_KILLED` | {1} was killed by a {2}. |
| `CHAT_DEATH_FALL` | {1} crashed. |
| `CHAT_DEATH_DROWN` | {1} drowned. |
| `CHAT_DEATH_CRUSHED` | {1} was crushed. |
| `CHAT_DEATH_BURNT` | {1} was burnt. |
| `CHAT_DEATH_ROCKET` | {1} sacrificed himself for the progress of Rocket Science. |
| `CHAT_DEATH_OTHER` | {1} died in unknown circumstances. |
| `CHAT_PICKED` | Picked up: {1} ({2}) |
| `CHAT_NEW_PLAYER` | {1} joined the game. |
| `CHAT_NEW_PLAYER_WARNING` | Warning: new player {1} is running a different game version (build {2}) than the host (build {3}). It could result in bugs. |
| `MESSAGE_DIFFERENT_BUILD` | Warning: host is running a different game version (build {1}) than your one (build {2}). It could result in bugs. |
| `ENV_EXPECTED` | ATTENTION: Natural disaster {1} expected in {2}s |
| `ENV_ONGOING` | ATTENTION: Natural disaster {1} ongoing, end in {2}s |
| `ENV_heatWave` | HEAT WAVE |
| `ENV_rainFlood` | RAIN FLOOD |
| `ENV_meteorShower` | METEOR SHOWER |
| `ENV_volcanoEruption` | VOLCANO ERUPTION |
| `ENV_earthquake` | EARTHQUAKE |
| `ENV_quietNight` | QUIET NIGHT |
| `ENV_restlessNight` | RESTLESS NIGHT |
| `ENV_gravityWaves` | GRAVITY WAVES |
| `ENV_acidWater` | ACIDIC WATERS |
| `ENV_drowsiness` | DROWSINESS |
| `ENV_matingSeason` | MATING SEASON |
| `ENV_luckyDay` | LUCKY DAY |
| `ENV_sunEclipse` | SUN ECLIPSE |
| `ENV_mist` | MIST |
| `ENV_emp` | ELECTROMAGNETIC DISTURBANCES |
| `ENV_sharkstorm` | SHARKSTORM |
| `MESSAGE_DELETE_ITEMS` | Are you sure you want to delete all of your items '{1}' ? |
| `MESSAGE_CANNOT_SAVE_EVENT` | Game cannot be saved during a '{1}' event |
| `COMMON_YES` | YES |
| `COMMON_NO` | NO |
| `COMMON_OK` | OK |
| `COMMON_CANCEL` | CANCEL |
| `COMMON_ON` | ON |
| `COMMON_OFF` | OFF |
| `COMMON_`+ | + |
| `COMMON_`- | - |
| `COMMON_CONFIRM` | CONFIRM |
| `COMMON_CLOSE_SIGN` | X |
| `CRAFT_ITEM` | Item |
| `CRAFT_COST` | Cost |
| `CRAFT_FILTER_ALL` | ALL |
| `CRAFT_FILTER_ALL_DESC` | Show items of all categories&nbsp; |
| `CRAFT_FILTER_DESC` | Only show items of category {1} |
| `CRAFT_FILTER_ADD` | Show all items |
| `CRAFT_FILTER_ADD_DESC` | Show weapons and non-consumable devices even if they (or their upgrade) are already in inventory, and Auto-Builder MK I. |
| `INVENTORY_OPEN` | ... {Input_Inventory} |
| `INVENTORY_PANEL` | INVENTORY |
| `HUD_MENU` | MENU |
| `HUD_HELP` | ? |
| `HUD_DAY` | DAY:\n{1} |
| `HUD_COUNTDOWN` | {1} |
| `HOME_NEW` | NEW |
| `HOME_LOAD` | LOAD |
| `HOME_MULTI` | MULTIPLAYER |
| `HOME_HELP` | HELP |
| `HOME_OPTIONS` | OPTIONS |
| `HOME_QUIT` | QUIT |
| `HOME_VERSION` | Dig or Die v{1} |
| `HOME_INFOS_TITLE` | TO LEARN MORE: |
| `HOME_INFOS_1` | Wiki |
| `HOME_INFOS_2` | Forum |
| `HOME_INFOS_3` | Twitter |
| `HOME_INFOS_4` | Facebook |
| `HOME_INFOS_5` | Discord |
| `HOME_CONFIRM_DELETE_STATS` | Are you sure you want to delete all your stats and achievements? |
| `HOME_CUSTOM` | OTHER WORLDS |
| `CUSTOM_TITLE` | OTHER WORLDS |
| `HOME_PLANB` | CHECK MY NEW GAME: |
| `LAUNCHER_RES` | Resolution: |
| `LAUNCHER_FULL` | Fullscreen: |
| `LAUNCHER_PLAY` | PLAY |
| `PAUSE_TITLE` | PAUSE |
| `PAUSE_BACK` | RETURN TO GAME |
| `PAUSE_SAVE` | SAVE |
| `PAUSE_LOAD` | LOAD |
| `PAUSE_HELP` | HELP {Input_Help} |
| `PAUSE_OPTIONS` | OPTIONS |
| `PAUSE_QUIT` | EXIT TO MAIN MENU |
| `OPTIONS_TITLE` | OPTIONS |
| `OPTIONS_RES` | Resolution: |
| `OPTIONS_FULL` | Fullscreen: |
| `OPTIONS_AA` | Anti-Aliasing: |
| `OPTIONS_VSYNC` | VSync: |
| `OPTIONS_RUNINBACK` | Run In Background: |
| `OPTIONS_FRAMERATE` | Max Framerate: |
| `OPTIONS_FRAMERATE_DETAIL` | Target framerate. Ignored if VSync is true |
| `OPTIONS_KEYBOARD` | Keyboard: |
| `OPTIONS_LANGUAGE` | Language: |
| `OPTIONS_MUSIC` | Music: |
| `OPTIONS_SOUND` | Sound: |
| `OPTIONS_DIRECT_SHORTCUT` | Use by shortcuts: |
| `OPTIONS_DIRECT_SHORTCUT_DETAIL` | Devices are activated or toggled when you press their shortcut, instead of being selected |
| `OPTIONS_AUTOSAVE` | Auto-Save Frequency: |
| `OPTIONS_AUTOSAVE_DETAIL` | Number of auto-save per day. |
| `OPTIONS_SHAKING` | Screen shaking: |
| `OPTIONS_SHAKING_REDUCED` | REDUCED |
| `OPTIONS_MOUSE_LOCK` | Mouse Lock: |
| `OPTIONS_MOUSE_LOCK_DETAIL` | Prevent mouse to go out of the game screen when in game. |
| `OPTIONS_CONTROLS` | Controls: |
| `OPTIONS_CONTROLS_EDIT` | EDIT... |
| `OPTIONS_DEFAULT` | DEFAULT |
| `OPTIONS_MUSICLICENSED` | Licensed music |
| `CONTROLS_TITLE` | Controls |
| `SAVE_TITLE_SAVE` | SAVE GAME |
| `SAVE_TITLE_LOAD` | LOAD GAME |
| `SAVE_QSAVE` | QUICK SAVE {Input_QuickSave} |
| `SAVE_QLOAD` | LOAD LAST {Input_QuickLoad} |
| `SAVE_SAVE` | SAVE |
| `SAVE_LOAD` | LOAD |
| `SAVE_DELETE` | DELETE |
| `SAVE_CONFIRM_OVERWRITE` | Are you sure you want to overwrite? |
| `SAVE_ENTER_NAME` | Save name: |
| `SAVE_CONFIRM_DELETE` | Are you sure you want to delete? |
| `SAVE_INVALID` | Invalid file name |
| `QUIT_CONFIRM` | Are you sure you want to quit? |
| `DIFFICULTY_TITLE` | CHOOSE DIFFICULTY |
| `DIFFICULTY_PEACEFUL` | PEACEFUL |
| `DIFFICULTY_PEACEFUL_SUB` | You'll miss all the fun |
| `DIFFICULTY_EASY` | EASY |
| `DIFFICULTY_EASY_SUB` | Not that easy |
| `DIFFICULTY_NORMAL` | NORMAL |
| `DIFFICULTY_NORMAL_SUB` | Sorry, I meant hard |
| `DIFFICULTY_HARD` | HARD |
| `DIFFICULTY_HARD_SUB` | Rename the game to 'Dig and Die' |
| `DIFFICULTY_BRUTAL` | BRUTAL |
| `DIFFICULTY_BRUTAL_SUB` | Forget it |
| `DIFFICULTY_TOOLTIP` | Recommended difficulty for new players is EASY. When surviving the night is not challenging enough, try a higher difficulty. |
| `LOADING` | LOADING {1}%\n\n{2} |
| `LOADING_ERROR` | Cannot load this saved game, the file is not valid (error: {1}). |
| `LOADING_ERROR_preV0`.3 | Cannot load this game, because the file is corrupted or was saved with an older version of the game (before the v0.3 update). |
| `GENERATION_START` | Creating land... |
| `GENERATION_LIGHT` | Creating lights... |
| `GENERATION_WATER` | Creating water... |
| `GENERATION_PLANTS` | Creating vegetation... |
| `GENERATION_FINAL` | World generation finalization... |
| `CREDITS` | CREDITS |
| `HELP_NEXT` | NEXT |
| `HELP_PREV` | PREVIOUS |
| `HELP_CLOSE` | CLOSE |
| `MULTI_TITLE` | MULTIPLAYER |
| `MULTI_NEW` | NEW GAME |
| `MULTI_LOAD` | LOAD GAME |
| `MULTI_JOIN` | JOIN |
| `MULTI_OPEN_CHAT` | Steam Chat |
| `MULTI_ENTER_PASS` | Enter password: |
| `MULTI_ENTER_PASSWRONG` | Wrong password |
| `MULTI_REFRESH` | REFRESH |
| `MULTI_HOST` | HOST |
| `MULTI_GAMENAME` | GAME NAME |
| `MULTI_PARAMS` | PARAMETERS |
| `MULTI_DIFFICULTY` | DIFFICULTY |
| `MULTI_NB_DAYS` | DAY |
| `MULTI_NB_PLAYERS` | PLAYERS |
| `MULTI_PING` | PING |
| `MULTI_OPTIONS_TITLE` | GAME OPTIONS |
| `MULTI_OPTIONS_GAMENAME` | Game Name: |
| `MULTI_OPTIONS_DIFF` | Difficulty: |
| `MULTI_OPTIONS_VISIBILITY` | Visibility: |
| `MULTI_OPTIONS_PASS` | Password: |
| `MULTI_OPTIONS_START` | START |
| `MULTI_OPTIONS_VISIBILITY_PUBLIC` | PUBLIC |
| `MULTI_OPTIONS_VISIBILITY_FRIENDS` | FRIENDS |
| `MULTI_OPTIONS_VISIBILITY_SOLO` | SOLO |
| `MULTI_KICK` | Kick |
| `MULTI_BAN` | Ban |
| `MULTI_MODE` | WORLD |
| `MULTI_OPTIONS_MODE` | World: |
| `CHARACTER_PANEL` | CHARACTER CUSTOMIZATION |
| `CHARACTER_GENDER` | Gender: |
| `CHARACTER_GENDER_M` | Male |
| `CHARACTER_GENDER_F` | Female |
| `CHARACTER_SKIN_COLOR` | Skin Tone: |
| `CHARACTER_HAIR_STYLE` | Hair Style: |
| `CHARACTER_HAIR_COLOR` | Hair Color: |
| `CHARACTER_EYES_COLOR` | Eyes Color: |
| `CHARACTER_RANDOM` | Random |
| `COMMON_CHEATED` | Ultimate items: |
| `COMMON_CREATIVE` | Creative Mode: |
| `COMMON_EVENTS` | Hazardous Environment: |
| `COMMON_EVENTS_TOOLTIP` | Random and often catastrophic events occur regularly. At your own risk... |
| `COMMON_NO_ACHIEV` | This option deactivates achievements. |
| `COMMON_CHEAT_WARNING` | Are you sure you want to play creative mode? If you haven't finished the game it will REALLY spoil it for you. Think again, consider your options! |
| `HELP_P1` | HELP: BASICS |
| `HELP_P1_1` | {1}Game Objective{2}: To build a rocket ship so you can escape the planet.&nbsp; |
| `HELP_P1_2` | {1}Short-Term Goal{2}: Survive the nightly attacks of multiple groups of monsters every night by building defenses. |
| `HELP_P1_3` | {1}{Input_Left}, {Input_Right}, {Input_Up}{2} to move and jump.&nbsp; |
| `HELP_P1_4` | {1}{Input_QuickSave}{2} and {1}{Input_QuickLoad}{2} to QuickSave and Quickload. |
| `HELP_P2` | HELP: INVENTORY AND ITEM BAR |
| `HELP_P2_1` | {1}Inventory{2}: {1}{Input_Inventory}{2} to open or close it.&nbsp; |
| `HELP_P2_2` | {1}Items bar{2}: To easily use items in your inventory, place them on the items bar by double-clicking on them or dragging and dropping them. |
| `HELP_P2_3` | {1}Select an item{2} by clicking on it or pressing {1}[1]{2}, {1}[2]{2}, {1}[3]{2}, etc. Go back the previous selection with {1}{Input_LastSelection}{2}. |
| `HELP_P3` | HELP: ACTIONS |
| `HELP_P3_1` | {1}To shoot{2} with the selected weapon: {Input_Fire}. Shoot sparingly to avoid weapon overheating. |
| `HELP_P3_2` | {1}To mine resources or retrieve items: {Input_Miniaturizor}{2} (a Miniaturizor must be on the item bar). {1}{Input_Fire} to repair{2} if the miniaturizor is selected. |
| `HELP_P3_3` | {1}To activate{2} a potion, or {1}toggle{2} a passive device, {1}{Input_Miniaturizor} on its icon{2}, or select it and {Input_Fire} anywhere. |
| `HELP_P4` | HELP: CRAFT & BUILD |
| `HELP_P4_1` | {1}To place an item on the ground{2}, select it and click on a cell near you, or just drag and drop the item (tip: you can place dirt, but not rock). |
| `HELP_P4_2` | {1}To create new items{2}, place an Auto-Builder on the ground and press {1}{Input_Use}{2}. Then click on the items you want to craft. You must have all the recipe  |ingredients.
| `HELP_P4_3` | {1}TIPS{2}: {1}To prevent water from flooding your base{2}, build a solid roof and place entrance steps. |
| `HELP_P4_4` | {1}TIPS{2}: Constructions will collapse if not supported. But underground constructions are anchored to the background and will always be stable. |
| `HELP_P5` | HELP: NIGHT DEFENSE |
| `HELP_P5_1` | {1}At night a lot of monsters will attack you{2}. Prepare yourself with good weapons and wisely placed turrets. |
| `HELP_P5_2` | {1}TIPS{2}: Do not try to prevent the monster from getting to you by locking yourself inside walls. {1}Leave some well protected open entrances{2}. |
| `HELP_P5_3` | {1}Only the species you have already provoked by killing one will attack you at night{2}: be sure to be well prepared before killing a new species. |
| `HELP_P5_4` | {1}TIPS{2}: If you manage to survive the night without building a few turrets, that means you chose a game difficulty that is too easy! |
| `HELP_P6` | HELP: TIPS |
| `HELP_P6_1` | Most weapons have recoil: shoot below you to jump much higher! |
| `HELP_P6_2` | If you fall into a dark place, shoot your weapon to get a flash of light. |
| `HELP_P6_3` | {1}What to do at the start:{2}\n1) Pick-up the items on ground near the crashed ship.\n2) Get some minerals, materials and monster drops from around you.\n3) Use them to craft turrets and better weapons.\n4) Prepare your defenses to survive the first night! |
| `HELP_P7` | HELP: MULTIPLAYER |
| `HELP_P7_1` | If the ping is higher than 100, you will experience a lot of lag. |
| `HELP_P7_2` | Here you can see if the host has modified some custom parameters (more info in the wiki). |
| `HELP_P7_3` | Press {Input_Enter} to {1}write and send chat messages{2}, and {Input_PlayersList} to see the players list. |
| `HELP_P7_4` | You can {1}drag and drop items onto other player's names{2} to give items directly to them (even when very far away), or drag and drop them onto the ground to throw them. |
| `HELP_P7_5` | In multiplayer you will {1}respawn at death, and drop a bit of minerals{2} (depending of the difficulty level). Bosses will respawn too (after one day). |
| `HELP_P7_6` | The host can {1}save{2}, {1}reload{2}, and use the chat commands: {1}/kick player-name{2}, and {1}/param variable = new-value{2}. More info in the wiki. |
| `AI_10` | Wake up Captain! |
| `AI_20` | I don't want to stay in this wreckage forever. |
| `AI_30` | Don't worry about me just yet. Worry about staying alive! |
| `AI_40` | This planet's data is in my files. The life forms here get particularly aggressive at night if you disturb them. And I think we crash landed on top of something, I can detect some dead corpses under the wreckage... too late to play the peaceful ambassador! |
| `AI_50` | Prepare yourself before the sun goes down! |
| `AI_60` | Use your Auto-Builder to craft some turrets and better weapons. |
| `AI_70_1` | A lot of scrap metal broke off during the crash. Search the area for it! |
| `AI_70_2` | Your Auto-Builder should be able to process scrap metal back into useful Iron. |
| `AI_70_3` | They will surely attack in the night...if you provoke them! |
| `AI_70_4` | Killing even 1 of their kind will provoke the entire species. |
| `AI_70_5` | If I were you I would craft a better gun. |
| `AI_70_6` | Place some turrets to help protect yourself during the night. |
| `AI_70_7` | I detect flying insects nearby that seem to give off unusually large amounts of energy! |
| `AI_70_8` | You could dig a cavern and use the solid rocks to protect your back. |
| `AI_70_9` | If you think they are about to kill you, run! Use the kick-back from strong weapons fire to propel you even faster. |
| `AI_1000` | You survived the night, well done! |
| `AI_1010` | Now we need a rocket built to escape this isolated planet. |
| `AI_1020` | Craft better Auto-Builders until you are able to build rocket parts. |
| `AI_1030_1` | You may need some rare materials, although everything can be found on this planet. |
| `AI_1030_2` | The Auto-Builder technology has been calibrated to use only local materials. |
| `AI_1030_3` | Craft an Auto-Builder MK II, so that you can build better items! |
| `AI_1030_4` | I advise against exploring in the dark underground, until you have some good lights. |
| `AI_1030_5` | Light source items are crafted with the Auto-Builder MK II, so make one! |
| `AI_1030_6` | Your job at CRAFT & Co is to sell these Autobuilder contraptions...don't tell me you don't know how to use them! |
| `AI_1030_7` | In my files I can see this planet has a very humid climate. Try not to build your base in floodable areas. |
| `AI_1030_8` | Dead monster's body parts are very valuable for the Auto-Builder, unfortunately, their blood turns radioactive at night, making those parts unusable. |
| `AI_2000` | You did it, you made a Mark II Auto-Builder! Nicely done. |
| `AI_2010_1` | Explore and mine underground if you're looking for a good source of Iron or Coal. |
| `AI_2010_2` | Build solid, stable walls to better fortify your base. |
| `AI_2010_3` | Scanners indicate uncommon plant life to the far west. They could help you craft the Mark III Auto-Builder. |
| `AI_2010_4` | Don't forget to craft lights to find your way in the subterranean depths. |
| `AI_2010_5` | You can build bridges and towers if done with care, you know. |
| `AI_2010_6` | Stabilize your structures by placing more walls and Iron Supports underneath and beside unstable looking structures. |
| `AI_2010_7` | Stability of your structures factor in how much weight is being supported. |
| `AI_2010_8` | In case you didn't realize it by now, I am your ship's Artificial Intelligence. |
| `AI_2010_9` | Wasn't this your first interstellar voyage? How did you manage to crash us already? |
| `AI_2010_11` | You just had to choose the wettest tropical rain forest planet in this Sector to crash on, didn't you! |
| `AI_2010_12` | Try to build a roof and some steps at the entrances of your base if you don't want the water to flood it. |
| `AI_2010_13` | Do you know you can grow all the plants and trees you see around here? Just transplant them or their seed, and if their living conditions are met they will grow and spread quite fast. |
| `AI_2010_14` | Most plants require some wet dirt and enough light to grow. Some of them require a specific soil, or to be immersed in water. |
| `AI_3000` | You now have a Mark III Auto-Builder, excellent! |
| `AI_3010_1` | I have completed a scan of the area and have located some Aluminum, but it is very deep underground. |
| `AI_3010_2` | Apologies for my bad English, my primary language is C++. |
| `AI_3010_3` | Hurry up and build a rocket so that I can upload my software and we can get off this rock! |
| `AI_3010_4` | I have scanned a plant with rare properties that grows only at high altitudes. Check the mountain to the East. |
| `AI_3010_5` | Gas Rock may be our ticket out of here, but the only traces I'm detecting are strangely above us. Search the skies! |
| `AI_3010_6` | Please hurry, I'm getting quite bored here. |
| `AI_3010_7` | Don't just stand around talking to me all day. Move your ass! |
| `AI_3010_8` | If I were you I would try not to prevent the monsters from coming during the night. I would let them come and kill them off, one by one. |
| `AI_3010_10` | Some rare plants require very specific conditions to grow. Like high water pressure, or no light at all. |
| `AI_3010_11` | Did you know that the water you can see here is not actually water? It's Polywater, a polymerized form of water which has the property of being compressible. Lucky for you, you didn't try to drink it! |
| `AI_2010_10` | I hope you plan to build me a nice little drone to use. I'm stuck here. |
| `AI_DRONE_LAUNCH_IT` | Now launch that drone so I can upload myself into it! |
| `AI_DRONE_T1` | Yeah baby! Feels good! |
| `AI_DRONE_T2` | Yeah, I've got a laser now! Fear me little monsters! |
| `AI_DRONE_T3` | Power overwhelming! |
| `AI_DRONE_BETTER_HERE` | Are you kidding me? I'm better in this one! |
| `AI_DRONE_BACK_IN_SHIP` | What am I doing back here? What happened to my drone! |
| `AI_DRONE_GOT_YOU` | Got you |
| `AI_DRONE_MONSTER_KILL` | M-M-M-Monster Kill! |
| `AI_VOLCANO` | Caution, this volcanic basalt emits radiation that causes interferences with the Jetpack. |
| `AI_ARMOR` | It seems that since you wear this very strong armor, weakest monsters won't dare to attack you. |
| `AI_4000` | Mark IV Auto-Builder, way to go! Look at all those new shiny items you can build. |
| `AI_4010_1` | I don't have much more advice for you, you seem to finally be getting the hang of this situation. |
| `AI_4010_3` | Explore further, always further. |
| `AI_3010_9` | Be very careful if you explore to the far west deep underground, I can sense an extremely strong life-form signature. |
| `AI_4010_2` | I should tell you that my sensors detected another strange life-form at high altitude. It looks like those little firefly insects, but with a much stronger energy signature! |
| `AI_BOSS_DWELLER` | My sensors cannot pass through this mountain's basalt minerals. Be careful when you explore its tunnels, I've no idea what you may find there. |
| `AI_BASALT` | Old basalt looks incredibly resistant, but the Miniturizor MK5 should be able to handle some of the recent formations |
| `AI_OLD_BASALT` | This old basalt looks too strong even for the Miniaturizor MK5. But some explosive should do the job. |
| `AI_ORGANIC` | I detect a very strange... thing... a life-form... I'm not really sure. It's somewhere far East of here. |
| `AI_Lightonium` | You might want to preserve some of those luminous rocks. Their light looks powerful enough to power solar panels! |
| `AI_5000` | Mark V Auto-Builder, finally! Now you have access to building a rocket to get us off this damned planet! What are you waiting for? |
| `AI_5010_1` | Explore further, always further! |
| `AI_END_1` | Ok I just uploaded myself into the rocket! Preparing for launch! |
| `AI_END_2` | Engine heating will take some time, and it will surely attract monsters from far away... be ready to protect me! I mean, protect the rocket! |
| `AI_END_3` | The doors must be sealed before continuing the launch sequence. Get in! |
| `AI_END_4` | And off we go! |
| `AI_6000` | Time for revenge! |
| `AI_6001` | Let's have fun! |
| `AI_MINERALS_NEAR` | I detect some precious minerals in the vicinity! |
| `MESSAGE_OLD_BUILD` | Warning: your game version (build {1}, branch '{2}') has to be updated in order to prevent bugs in multiplayer. Steam will automatically update the game after you quit it. |
| `INPUT_Debug` | Debug |
| `LOADING_HOST_RELOAD` | Host is reloading a previous save. Please wait... |
| `DEV_MODE` | Dev Mode |

> [!NOTE]
> Localization IDs that are not used anywhere in the game are included (e.g., `IITEM_MINERALMATERIAL`, `I1000`, `I_gunLightSword`).
>
> Trailing whitespaces in the localization text are preserved (`&nbsp;` is used).

## Environments

| ID | Localized Name | Duration | Modified Fields |
| -- | -------------- | -------- | --------------- |
| `heatWave` | HEAT WAVE | 240s (4m) | `m_rainType=0`, `plantsOnAirTakeFireChance=0.02`, `m_fastEvaporationEverywhere=true` |
| `rainFlood` | RAIN FLOOD | 180s (3m) | `m_rainType=2`, `m_rainQuantityModifier=3` |
| `meteorShower` | METEOR SHOWER | 60s (1m) | `m_meteorShowerYMax=940`, `m_meteorShowerYMin=880`, `m_preventSave=true`, `m_minDay=6` |
| `volcanoEruption` | VOLCANO ERUPTION | 780s (13m) | `m_eruption=true`, `m_minDay=6` |
| `earthquake` | EARTHQUAKE | 10s (0.1m) | `m_buildingsGravityMult=1.5`, `m_shakeCam=true` |
| `quietNight` | QUIET NIGHT | 108s (1.8m) | `m_isNightEnv=true`, `m_nightSpawnMultiplier=0` |
| `restlessNight` | RESTLESS NIGHT | 108s (1.8m) | `m_isNightEnv=true`, `m_nightSpawnMultiplier=1.5` |
| `gravityWaves` | GRAVITY WAVES | 60s (1m) | `m_buildingsGravityMult=0.7`, `m_unitsGravityMult=0.7` |
| `acidWater` | ACIDIC WATERS | 180s (3m) | `m_acidWater=true` |
| `drowsiness` | DROWSINESS | 120s (2m) | `m_monsterSpeedMult=0.4` |
| `matingSeason` | MATING SEASON | 120s (2m) | `m_isDayEnv=true`, `m_monsterSpeedMult=2`, `m_monsterAggroDistMult=5` |
| `luckyDay` | LUCKY DAY | 60s (1m) | `m_isDayEnv=true`, `m_monsterDropMult=100`, `m_criticalMult=100` |
| `sunEclipse` | SUN ECLIPSE | 120s (2m) | `m_isDayEnv=true`, `m_sunEclipse=true` |
| `mist` | MIST | 120s (2m) | `m_mist=true` |
| `emp` | ELECTROMAGNETIC DISTURBANCES | 120s (2m) | `m_isNightEnv=true`, `m_emp=true` |
| `sharkstorm` | SHARKSTORM | 120s (2m) | `m_isDayEnv=true`, `m_rainType=2`, `m_rainQuantityModifier=2`, `m_rainSharksYMax=940`, `m_rainSharksYMin=880`, `m_minDay=6` |
