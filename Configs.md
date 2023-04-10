# Configs

## General (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `RadeonFriendly` | ONLY set this to true if you have graphical issues with the mod. It will disable all particle effects for the mod's prefabs which seem to give users with Radeon cards trouble for unknown reasons. If you have problems with lag it might also help to switchthis setting on. | `Setting type: Boolean` | `Default value: false` |

## HumanMiner (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `ToolTier` | The tier of the skeleton's tool: 0 (deerbone), 1 (bronze), 2 (iron), 3 (black metal). | `Setting type: Int32` | `Default value: 3` |
| `UpdateDelay` | The delay, in seconds, between rock/ore searching attempts. Attention: small values may impact performance. | `Setting type: Single` | `Default value: 6` |
| `LookRadius` | How far it can see rock/ore. High values may damage performance. | `Setting type: Single` | `Default value: 50` |
| `RoamRange` | How far it will randomly run to in search of rock/ore. | `Setting type: Single` | `Default value: 50` |
| `RockInternalIDsList` | The types of rock the miner will attempt to mine. Internal IDs only. | `Setting type: String` | `Default value: rock1_mistlands,rock1_mountain,rock1_mountain_frac,rock2_heath,rock2_heath_frac,rock2_mountain,rock2_mountain_frac,Rock_3,Rock_3_frac,rock3_mountain,rock3_mountain_frac,rock3_silver,rock3_silver_frac,Rock_4,Rock_4_plains,rock4_coast,rock4_coast_frac,rock4_copper,rock4_copper_frac,rock4_forest,rock4_forest_frac,rock4_heath,rock4_heath_frac,Rock_7,Rock_destructible,rock_mistlands1,rock_mistlands1_frac,rock_mistlands2,RockDolmen_1,RockDolmen_2,RockDolmen_3,silvervein,silvervein_frac,MineRock_Tin,MineRock_Obsidian` |

## HumanMinion (Client)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `Commandable` | If true, minions can be commanded individually with E (or equivalent) keybind. | `Setting type: Boolean` | `Default value: true` |
| `FollowDistance` | How closely a minion will follow you (0 = standing on top of you, 3 = default). | `Setting type: Single` | `Default value: 3` |
| `RunDistance` | How close a following minion needs to be to you before it stops running and starts walking (0 = always running, 10 = default). | `Setting type: Single` | `Default value: 3` |

## HumanMinion (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `DropOnDeath` | Whether a minion refunds anything when it dies. | `Setting type: DropType` | `Default value: JustResources` |
| `PackDroppedItemsIntoCargoCrate` | If set to true, dropped items will be packed into a cargo crate. This means they won't sink in water, which is useful for more valuable drops like Surtling Cores and metal ingots. | `Setting type: Boolean` | `Default value: true` |

## HumanWoodcutter (Server Synced)

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `ToolTier` | The tier of the skeleton's tool: 0 (stone), 1 (flint), 2 (bronze), 3 (iron) or 4 (black metal). | `Setting type: Int32` | `Default value: 3` |
| `UpdateDelay` | The delay, in seconds, between wood searching attempts. Attention: small values may impact performance. | `Setting type: Single` | `Default value: 6` |
| `LookRadius` | How far it can see wood. High values may damage performance. | `Setting type: Single` | `Default value: 50` |
| `RoamRange` | How far it will randomly run to in search of wood. | `Setting type: Single` | `Default value: 50` |

## MercenaryChest

| Setting | Description | Type | Default Value |
| ------- | ----------- | ---- | ------------- |
| `Allowed` | Whether making this is allowed or not. [Synced with Server] | `Setting type: Boolean` | `Default value: true` |
| `BuildCosts` | Materials needed to build. None or Blank will use Default settings. Format: <Prefab1>:<quantity>[[,<PreFab2>:<quantity>], ...] [Synced with Server] | `Setting type: String` | `Default value: Wood:25,Coins:100` |
| `ContainerWidth` | Inventory size = width * height = 4 * 4 = 16. [Synced with Server] | `Setting type: Int32` | `Default value: 4` |
| `ContainerHeight` | Inventory size = width * height = 4 * 4 = 16. [Synced with Server] | `Setting type: Int32` | `Default value: 4` |
| `RecruitmentInterval` | Every X seconds, attempt to recruit a mercenary [Synced with Server] | `Setting type: Single` | `Default value: 30` |
| `WarriorTier1Cost` | The items that are consumed when creating the Warrior Tier 1 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: CookedMeat:5,Club:1` |
| `WarriorTier2Cost` | The items that are consumed when creating the Warrior Tier 2 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:25` |
| `WarriorTier3Cost` | The items that are consumed when creating the Warrior Tier 3 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:50` |
| `WarriorTier4Cost` | The items that are consumed when creating the Warrior Tier 4 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:100` |
| `ArcherTier1Cost` | The items that are consumed when creating the Archer Tier 1 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: CookedMeat:5,ArrowWood:20` |
| `ArcherTier2Cost` | The items that are consumed when creating the Archer Tier 2 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:50,ArrowBronze:10` |
| `ArcherTier3Cost` | The items that are consumed when creating the Archer Tier 3 mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:100,ArrowIron:10` |
| `MinerCost` | The items that are consumed when creating the Miner mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:5,HardAntler:1` |
| `WoodcutterCost` | The items that are consumed when creating the Woodcutter mercenary. Please use a comma-delimited list of prefab names. [Synced with Server] | `Setting type: String` | `Default value: Coins:5,Flint:1` |
| `ArmorLeatherScrapsRequired` | The amount of LeatherScraps required to craft a minion in leather armor. [Synced with Server] | `Setting type: Int32` | `Default value: 2` |
| `ArmorBronzeRequired` | The amount of Bronze required to craft a minion in bronze armor. [Synced with Server] | `Setting type: Int32` | `Default value: 1` |
| `ArmoredIronRequired` | The amount of Iron required to craft a minion in iron armor. [Synced with Server] | `Setting type: Int32` | `Default value: 1` |
| `ArmorBlackIronRequired` | The amount of Black Metal required to craft a minion in black iron armor. [Synced with Server] | `Setting type: Int32` | `Default value: 1` |
