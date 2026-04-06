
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

| Name            | Min/Max altitude | Min/Max light | Min/Max water above | Min/Max water in mineral | Fire proof | Grows on minerals         | Grow chance <br/> (no nearby plants) | Max nearby plants |
| --------------- | ---------------- | ------------- | ------------------- | ------------------------ | ---------- | ------------------------- | ------------------------------------ | ----------------- |
| dirt (grass)    | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌          |                           | 0.2%                                 |                   |
| dirtRed (grass) | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌          |                           | 0.2%                                 |                   |
| silt (grass)    | 280/1024         | 64/255        | 0.1/9               | 0.01/9                   | ❌          |                           | 0.2%                                 |                   |
| tree            | 280/1024         | 95/255        | 0/0.8               | 0.01/1                   | ❌          | `dirt`, `dirtRed`         | 0.2%                                 | 0                 |
| treePine        | 280/1024         | 95/255        | 0/0.8               | 0.01/1                   | ❌          | `dirt`                    | 0.2%                                 | 0                 |
| treeWater       | 280/1024         | 64/255        | 1.1/90              | 0.01/1                   | ❌          | `silt`                    | 0.2%                                 | 0                 |
| treeSky         | 0/1024           | 95/255        | 0/0.8               | 0/1                      | ❌          | `dirtSky`                 | 0.2%                                 | 2                 |
| treeGranit      | 0/280            | 95/255        | 0/1                 | 0/1                      | ❌          | `dirt`                    | 0.2%                                 | 2                 |
| bush            | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌          | `dirt`, `dirtRed`         | 0.2%                                 | 1                 |
| flowerBlue      | 280/1024         | 95/255        | 0/0.2               | 0.01/9                   | ❌          | `dirt`                    | 0.2%                                 | 1                 |
| flowerWhite     | 0/1024           | 95/255        | 0/0.2               | 0.01/9                   | ❌          | `dirtBlack`               | 0.2%                                 | 1                 |
| fernRed         | 280/1024         | 95/255        | 0/1.4               | 0.01/9                   | ❌          | `dirtRed`                 | 0.2%                                 | 1                 |
| waterBush       | 280/1024         | 64/255        | 0.15/1.7            | 0.01/9                   | ❌          | `dirt`, `silt`, `dirtRed` | 0.2%                                 | 1                 |
| waterLight      | 280/1024         | 0/255         | 0.15/90             | 0.01/9                   | ❌          | `dirt`, `silt`, `dirtRed` | 0.2%                                 | 0                 |
| waterCoral      | 280/1024         | 64/255        | 1.7/90              | 0.01/9                   | ❌          | `dirt`, `silt`, `dirtRed` | 10.2%                                | 1                 |
| blackGrass      | 0/1024           | 0/25          | 0/0.2               | 0/1                      | ❌          | `dirtBlack`               | 0.2%                                 | 1                 |
| blackMushroom   | 0/1024           | 0/25          | 0/0.2               | 0/1                      | ❌          | `dirtBlack`               | 0.2%                                 | 1                 |
| skyBush         | 0/1024           | 95/255        | 0/0.2               | 0/1                      | ❌          | `dirtSky`                 | 0.2%                                 | 1                 |
| lavaFlower      | 0/1024           | 0/255         | 1/15                | 0/1                      | ✔️          | `lavaOld`                 | 0.2%                                 | 1                 |
| lavaPlant       | 0/1024           | 0/255         | 15/99               | 0/1                      | ✔️          | `lavaOld`                 | 0.2%                                 | 1                 |
| bushGranit      | 0/280            | 95/255        | 0/1                 | 0/1                      | ❌          | `dirt`                    | 0.2%                                 | 1                 |
| organicHair     | 0/1024           | 95/255        | 0/1                 | 0/1                      | ❌          | `organicRock`             | 0.2%                                 | 12                |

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

| ID  | Code Name          | Tier | Speed | HP    | Armor | Size       | Emit Light | Regen Speed | Can Dive | Immune To Fire | Skip Cols On Platforms | Is Spawn Priority |
| --- | ------------------ | ---- | ----- | ----- | ----- | ---------- | ---------- | ----------- | -------- | -------------- | ---------------------- | ----------------- |
| 1   | `player`           | -1   | 5     | 50    | 0     | (0.6, 0.8) | #000000  | 0.005       | ❌        | ❌              | ❌                      | ✔️                 |
| 2   | `playerLocal`      | -1   | 5     | 50    | 0     | (0.6, 0.8) | #000000  | 0.005       | ❌        | ❌              | ❌                      | ✔️                 |
| 3   | `defense`          | -1   | 5     | 10    | 0     | (0.0, 0.0) | #000000  | 0           | ❌        | ❌              | ❌                      | ❌                 |
| 4   | `drone`            | -1   | 8     | 200   | 2     | (0.3, 0.3) | #000000  | 0           | ❌        | ❌              | ✔️                      | ❌                 |
| 5   | `droneCombat`      | -1   | 8     | 300   | 4     | (0.4, 0.4) | #000000  | 0           | ❌        | ❌              | ✔️                      | ❌                 |
| 6   | `droneWar`         | -1   | 8     | 400   | 6     | (0.6, 0.6) | #000000  | 0           | ❌        | ❌              | ✔️                      | ❌                 |
| 7   | `hound`            | 1    | 4     | 10    | 0     | (0.8, 0.5) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 8   | `firefly`          | 1    | 2     | 10    | 0     | (0.5, 0.8) | #3FDDFF  | 0.02        | ❌        | ❌              | ❌                      | ❌                 |
| 9   | `fireflyRed`       | 2    | 2     | 50    | 0     | (0.5, 0.8) | #FAD5CE  | 0.02        | ❌        | ❌              | ❌                      | ❌                 |
| 10  | `dweller`          | 2    | 2     | 35    | 2     | (0.8, 0.5) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 11  | `fish`             | 2    | 1.5   | 35    | 2     | (0.8, 0.7) | #000000  | 0.3         | ✔️        | ❌              | ❌                      | ❌                 |
| 12  | `bat`              | 2    | 7     | 50    | 0     | (0.5, 0.8) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 13  | `houndBlack`       | 3    | 4     | 85    | 0     | (0.8, 0.5) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 14  | `fireflyBlack`     | 3    | 2     | 100   | 0     | (0.6, 0.9) | #A2A2A2  | 0.02        | ❌        | ❌              | ❌                      | ❌                 |
| 15  | `dwellerBlack`     | 3    | 2.5   | 70    | 3     | (0.8, 0.5) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 16  | `fishBlack`        | 3    | 1.5   | 60    | 3     | (0.8, 0.7) | #000000  | 0.3         | ✔️        | ❌              | ❌                      | ❌                 |
| 17  | `batBlack`         | 3    | 7     | 100   | 0     | (0.5, 0.8) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 18  | `bossMadCrab`      | 3    | 2     | 3000  | 6     | (3.8, 4.8) | #000000  | 0.003       | ❌        | ❌              | ✔️                      | ✔️                 |
| 19  | `shark`            | 4    | 4.5   | 120   | 2     | (0.8, 0.5) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 20  | `fireflyExplosive` | 4    | 4     | 120   | 0     | (0.7, 0.8) | #3FDDFF  | 0.02        | ❌        | ❌              | ❌                      | ❌                 |
| 21  | `antClose`         | 4    | 4     | 200   | 4     | (0.7, 0.7) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 22  | `antDist`          | 4    | 3.5   | 200   | 2     | (0.7, 0.7) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 23  | `bossFirefly`      | 4    | 2     | 5000  | 0     | (3.8, 3.8) | #3FDDFF  | 0.003       | ❌        | ❌              | ✔️                      | ✔️                 |
| 24  | `bossDweller`      | 4    | 2     | 4000  | 10    | (5.0, 3.0) | #000000  | 0.003       | ❌        | ✔️              | ✔️                      | ✔️                 |
| 25  | `lavaAnt`          | 5    | 4     | 300   | 0     | (0.7, 0.7) | #000000  | 0.02        | ✔️        | ✔️              | ❌                      | ❌                 |
| 26  | `lavaBat`          | 5    | 5     | 400   | 0     | (0.5, 0.8) | #000000  | 0.02        | ✔️        | ✔️              | ❌                      | ❌                 |
| 27  | `particleGround`   | 5    | 2.5   | 400   | 5     | (0.8, 0.5) | #000000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 28  | `particleBird`     | 5    | 2     | 300   | 5     | (0.6, 0.9) | #000000  | 0.02        | ❌        | ❌              | ❌                      | ❌                 |
| 29  | `particleBird2`    | 5    | 2     | 400   | 7     | (0.6, 0.9) | #000000  | 0.02        | ❌        | ❌              | ❌                      | ❌                 |
| 30  | `balrogMini`       | 5    | 4     | 500   | 5     | (0.8, 0.5) | #AA0000  | 0.02        | ✔️        | ❌              | ❌                      | ❌                 |
| 31  | `bossBalrog`       | 5    | 8     | 10000 | 10    | (2.8, 5.8) | #000000  | 0.003       | ❌        | ✔️              | ✔️                      | ✔️                 |
| 32  | `bossBalrog2`      | 5    | 8     | 13000 | 15    | (2.8, 5.8) | #000000  | 0.003       | ❌        | ✔️              | ✔️                      | ✔️                 |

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

| Name                  | Radius | Dispersion Angle | Speed Start | Speed End | Light (HEX) | Go Through Enemies | Has Trail | Has Smoke | Pierce Armor | Explosion Radius | Inflame | Grenade Y Speed | Lava Quantity | Explosion Set Fire | Explosion Max Block Hp | Critics Rate |
| --------------------- | ------ | ---------------- | ----------- | --------- | ----------- | ------------------ | --------- | --------- | ------------ | ---------------- | ------- | --------------- | ------------- | ------------------ | ---------------------- | ------------ |
| `plasma`              | 0.25   | 0π               | 30          | 20        | #AD52CE     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `shotgun`             | 0.25   | 0.7π (40.107°)   | 35          | 15        | #AD52CE     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `snipe`               | 0.25   | 0π               | 50          | 40        | #AD52CE     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 25%          |
| `laser`               | 0.15   | 0.05π (2.865°)   | 35          | 35        | #FF5656     | ✔️                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `laserDrone`          | 0.15   | 0π               | 35          | 35        | #FF5656     | ✔️                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `rocket`              | 0.3    | 0.1π (5.73°)     | 20          | 30        | #CFCFCF     | ❌                  | ❌         | ✔️         | ❌            | 4                | ❌       | 0               | 0             | ❌                  | 0                      | 5%           |
| `megasnipe`           | 0.35   | 0π               | 50          | 40        | #AD52CE     | ✔️                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `zf0bullet`           | 0.15   | 0.1π (5.73°)     | 30          | 20        | #CFCFCF     | ❌                  | ✔️         | ❌         | ✔️            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `laserGatling`        | 0.15   | 0.15π (8.594°)   | 35          | 35        | #FF5656     | ✔️                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `grenade`             | 0.3    | 0π               | 30          | 10        | #000000     | ❌                  | ❌         | ❌         | ❌            | 4                | ❌       | -40             | 0             | ❌                  | 350                    | 5%           |
| `grenadeUltimate`     | 0.3    | 0π               | 30          | 10        | #000000     | ❌                  | ❌         | ❌         | ❌            | 4                | ❌       | -40             | 0             | ❌                  | -1                     | 5%           |
| `particlesShotgun`    | 0.35   | 0.7π (40.107°)   | 35          | 15        | #7BFFDF     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `particlesSnipTurret` | 0.45   | 0π               | 30          | 20        | #7BFFDF     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `particlesSnip`       | 0.45   | 0π               | 30          | 20        | #7BFFDF     | ✔️                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `flamethrower`        | 0.5    | 0.1π (5.73°)     | 25          | 15        | #FDEB75     | ✔️                  | ❌         | ❌         | ✔️            | 0                | ✔️       | 0               | 0             | ❌                  | -1                     | 5%           |
| `defenses`            | 0.2    | 0.1π (5.73°)     | 30          | 20        | #000000     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `firefly`             | 0.1    | 0.1π (5.73°)     | 8           | 6         | #D7F0FE     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `dweller`             | 0.1    | 0.1π (5.73°)     | 10          | 8         | #000000     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `dwellerBig`          | 0.3    | 0.1π (5.73°)     | 10          | 8         | #000000     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `particleSmall`       | 0.15   | 0.1π (5.73°)     | 10          | 8         | #7BFFDF     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `particleMedium`      | 0.3    | 0.1π (5.73°)     | 10          | 8         | #7BFFDF     | ❌                  | ❌         | ❌         | ❌            | 0                | ❌       | 0               | 0             | ❌                  | -1                     | 5%           |
| `fireballSmall`       | 0.15   | 0.1π (5.73°)     | 10          | 8         | #FF9D4E     | ❌                  | ❌         | ❌         | ❌            | 0                | ✔️       | 0               | 0             | ❌                  | -1                     | 5%           |
| `fireballBig`         | 0.3    | 0.1π (5.73°)     | 10          | 8         | #FF9D4E     | ❌                  | ❌         | ❌         | ❌            | 3                | ✔️       | 0               | 0             | ❌                  | -1                     | 5%           |
| `grenadeLava`         | 0.4    | 0π               | 25          | 20        | #FF9D4E     | ❌                  | ❌         | ❌         | ❌            | 4                | ❌       | -12             | 0.5           | ❌                  | -1                     | 5%           |
| `meteor`              | 0.4    | 0π               | 15          | 15        | #FF9D4E     | ❌                  | ❌         | ❌         | ❌            | 2                | ❌       | 0               | 0             | ✔️                  | -1                     | 5%           |