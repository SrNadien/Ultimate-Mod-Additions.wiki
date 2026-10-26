# Ultimate Mod Additions Wiki (English)

NeoForge 21.1.240 · Minecraft 1.21.1 · mod id `ultimatemodadditions`

Every piece of content in this mod is defined in JSON and, if KubeJS is installed, in scripts too.
Nothing is hardcoded: difficulties, drops, bags and trades can all be changed from a
datapack without recompiling anything.

The examples on this page use the namespace **`nadien_teaks:`**. Use your own — the mod never
looks at the namespace, only at the folder.

## Index

| Section | What it covers |
| --- | --- |
| [Datapacks](#datapacks) | Where the files go, how they reload, shared types |
| [Difficulties](#difficulties) | `uma/difficulty` — mob scaling |
| [Mob rules](#mob-rules) | `uma/mob_rules` — what each mob drops and how hard it is |
| [Loot bags](#loot-bags) | `uma/loot_bags` and `uma/loot_bag_additions` |
| [Trades](#trades) | `uma/trades` — the exchange stand |
| [Currency](#currency) | Coins, bills, the wallet, the ATM, jobs and claim rent |
| [Shop](#shop) | `/uma shop`, the exchange stand, one zone per mod and how to edit it |
| [Daily rewards](#daily-rewards) | `/uma daily` — daily, weekly and monthly |
| [Team account](#team-account) | `/uma money team` with FTB Teams |
| [Permissions](#permissions) | Nodes for LuckPerms and FTB Ranks |
| [Item bans](#item-bans) | `bans.json5`, `/uma ban` and what happens to a banned item |
| [Events](#events) | Charged bee, periodic boss, NPCs with missions, starting money and quest notice |
| [Coliseum](#coliseum) | The dimension, the amphitheatre, the portal and the key |
| [KubeJS](#kubejs) | The `UMA` binding and all of its methods |
| [Commands](#commands) | `/uma` and `/ums` |
| [Configuration](#configuration) | The config TOML |
| [Full example](#full-example) | One file of every kind, in JSON and in KubeJS |

## What the mod adds

| Thing | Id | What it does |
| --- | --- | --- |
| Coliseum dimension | `ultimatemodadditions:coliseum` | A dimension of its own holding a Roman amphitheatre the mod builds by itself. Mobs inside it are scaled by the active difficulty and drop coins and bags. |
| Coliseum portal | `ultimatemodadditions:coliseum_portal` | The block that fills a lit crying obsidian frame. Walk into it to travel; it checks the requirement per player. It cannot be crafted or picked up — it appears when a frame is lit. |
| Coliseum key | `ultimatemodadditions:coliseum_key` | Lights a portal. Right-click each of the four corners of a crying obsidian frame; on the fourth the key is consumed. Craftable, never buyable. |
| Exchange stand | `ultimatemodadditions:exchange_stand` | The shop as a block. It is 5×3 on the ground and 3 tall and the whole structure can be targeted. Right-click opens the [shop](#shop). |
| Coins and bills | `5_centavos` … `20_lucas` | Seventeen pieces of Argentine money: seven coins and ten bills. Mobs, chests, jobs and quests hand them out. |
| Wallet | `ultimatemodadditions:wallet` | Keeps a balance of up to 100 quintillion. Counts toward everything you buy. |
| ATM | `ultimatemodadditions:atm` | The bank. Takes your debit card and manages your account. |
| Debit card | `ultimatemodadditions:debit_card` | Your personal Visa card, the key to your account. Works at the exchange stand too. |
| Money changer egg | `ultimatemodadditions:flashero_spawn_egg` | Spawns El Tío To Flashero, the money changer villager. It is in the mod's creative tab. |
| Loot bags | `loot_bag_common` … `loot_bag_enchantment` | Eight rarities of container. Right-click to open one, sneak to open the stack. What comes out is defined in `uma/loot_bags/`. |

---

## Datapacks

### Where the files go

Everything lives under `data/<any_namespace>/uma/…`. The namespace does not matter, use your own.
Three places work:

- a normal datapack, in `world/datapacks/nadien_teaks/data/nadien_teaks/uma/…`
- the KubeJS folder, in `kubejs/data/nadien_teaks/uma/…`
- the mod itself, if you are building it

They reload with `/reload`. No restart needed.

### Folders

| Folder | What it defines |
| --- | --- |
| `uma/difficulty/` | Mob scaling profiles |
| `uma/mob_rules/` | Which mob uses which difficulty, and what it drops |
| `uma/loot_bags/` | The contents of each bag |
| `uma/loot_bag_additions/` | Extra drops added to bags that already exist |
| `uma/trades/` | Exchange stand offers |

### Shared types

#### Integer range

Wherever this page says *range*, you can write a plain number or an object:

```json
"count": 3
"count": { "min": 1, "max": 4 }
```

#### `match` — item and block filter

```json
"match": {
  "items": ["minecraft:diamond_pickaxe"],
  "tags": ["c:tools/pickaxe"],
  "blocks": ["minecraft:stone"],
  "block_tags": ["minecraft:mineable/pickaxe"],
  "regex": ["^minecraft:.*_ore$"],
  "exclude": ["minecraft:bedrock"]
}
```

- `items` and `tags` are checked against items; `blocks` and `block_tags` against blocks.
- `regex` runs on the full id (`minecraft:diamond`) and is only consulted when nothing matched by
  list or tag.
- `exclude` beats everything else.

#### `entity` — entity filter

```json
"entity": {
  "entities": ["minecraft:zombie"],
  "tags": ["minecraft:skeletons"],
  "regex": ["^minecraft:.*_zombie$"],
  "categories": ["monster"],
  "exclude": ["minecraft:villager"],
  "boss": true,
  "baby": false
}
```

- `categories` accepts `monster`, `creature`, `ambient`, `water_creature`, `axolotls`,
  `underground_water_creature`, `water_ambient` and `misc`.
- `boss` looks at the `c:bosses` tag.
- If you leave `entities`, `tags` and `regex` empty it matches **any** entity that passes the
  remaining filters.

#### `components`

Any entry that hands out an item accepts `components`, using the 1.21 component format:

```json
{
  "item": "minecraft:enchanted_book",
  "components": {
    "minecraft:stored_enchantments": { "levels": { "minecraft:mending": 1 } }
  }
}
```

---

## Difficulties

`data/<namespace>/uma/difficulty/<id>.json`

A difficulty profile is a bundle of multipliers applied to a mob when it spawns. `easy`, `normal`,
`hard` and `nightmare` ship with the mod.

```json
{
  "name": "Hard",
  "health_multiplier": 2.5,
  "damage_multiplier": 1.75,
  "speed_multiplier": 1.1,
  "armor_bonus": 4.0,
  "armor_toughness_bonus": 2.0,
  "knockback_resistance": 0.2,
  "follow_range_bonus": 12.0,
  "experience_multiplier": 2.0,
  "coin_multiplier": 2.0,
  "bag_chance_bonus": 0.05,
  "extra_loot_rolls": 1,
  "glowing": false,
  "effects": [
    { "effect": "minecraft:strength", "amplifier": 0, "duration": -1, "chance": 1.0 }
  ],
  "equipment": {
    "mainhand": { "item": "minecraft:netherite_sword", "chance": 0.35, "drop_chance": 0.02 }
  }
}
```

### Fields

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | — | Display name, optional |
| `health_multiplier` | double | 1.0 | Multiplies max health |
| `damage_multiplier` | double | 1.0 | Multiplies attack damage |
| `speed_multiplier` | double | 1.0 | Multiplies movement speed |
| `armor_bonus` | double | 0.0 | Adds armor |
| `armor_toughness_bonus` | double | 0.0 | Adds armor toughness |
| `knockback_resistance` | double | 0.0 | Adds knockback resistance (0–1) |
| `follow_range_bonus` | double | 0.0 | Adds follow range |
| `experience_multiplier` | double | 1.0 | Multiplies dropped experience |
| `coin_multiplier` | double | 1.0 | Multiplies dropped coins |
| `bag_chance_bonus` | double | 0.0 | Adds to the loot bag chance |
| `extra_loot_rolls` | int | 0 | Extra loot rolls |
| `glowing` | boolean | false | Leaves the mob glowing |
| `effects` | list | empty | Permanent or timed potion effects |
| `equipment` | object | empty | Gear per slot |

### `effects`

```json
{ "effect": "minecraft:strength", "amplifier": 0, "duration": -1, "chance": 1.0 }
```

`duration: -1` is permanent. `chance` runs from 0 to 1.

### `equipment`

The keys are slots: `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`.

```json
"equipment": {
  "head":  { "item": "minecraft:netherite_helmet", "chance": 0.5, "drop_chance": 0.01 },
  "chest": { "item": "minecraft:netherite_chestplate", "chance": 0.5 }
}
```

| Field | Default | What it does |
| --- | --- | --- |
| `item` | required | What gets equipped |
| `count` | 1 | Amount |
| `chance` | 1.0 | Chance the mob carries it |
| `drop_chance` | 0.085 | Chance it drops on death |
| `components` | — | Item components |

### How the difficulty is chosen

1. If the matching mob rule carries `difficulty`, that profile is used.
2. If it carries `inline_difficulty`, that inline profile is used.
3. Otherwise the Coliseum's active difficulty is used (`/uma difficulty set`).

See [Mob rules](#mob-rules).

---

## Mob rules

`data/<namespace>/uma/mob_rules/<id>.json`

They decide which difficulty each mob uses and what it drops when it dies. They are checked from
highest to lowest `priority`; the first one that matches wins.

```json
{
  "priority": 0,
  "match": { "categories": ["monster"] },
  "dimensions": ["ultimatemodadditions:coliseum"],
  "difficulty": "ultimatemodadditions:hard",
  "replace_vanilla_drops": true,
  "experience_multiplier": 2.0,
  "stop_matching": false,
  "drops": [
    { "item": "minecraft:diamond", "count": { "min": 1, "max": 3 }, "chance": 0.5, "looting_bonus": 0.1 },
    { "loot_table": "minecraft:chests/simple_dungeon", "chance": 0.1 },
    { "bag": "ultimatemodadditions:epic", "chance": 0.02 }
  ],
  "coins": [ { "tier": "100_mangos", "count": { "min": 1, "max": 3 }, "chance": 0.5 } ],
  "bags":  [ { "bag": "ultimatemodadditions:common", "chance": 0.06 } ]
}
```

### Fields

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `priority` | int | 0 | Higher is checked first |
| `match` | entity filter | anything | Which mobs it applies to |
| `dimensions` | list of ids | empty = all | Which dimensions it applies in |
| `difficulty` | id | — | Difficulty profile to use |
| `inline_difficulty` | object | — | An inline profile instead of `difficulty` |
| `replace_vanilla_drops` | boolean | false | Wipes the mob's vanilla loot |
| `drops` | list | empty | Custom loot |
| `coins` | list | empty | Coins it drops |
| `bags` | list | empty | Bags it drops |
| `experience_multiplier` | double | 1.0 | Multiplies dropped experience |
| `stop_matching` | boolean | false | Stops the search even if nothing applies |

The filter goes in `match` and uses the [entity filter](#entity--entity-filter) format.

### `drops`

Every entry can hand out an item, a loot table or a bag.

| Field | Default | What it does |
| --- | --- | --- |
| `item` | — | Item to drop |
| `count` | 1 | Amount (range) |
| `chance` | 1.0 | Chance, 0 to 1 |
| `weight` | 1 | Only used inside bags |
| `looting_bonus` | 0.0 | Added to `chance` per level of Looting |
| `components` | — | Item components |
| `loot_table` | — | Rolls a whole loot table |
| `bag` | — | Hands out a bag by id |

If `bag` is present, `item` is ignored.

### `coins`

```json
{ "tier": "100_mangos", "count": { "min": 1, "max": 3 }, "chance": 0.5 }
```

`tier` is the denomination, as an item id (`"5_centavos"`, `"2_mangos"`, `"10_lucas"`). The old numbers
(`"500"`) and the names `bronze`, `silver`, `gold` and `platinum` are still accepted.

The final amount is multiplied by the difficulty's `coin_multiplier`.

### `bags`

```json
{ "bag": "ultimatemodadditions:common", "count": 1, "chance": 0.06 }
```

The difficulty's `bag_chance_bonus` is added to `chance`.

---

## Loot bags

### `uma/loot_bags/<id>.json`

Every file is one bag. Make as many as you like: `tier` decides which of the eight items it rides
on, and with that its texture and rarity.

```json
{
  "name": "Epic Bag",
  "tier": "epic",
  "color": 12213503,
  "sort_order": 30,
  "rolls": { "min": 3, "max": 5 },
  "unique_rolls": true,
  "announce": false,
  "open_sound": "ultimatemodadditions:loot_bag_open",
  "guaranteed": [
    { "item": "ultimatemodadditions:100_mangos", "count": { "min": 1, "max": 3 } }
  ],
  "entries": [
    { "item": "minecraft:diamond_block", "count": 1, "weight": 16 },
    { "bag": "ultimatemodadditions:enchantment", "count": 1, "weight": 8 }
  ]
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | — | Display name of the bag |
| `tier` | string | `common` | Rarity, see the table below |
| `rolls` | range | 1 | How many entries get rolled |
| `guaranteed` | list | empty | Fixed loot, always drops |
| `entries` | list | empty | Random pool, rolled by `weight` |
| `unique_rolls` | boolean | false | Stops the same entry rolling twice |
| `color` | int | 0xFFFFFF | Decimal colour for the name |
| `open_sound` | id | — | Sound played when opened |
| `announce` | boolean | false | Tells the whole server when it is opened |
| `sort_order` | int | 0 | Order in JEI |

Entries use the same format as the `drops` of a [mob rule](#drops), including `loot_table` and
`bag` for nested bags.

### Tiers

| `tier` | Base item | Buyable at the stand |
| --- | --- | --- |
| `common` | `loot_bag_common` | yes |
| `uncommon` | `loot_bag_uncommon` | yes |
| `epic` | `loot_bag_epic` | no |
| `mythic` | `loot_bag_mythic` | no |
| `legendary` | `loot_bag_legendary` | no |
| `omega` | `loot_bag_omega` | no |
| `food` | `loot_bag_food` | no |
| `enchantment` | `loot_bag_enchantment` | no |

`rare` is still accepted as an alias of `epic` for older datapacks.

### `uma/loot_bag_additions/<id>.json`

For **adding** loot to bags that already exist without rewriting them. They are applied after
every bag has loaded, so they work on the mod's bags, another datapack's, or KubeJS ones.

```json
{
  "bag": "ultimatemodadditions:common",
  "bags": ["ultimatemodadditions:uncommon"],
  "tiers": ["legendary", "omega"],
  "entries": [
    { "item": "minecraft:copper_ingot", "count": { "min": 2, "max": 6 }, "weight": 12 }
  ],
  "guaranteed": [
    { "item": "ultimatemodadditions:50_mangos", "count": 1 }
  ],
  "replace": false
}
```

| Field | Default | What it does |
| --- | --- | --- |
| `bag` | — | One specific bag |
| `bags` | empty | Several specific bags |
| `tiers` | empty | Every bag of those rarities; `["all"]` reaches all of them |
| `entries` | empty | Added to the random pool |
| `guaranteed` | empty | Added to the fixed loot |
| `replace` | false | When `true`, wipes the previous contents before adding |

`bag`, `bags` and `tiers` add up: the addition applies to every bag that matches any of the three.

### Opening them

Right-click opens one. Sneak opens the whole stack. The loot goes to the inventory and whatever
does not fit drops on the floor.

---

## Trades

`data/<namespace>/uma/trades/<id>.json`

These are the offers of the **exchange stand** (`ultimatemodadditions:exchange_stand`).

```json
{
  "name": "Uncommon Bag",
  "category": "bags",
  "sort_order": 20,
  "price": 700,
  "cost": [ { "item": "minecraft:emerald", "count": 4 } ],
  "result": { "bag": "ultimatemodadditions:uncommon", "count": 1 },
  "stock": -1,
  "enabled": true
}
```

| Field | Type | Default | What it does |
| --- | --- | --- | --- |
| `name` | string | the result's name | Label in the list |
| `category` | string | `general` | Free-form grouping |
| `price` | int | 0 | Price in money |
| `cost` | list | empty | Specific items that must also be paid |
| `result` | object | required | What is handed over |
| `sort_order` | int | 0 | Order in the list |
| `stock` | int | -1 | Reserved, -1 is unlimited |
| `enabled` | boolean | true | When `false` the offer does not show up |

### `price` and `cost`

`price` is in mangos and is paid with **any** mix of coins and bills, the wallets in your inventory and,
with your debit card on you, your bank account; it gives change back. `cost` demands exact items. Both
can be used at once.

```json
"cost": [ { "item": "minecraft:emerald", "count": 4 } ]
```

### `result`

```json
"result": { "item": "minecraft:golden_apple", "count": 1 }
"result": { "bag": "ultimatemodadditions:common", "count": 1 }
```

| Field | Default | What it does |
| --- | --- | --- |
| `item` | — | Item to hand over |
| `count` | 1 | Amount |
| `bag` | — | Hands over a bag by id; beats `item` |
| `components` | — | Item components |

### What cannot be bought

The stand **rejects** certain offers even if you define them, and does not show them in the screen
or in JEI:

- Bags of rarity `epic` or above, plus the food and enchantment ones. Only `common` and `uncommon`
  can be bought.
- Anything in the `ultimatemodadditions:not_purchasable` tag. The coliseum key is in there by
  default.

To allow or block more things, edit that tag from a datapack:

```json
{
  "replace": false,
  "values": ["nadien_teaks:my_item"]
}
```

### The trading screen

The stand opens the [shop](#shop) with its own screen. Whatever is registered in `uma/trades/` without
`cost` items (only `price`) shows up there too, in the category the offer names. Offers that ask for
concrete items cannot be shown in the shop, because it only deals in money.

The stand is a multi-block: placing it fills invisible blocks around it that cover the whole structure
(5×3 on the ground, 3 tall), so aiming at any part shows the outline and right-click opens the shop. It
needs free room to be placed, it breaks all at once and drops a single item. Stands placed before this
version keep the small hitbox.

---


## Currency

The money is Argentine: **1 peso is 1 mango, and 1 luca is 1000 mangos** — Argentine slang for
"bucks" and "grand". Balances are shown like "2338,47" (mangos with a decimal comma and always two decimals) and are stored internally in
centavos, so the 25 and 50 centavo coins need no decimals.

### Coins and bills

| Item | Value | Name |
| --- | --- | --- |
| `5_centavos`, `10_centavos`, `25_centavos`, `50_centavos` | 0.05, 0.10, 0.25, 0.50 | 5, 10, 25 and 50 centavos |
| `2_pe`, `5_pe`, `10_pe` | 2, 5, 10 | 2, 5 and 10 pesos |
| `2_mangos`, `5_mangos`, `10_mangos`, `20_mangos`, `50_mangos`, `100_mangos` | 2 to 100 | Bills of 2 to 100 mangos |
| `1_lucas`, `2_lucas`, `10_lucas`, `20_lucas` | 1000, 2000, 10000, 20000 | Bills of 1, 2, 10 and 20 lucas |

A coin and a bill with the same number are worth the same. Hover one for a large picture of it.

### How they work

There are no conversion recipes. You use them with one in hand:

- **Right-click** sweeps every loose coin and bill in the inventory and hands it back as the fewest
  possible pieces, telling you the total.
- **Sneak + right-click** breaks one piece down into the denominations below it.

Both work whether you are aiming at a block or at the sky.

### Wallet

Craftable with leather and a gold ingot. It keeps a **balance**, not item slots, so it can hold up to
`[wallet] max_balance_mangos` (100 quintillion by default, in the Spanish long scale). Right-click to
open it: **Deposit all** moves all your loose cash into it, and the buttons below take set amounts out
again as bills and coins. The wallet counts toward everything you buy; loose cash is spent first unless
`[wallet] loose_cash_first` is off. Opening an empty one says "esta re seco xD".

### ATM and debit card

The **ATM** is craftable with iron, glass and redstone. It has a slot for your **Visa debit card**: the
card is the key to your bank account, and it only works for the player it was issued to
(`[bank] card_bound_to_owner`). At the ATM you can deposit all your cash and wallets, withdraw set
the amount you type by hand (or with the −, + and ± buttons), or ask for a new card (`[bank] card_price_mangos`, free by default).

Accounts are per player and hold up to `[bank] max_balance_mangos`. With your card in the inventory the
[exchange stand](#trades) can charge your account: `[bank] stall_card_mode` is `FALLBACK` (cash first),
`FIRST` or `OFF`. With no money the stand says "estás re seco xD" instead of 0.

### Where the money comes from

- **Mobs** roll every denomination on their own, anywhere in the world: 70 % for 5 centavos down to
  1 % for lucas. Each chance is in `[coins.chances]`, and `[coins]` has a global multiplier, a boss
  multiplier and a dimension blacklist.
- **Loot chests** of any mod, Lootr included, hold one piece with a 0.01 % chance
  (`[coins.chests]`).
- **El Tío To Flashero**, a villager who works at the exchange stand, swaps coins for bills and the
  other way round. His name, trades and uses are in `[villager]`.
- **Jobs**, below.
- **FTB Quests**, below.

### Jobs

`/uma jobs` opens the jobs screen. On the left is your own skin, dressed in leather armor of the
job's colour and holding the job's tool; top right is a grid with each job's icon (a green dot marks yours);
below are two tabs: **Actions** (what pays) and **Rewards** (titles and level prizes, the ones you already got
in green). The ← → arrows move between jobs.

The mod ships seventeen: miner, woodcutter, farmer, hunter, fisher, builder, crafter, smelter, explorer,
breeder, enchanter, brewer, digger, weaponsmith, armorer, cook and Nether walker. By default a player holds
**one** job (`[jobs] max_per_player`).

Jobs are files, `uma/jobs/<id>.json`:

```json
{
  "name": "Minero",
  "description": "Cobra por picar piedra y minerales.",
  "icon": "minecraft:iron_pickaxe",
  "max_level": 100,
  "xp_base": 20000,
  "xp_growth": 1.06,
  "income_per_level": 0,
  "titles": [ { "level": 1, "name": "Picapedrero" }, { "level": 25, "name": "Barretero" } ],
  "rewards": [
    { "level": 2, "money": 15.0 },
    { "level": 5, "money": 16.22, "items": [ { "item": "minecraft:bread", "count": 16 } ] },
    { "every": 10, "money": 100.0, "commands": [ "say %player% leveled up" ] }
  ],
  "actions": [
    { "type": "break_block", "target": "#c:ores/diamond", "pay": 50.0, "xp": 25.0 }
  ]
}
```

| Field | What it does |
| --- | --- |
| `name`, `description`, `icon` | What the screen shows (the icon is an item) |
| `max_level` | Highest level, up to 1,000,000 |
| `xp_base`, `xp_growth` | Experience for the next level is `xp_base * [jobs] xp_needed_multiplier * xp_growth ^ (level - 1)`. By default level 2 needs 20,000 and every level needs 6 % more |
| `income_per_level` | Action pay grows by this fraction per level. Zero by default: pay does not depend on level |
| `titles` | Name shown from each level on |
| `rewards` | Prizes on reaching a level (`level`) or every so many levels (`every`): `money`, `items` and `commands` (`%player%` is the player) |
| `actions` | What pays. The first action of the job that matches wins |

By default the money prize starts at 15 mangos on reaching level 2 and grows 4 % per level; there are item
prizes at levels 5, 10, 25, 50, 75 and 100.

An action has a `type`, a `target` (an id, a `#tag`, or empty for anything), `pay` in mangos, `xp`, and for
crops `fully_grown`, which only pays when the crop is ripe. The types are `break_block`, `place_block`,
`kill_entity`, `fish`, `craft`, `smelt`, `brew`, `enchant`, `breed`, `tame` and `explore` (new chunks, no `target`).

`/uma jobs` does more:

```
/uma jobs [browse | list | join <job> | leave <job> | leaveall]
/uma jobs stats                    your jobs, level, earned today and total
/uma jobs info <job>               what it pays and how much
/uma jobs top <job>                the leaderboard
/uma jobs boost add <all|job> [multiplier] [minutes]
/uma jobs boost clear <all|job>
/uma jobs boost list
/uma jobs admin employ | fire | setlevel | addxp <player> <job> [value]
```

The **experience booster** (`/uma jobs boost`, permission 2) multiplies the experience of every job (`all`) or of
one, forever or for a few minutes. If one exists for `all` and another for a job, they multiply. It
announces itself to every player.

`[jobs]` in the config sets where the pay goes (`ACCOUNT` or `CASH`), the income, experience and level
difficulty multipliers, a daily earnings cap, the progress alerts (25 %, 50 % and 75 % by default), whether
prizes may run commands, and whether creative players and spawner mobs count. Jobs and their prizes are
generated with datagen; they can be overridden with datapack files or KubeJS.

### Claim rent

With FTB Chunks and FTB Teams installed, every team that holds claims pays rent every
`[rent] period_days` (real days, or game days with `use_game_days`): a flat `base_price_mangos` plus
`price_per_chunk_mangos` for each claimed chunk, from the owner's bank account and then from the other
members. The first period is free, the team is warned `warn_days` before, and a failed payment starts a
grace period of `grace_days` after which every claim is removed. The rent pauses while the server is
off, and claiming again after an eviction does not give another free period. `/uma rent` opens a screen with
the state and a Pay now button.

### FTB Quests reward

FTB Quests gets a new reward type, **Money**: an amount in mangos paid into the player's bank account,
or as loose cash if the option is off.

### In datapacks

Wherever a mob rule asks for a denomination, it is written as text:

```json
"coins": [ { "tier": "5_mangos", "count": { "min": 1, "max": 3 }, "chance": 0.5 } ]
```

Item ids work (`10_lucas`). The old numbers (`"500"`) and the names `bronze`, `silver`, `gold` and
`platinum` are still accepted. Old `coin_10` … `coin_20000` items in existing worlds become the closest
new denomination by value.

---

## Shop

There is one shop with two faces: `/uma shop` opens the **"Tiendita"** screen and the
[exchange stand](#trades) opens the same screen with the **"SHOP"** sign. They use the same data, so whatever
is added to one shows up in the other.

### How it works

- The `<` `>` arrows at the top change category; the ones at the bottom and the mouse wheel change page.
- **Left click** buys 1 of what you point at; with Shift, 64. **Right click** sells 1; with Shift, everything
  you have. Hovering shows the buy and sell price.
- You pay from your bank account (or with loose cash if banks are off). Selling takes a commission
  (`[shop] sell_commission_percent`, 3 % by default) except on coins and bills.
- Whatever does not fit in your inventory goes to **Deliveries**; the button collects it.

### What it holds

Ten hand-made categories (Coins, Basics, Blocks, Food, Materials, Ores, Workstations, Decoration, Technology,
and Combat and tools). Plus:

- **Automatic fill**: every vanilla item no category lists is added to the one that fits (decided by the
  creative tab the item lives in), priced from what it costs to craft (`vanilla_fill`).
- **One zone per installed mod**, priced from the recipes. FTB Quests is limited to its loot crates, screens
  and book, and FTB Library gets no zone.
- Whatever is added automatically (the fill and the mod zones) **must have a recipe**, cannot be a creative-only
  item (operator blocks, spawn eggs) and ignores what only exists because of KubeJS: recipes whose id is in
  the `kubejs` namespace do not count as a recipe and `kubejs` items get no zone
  (`generated_ignored_namespaces`).
- **Every buy price is multiplied by `price_multiplier`** (10 by default) except coins and bills;
  `sell_multiplier` does the same for selling. Prices you set by hand in the screen are not touched.
- The `uma/trades/` offers that only ask for money.

### Categories and products in a datapack

`data/<namespace>/uma/shop/<id>.json` defines a category:

```json
{
  "name": "Weapons",
  "icon": "minecraft:iron_sword",
  "order": 10,
  "items": [
    { "item": "minecraft:iron_sword", "buy": 350.0, "sell": 35.0 },
    { "item": "minecraft:diamond", "buy": 1200.0, "sell": 150.0, "taxed": false }
  ]
}
```

`name` can be a translation key or plain text, `buy` and `sell` are in mangos (0 disables that side), and
`taxed` set to `false` skips the commission. `item` is an id or an object with components.
`data/<namespace>/uma/shop_additions/<id>.json` adds products to a category that already exists:

```json
{ "category": "ultimatemodadditions:food", "items": [ { "item": "minecraft:cake", "buy": 150.0, "sell": 15.0 } ] }
```

### KubeJS

```js
UMA.shopCategory('nadien_teaks:weapons').name('Weapons').icon('minecraft:iron_sword').order(10)
  .item('minecraft:iron_sword', 350, 35).register()

UMA.shopItems('nadien_teaks:extra').category('ultimatemodadditions:food')
  .item('minecraft:cake', 150, 15).register()
```

### Editing it in game

`/uma shop admin` opens the full screen, with search and sort, and an **Admin** button:

- **+ Zone** creates a zone named after what you typed in the search box, with the item in your hand as icon.
- **Buy / Sell** and **+ Held item** add what is in your main hand with those prices.
- **$** changes a product's prices (an empty box keeps that price), **x** removes it, and **- Zone** removes
  the zone.

Changes are saved in the world. `/uma shop reset` undoes them all. You need the
[`uma.shop.add`, `uma.shop.remove` and `uma.shop.reset` permissions](#permissions) (or be op), and
`[shop] admin_gui` turns this editing off.

### Shop configuration

All of it is in [`[shop]`](#shop-jobs-daily-team_bank-and-villager).

---

## Daily rewards

`/uma daily` opens a screen with three frames: **Daily**, **Weekly** and **Monthly**. You claim by clicking the
frame or the button below; after that the button counts down.

- **Daily**: once per real day (change the reset hour with `[daily] reset_hour`). It keeps a **streak**: miss a
  day and it goes back to 1. Each streak day gives the next prize in the list and, when it ends, starts over.
- **Weekly**: once per week, Monday to Sunday.
- **Monthly**: once per calendar month.

On login you are told if you have something to claim.

### The prizes

`data/<namespace>/uma/daily/<id>.json`:

```json
{
  "period": "daily",
  "rewards": [
    { "money": 10.0 },
    { "money": 20.0, "items": [ { "item": "minecraft:bread", "count": 8 } ] }
  ]
}
```

`period` is `daily`, `weekly` or `monthly`. Each entry can give `money` (in mangos), `items` and `commands`.
Every file of the same period is joined into one list. With KubeJS:

```js
UMA.dailyReward('nadien_teaks:extra').period('weekly').reward(50).item('minecraft:diamond', 1).register()
```

### Prizes with items from the mods

Every installed mod adds an entry to the three lists, with one of its items that **changes every day, week or
month**. Only items that have a recipe, are not creative or operator items, and cost less than the cap of the
period are used (`mod_bonus_daily_mangos`, `mod_bonus_weekly_mangos`, `mod_bonus_monthly_mangos`). In the daily
list they join the streak cycle; the weekly and monthly give the base prize plus a rotating mod one.
There is also a separate **bonus**: every mod has a `mod_bonus_chance_percent` chance (1 % by default) of giving
one of its items on each claim. `mod_entries` and `mod_bonus` turn them off.

### Configuring them in game

`/uma daily config` opens a screen for anyone with op or the [`uma.daily.config`](#permissions) permission: the
mod bonus (on/off, percent and caps), the reset hour and the login notice on the left; on the right, per period,
the prize list with `+ Row`, `- Row`, the amount, `+ Held` (adds the item in your hand) and `No items`. Settings
are saved to the TOML and edited prizes in the world. Once edited, a period's list is fixed and stops adding the
mod items until it is restored.

Other commands: `/uma daily claim [daily|weekly|monthly]` claims in chat, `/uma daily reset` restores the prizes to the
originals (needs op or the permission) and `/uma daily resetplayer <player>` (permission 2) resets someone's claims.

---

## Team account

With FTB Chunks and FTB Teams, every created team (party) has a shared account only its members can see and use:

```
/uma money team balance
/uma money team deposit <amount>      (also /uma money pay team <amount>)
/uma money team withdraw <amount>
```

Any member can deposit; withdrawing needs the `[team_bank] withdraw_rank` rank (officer by default). With
`pays_rent` on, [claim rent](#claim-rent) is charged to this account first.

---

## Permissions

They work with LuckPerms, FTB Ranks or any mod that uses NeoForge's permission API. With none of them, being op
(permission 2) is enough.

| Node | What for |
| --- | --- |
| `uma.shop.add` | Adding zones and products from the shop screen |
| `uma.shop.remove` | Removing zones and products |
| `uma.shop.reset` | `/uma shop reset` |
| `uma.daily.config` | `/uma daily config` and `/uma daily reset` |

---

## Item bans

Banned items cannot be crafted, carried in the inventory, dropped, equipped or placed. They are set in
`config/ultimatemodadditions/bans.json5` (created by itself and read again when it changes, no restart):

```json5
{
  enabled: true,
  remove_recipes: true,
  scan_interval_ticks: 10,
  notify_cooldown_ticks: 40,
  banned: ["minecraft:tnt_minecart"],
  disabled: ["avaritia:neutron_collector"],
  rules: [
    { item: "minecraft:elytra", modes: ["equip"], message: "No flying" }
  ]
}
```

| Field | What it does |
| --- | --- |
| `banned` | Items banned in every mode; shown as BANNED |
| `disabled` | Same, but shown as DISABLED (items with no recipe in the pack) |
| `rules` | Ban for only some modes: `craft`, `pickup`, `drop`, `equip`, `place` or `all`, with an optional `message` |
| `remove_recipes` | Removes the recipes of items with the `craft` mode |
| `scan_interval_ticks` | How often each player's inventory is checked |

What happens to a banned item:

- It is taken from the player's inventory and a `[Banned]` notice with the reason appears.
- It cannot be crafted: its recipes are removed on reload (it is also hidden from JEI).
- With the `drop` mode it cannot be dropped (it goes back to the inventory) and with `place` it cannot be placed.
- On the client the tooltip renames it to BANNED and explains the rule.

Operators also ban in game, and that is saved in the world:

```
/uma ban add all|craft|pickup|drop|equip|place [item] [message]
/uma ban remove <item>
/uma ban list
```

Without an item, `add` bans the one in your hand. To also remove its recipe, put it in `bans.json5` (or use
KubeJS `UMA.ban`) and run `/reload`.

---

## Events

Four events, each with its own JSON5 file in `config/ultimatemodadditions/`. They are created by themselves with
default values, read again when they change and can be overridden from KubeJS with `UMA.config('<file>', {...})`.
Each event is turned on and off in the world with `/uma event <event> status true|false`.

| Event | File | What it does |
| --- | --- | --- |
| `bee` | `bee.json5` | A **charged bee** shows up by itself near players (or is summoned by sneaking with a honeycomb block, or with `/uma event bee spawn`) and drops random items for a few rounds. When it leaves it drops coins |
| `boss` | `periodic_boss.json5` | Every so often a **boss** (vanilla or modded) boosted x5, x10 or x20 appears, with unique abilities and a notice with coordinates and dimension. It drops a prize when it dies |
| `npc_missions` | `npc_missions.json5` | **NPCs** with no AI and a name appear in front of players with a delivery mission of easy, hard, ultra or hardcore level. You hand the items over with right click and it pays when complete |
| `welcome` | `welcome.json5` | **Starting money** (2500 mangos the first time each player joins) and the FTB Quests **quest notice** on login |

### Charged bee

`wait_ticks` is the time between two drops and `rounds_min`/`rounds_max` how many times it drops. `items` is the pool
every drop comes from (repeats weigh more, `"2x mod:item"` drops two and `"mod:item[components]"` keeps components);
with `rare_chance` the drop comes from `rare_items`. `excluded` never drops, `coins` defines the final coins (from
`min` to `max`), `manual_drops` are extra drops and `only_manual` makes it drop only those. The `spawn` block controls
the natural appearance (`chance` per check, `player_cooldown_ticks` of rest per player).

### Periodic boss

`check_ticks`, `chance`, `min_days_between` and `first_day` control when it appears. The boss comes from the tags in
`boss_tags` plus `extra_bosses`, minus `excluded_bosses`. Each entry of `levels` (5, 10, 20) multiplies its health (up
to `max_health_cap`; what is missing is made up by reducing the damage it takes) and gives it the number of abilities in
`abilities_per_level`. The abilities are `lightning`, `minions`, `shockwave`, `regeneration`, `shield`, `fire_rain` and
`wither_aura`, each with `enabled` and `every_ticks`. `rewards` works like the bee, with `tries` per level and `levels`
on every manual drop. The boss's normal loot does not drop.

### NPCs with missions

`levels` has `easy`, `hard`, `ultra` and `hardcore`, each with `name`, `color`, `weight` (relative chance),
`deliveries` and `prizes` (`[item, min, max]`), `prize_count` and `xp`. `mobs` are the entities used as the body
(missing ones are skipped), `dimensions` where they appear and `spawn_period_ticks` how often.

### Welcome

`starting_money` pays `mangos` into the account the first time; changing `key` gives it to everyone again.
`quest_notice` reminds players to open the quest book (only with FTB Quests if `only_with_ftb_quests` is true);
empty texts use the translated ones of the mod.

### Default values

| File | Values |
| --- | --- |
| `bee.json5` | Drops every 60 ticks, 5 to 12 rounds, 1 % rare item, 1 to 5 coins when it leaves. It shows up by itself: it checks every 1200 ticks, 15 % per player, 12000 ticks of rest per player, 4-10 blocks away. Summoned by sneaking with a honeycomb block |
| `periodic_boss.json5` | Checks every 100 ticks with 0.1 % chance, from day 20 and at least 20 days apart, 120-300 blocks away. Levels x5, x10 and x20 with 1, 2 and 3 abilities, 1024 max health and 4 damage per level. Abilities every 160 (lightning), 300 (minions), 160 (shockwave), 100 (regeneration), 400 (shield), 120 (fire rain) and 60 ticks (withering aura) |
| `npc_missions.json5` | One every 6000 ticks per player when there is none within 48 blocks, 6-10 blocks ahead, Overworld only. Weights easy 50, hard 30, ultra 15 and hardcore 5, with 1, 1, 2 and 3 prizes |
| `welcome.json5` | 2500 mangos on first join (message after 160 ticks) and quest notice after 200 ticks, only with FTB Quests |
| `bans.json5` | On, checks the inventory every 10 ticks, warns at most every 40 ticks and ships with the Endless World pack lists as banned and disabled (214 and 23 items); items of mods that are not installed are skipped without writing anything to the console |

The item, prize and mission lists the mod ships are the ones of the Endless World pack (with items from several mods); those of mods that are not installed are skipped without writing anything to the console. Replace them with your own in the file.

---

## Coliseum

`ultimatemodadditions:coliseum`

A dimension of its own with a Roman amphitheatre built by the mod. It is not a flat world: the
generator is empty and the arena raises itself the first time the dimension loads.

### What is in it

- A sand arena with a podium wall around it.
- Five tiers of stepped stands.
- An outer wall with arches on two decks.
- Four gates in a cross.
- Lighting and a return portal next to the north gate.

You get in through the **portal** or with `/uma coliseum enter`. You always land on the sand.

If you fall outside the amphitheatre the mod puts you back on the arena instead of letting you drop
into the void.

### The portal

It is built **exactly like a nether portal but out of crying obsidian**: a rectangular frame, 4×5
counting the frame at minimum (2×3 of opening), up to 23×23. The four corners have to be there.

To light it, **right-click each of the four corners with the [coliseum key](#the-key)**. The mod
tells you how many you have done (`Corner 2 of 4`). On the fourth one a key is consumed and the
portal opens. Order does not matter and you can walk around the frame between clicks.

If you break a block of the frame the portal goes out on its own, like a nether one.

Inside the coliseum there is an already-lit portal next to the north gate that takes you back where
you came from. That one asks for nothing.

#### Requirements to pass through

An open portal is not enough: it has to let *you* through. You need **100 vanilla experience
levels**, which are not spent.

If you do not meet it the portal rejects you and lists in chat what you are missing and how far
along you are. It is checked **per player**: you cannot drag or push someone in who does not meet
it, because each player is checked on entry. Leaving the coliseum asks for nothing.

All of this is changed in `[coliseum.portal]`:

| Option | Default | What it does |
| --- | --- | --- |
| `enforce_requirements` | true | When `false` the portal lets anyone through |
| `required_experience_levels` | 100 | Experience levels; they are not spent |

To test it without grinding: `/xp set @s 100 levels`.

### Arena spawners

When the arena is built, spawners are placed in a ring across the sand, each one on a block of
chiselled sandstone. Every spawner carries **one mob type**, handed out in order from the config
list, so all the types you list show up. The one that would land on the spawn point is skipped.

Twelve ship by default: zombie, skeleton, spider, creeper, husk, stray, witch, pillager, blaze,
wither skeleton, vindicator and enderman.

```
/uma spawners list
/uma spawners place
/uma spawners clear
```

`clear` **removes every** spawner in the coliseum, including any you placed by hand. `place` puts
them back according to the config, wiping the previous ones first. Both need permission level 2;
`list` is open to anyone.

To get rid of them for good, set `enabled = false` in `[coliseum.spawners]` and run
`/uma spawners clear`.

#### Spawner config

In `[coliseum.spawners]`:

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Places spawners when the arena is built |
| `entities` | 12 hostile mobs | Which types to use, one per spawner |
| `count` | 12 | How many to place; 0 places none |
| `min_spawn_delay` | 200 | Shortest wait between batches, in ticks |
| `max_spawn_delay` | 600 | Longest wait between batches, in ticks |
| `spawn_count` | 4 | How many mobs each batch tries to place |
| `max_nearby_entities` | 8 | Stops once this many are already alive nearby |
| `required_player_range` | 24 | How close a player has to be |
| `spawn_range` | 6 | How far from the spawner mobs can appear |

Ids that do not exist are skipped with a warning in the log, so you can list mobs from other mods
without breaking anything when they are not installed.

Mobs from these spawners still go through the [mob rules](#mob-rules) and the active difficulty:
they come out scaled and drop coins and bags like any other.

### The key

`ultimatemodadditions:coliseum_key` is crafted from a gold ingot, an ender pearl and a gold nugget
in a column. It **cannot be bought** at the exchange stand: it sits in the
`ultimatemodadditions:not_purchasable` tag.

It is used to light the portal and is consumed on completing the four corners. One key opens one
portal; after that the portal stays open forever, until you break the frame.

### Difficulty

The dimension has an active difficulty that holds for the whole save, and it is used by every mob
rule that does not declare its own:

```
/uma difficulty get
/uma difficulty list
/uma difficulty set ultimatemodadditions:nightmare
```

See [Difficulties](#difficulties) and [Mob rules](#mob-rules).

### Rebuilding it

```
/uma rebuild_arena
```

Useful if you changed the radius or the height in the config, or if someone wrecked it. Needs
permission level 2.

### Coliseum config

In `[coliseum]`:

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Turns the dimension on |
| `build_arena` | true | Builds the amphitheatre on load |
| `arena_radius` | 30 | Radius in blocks of the sand floor |
| `arena_floor_y` | 64 | Height of the floor |
| `player_count_scaling` | 0.25 | How much it scales per player |

---

## KubeJS

If KubeJS is installed, the mod adds the global binding `UMA`. **It only works in server scripts**
(`kubejs/server_scripts/`), because the data loads together with the datapack. Calling it from
`startup_scripts` or `client_scripts` means the entry is thrown away when the world loads, and the
mod warns you in the log. Entries are re-injected on every `/reload`, so load order is not
something you have to worry about.

The API is made of **chained builders**. Each one starts with `UMA.<type>('id')`, you hang methods
off it, and it ends with `.register()`. **Nothing happens without `.register()`.**

Ids without a namespace resolve to `ultimatemodadditions:`.

```js
UMA.lootBag('nadien_teaks:mythic')
  .name('Mythic Bag')
  .tier('mythic')
  .rolls(5, 7)
  .guaranteed('ultimatemodadditions:10_lucas', 1)
  .entry('minecraft:netherite_block', 1, 2, 10)
  .register()
```

### The builders

| Builder | Equivalent to |
| --- | --- |
| `UMA.difficulty(id)` | `uma/difficulty/` |
| `UMA.mobRule(id)` | `uma/mob_rules/` |
| `UMA.lootBag(id)` | `uma/loot_bags/` |
| `UMA.bagDrop(id)` | `uma/loot_bag_additions/` |
| `UMA.trade(id)` | `uma/trades/` |
| `UMA.shopCategory(id)` | `uma/shop/` |
| `UMA.shopItems(id)` | `uma/shop_additions/` |
| `UMA.dailyReward(id)` | `uma/daily/` |

### `UMA.difficulty(id)`

```js
UMA.difficulty('nadien_teaks:brutal')
  .name('Brutal')
  .health(10).damage(4).speed(1.2)
  .armor(8).armorToughness(4).knockbackResistance(0.5).followRange(16)
  .experience(3).coins(8).bagChance(0.1).extraRolls(2)
  .glowing(true)
  .effect('minecraft:strength', 1, -1, 1.0)
  .equipment('mainhand', 'minecraft:netherite_sword', 0.5, 0.02)
  .register()
```

`effect(id, amplifier, duration, chance)` — a duration of `-1` is permanent.
`equipment(slot, item, chance, dropChance)` — slots: `mainhand`, `offhand`, `head`, `chest`,
`legs`, `feet`.

### `UMA.mobRule(id)`

```js
UMA.mobRule('nadien_teaks:zombies')
  .priority(50)
  .entities('minecraft:zombie', 'minecraft:husk')
  .categories('monster')
  .boss(false)
  .dimensions('ultimatemodadditions:coliseum')
  .difficulty('nadien_teaks:brutal')
  .replaceVanillaDrops(true)
  .experienceMultiplier(2)
  .drop('minecraft:netherite_scrap', 1, 2, 0.25)
  .coin('1000', 1, 1, 0.2)
  .bag('ultimatemodadditions:common', 0.1)
  .register()
```

`drop(item, min, max, chance)` · `coin(denomination, min, max, chance)` · `bag(bagId, chance)`.

### `UMA.lootBag(id)`

```js
UMA.lootBag('nadien_teaks:mythic')
  .name('Mythic Bag')
  .tier('mythic')
  .color(0xFF5C5C)
  .rolls(5, 7)
  .uniqueRolls(true)
  .announce(true)
  .openSound('ultimatemodadditions:loot_bag_open')
  .sortOrder(40)
  .guaranteed('ultimatemodadditions:10_lucas', 1)
  .entry('minecraft:netherite_block', 1, 2, 10)
  .bagEntry('ultimatemodadditions:enchantment', 5)
  .lootTableEntry('minecraft:chests/end_city_treasure', 0.5, 3)
  .register()
```

`entry(item, weight)` or `entry(item, min, max, weight)`. `guaranteed(item)`,
`guaranteed(item, amount)` or `guaranteed(item, min, max)`.

### `UMA.bagDrop(id)`

Adds loot to bags that already exist, without rewriting them.

```js
UMA.bagDrop('nadien_teaks:copper_everywhere')
  .allTiers()
  .entry('minecraft:copper_ingot', 2, 8, 10)
  .register()

UMA.bagDrop('nadien_teaks:legendary_extra')
  .bag('ultimatemodadditions:legendary')
  .guaranteed('ultimatemodadditions:20_lucas', 1)
  .register()

UMA.bagDrop('nadien_teaks:high_tiers_only')
  .tiers('epic', 'mythic', 'legendary', 'omega')
  .entry('minecraft:nether_star', 1, 1, 4)
  .register()
```

`bag(id)`, `bags(...)` and `tiers(...)` add up. `allTiers()` is shorthand for `tiers('all')`.
`replace(true)` wipes the previous contents before adding.

### `UMA.trade(id)`

```js
UMA.trade('nadien_teaks:mythic')
  .name('Mythic Bag')
  .category('bags')
  .price(50000)
  .cost('minecraft:emerald', 8)
  .resultBag('nadien_teaks:mythic')
  .sortOrder(90)
  .register()
```

`result(item)` / `result(item, amount)` for items, `resultBag(id)` for bags. `price` is money and
is paid with any combination of coins, with change.


### `UMA.shopCategory(id)`, `UMA.shopItems(id)` and `UMA.dailyReward(id)`

```js
UMA.shopCategory('nadien_teaks:weapons').name('Weapons').icon('minecraft:iron_sword').order(10)
  .item('minecraft:iron_sword', 350, 35).register()

UMA.shopItems('nadien_teaks:extra').category('ultimatemodadditions:food')
  .item('minecraft:cake', 150, 15).register()

UMA.dailyReward('nadien_teaks:extra').period('monthly').reward(500).item('minecraft:diamond', 4).register()
```

`item(id, buy, sell)` on the shop ones, and `reward(amount)` opens a new entry that `item(id, count)` keeps
adding items to.

### `UMA.config(system, json)` and `UMA.ban(mode, item, message)`

`UMA.config('bee', {...})` overrides values of the JSON5 files of [Events](#events) and `bans` (objects are
merged; lists replace the ones in the file). `UMA.ban('all', 'minecraft:tnt', 'No TNT')` adds a fixed ban
(`all`, `craft`, `pickup`, `drop`, `equip` or `place`):

```js
UMA.config('bee', { rounds_max: 20, spawn: { chance: 0.3 } })
UMA.config('periodic_boss', { min_days_between: 5 })
UMA.ban('craft', 'minecraft:tnt_minecart')
```

The system names are `bee`, `periodic_boss`, `npc_missions`, `welcome` and `bans`.

### Escape hatches

When a builder does not cover something, the `raw*` methods take an object as-is:

```js
UMA.mobRule('nadien_teaks:odd')
  .rawMatch({ regex: ['^minecraft:.*_zombie$'], exclude: ['minecraft:drowned'] })
  .register()

UMA.lootBag('nadien_teaks:books')
  .rawEntry({
    item: 'minecraft:enchanted_book',
    weight: 10,
    components: { 'minecraft:stored_enchantments': { levels: { 'minecraft:mending': 1 } } }
  })
  .register()
```

The older methods `UMA.addLootBag(id, obj)`, `UMA.addTrade(id, obj)` and friends are still there
and take the whole JSON. They are handy for porting datapacks as-is, but for writing from scratch
the builders are better.

### Ready-made examples

`run/kubejs/` has a `uma_ejemplos.js` in every folder, commented and tested:

- `server_scripts/uma_ejemplos.js` — everything UMA: bags, additions, trades, a difficulty, a mob
  rule and a trade with a price. It uses `minecraft:bedrock` and
  `minecraft:iron_golem_spawn_egg` as reference items.
- `startup_scripts/uma_ejemplos.js` — explains why UMA does not belong there and shows what does:
  registering new items with `StartupEvents.registry`, to hand them out through UMA bags later.
- `client_scripts/uma_ejemplos.js` — tooltips telling you what each item demands.

### Without writing scripts

KubeJS also loads `kubejs/data/`, so you can drop the JSON in
`kubejs/data/nadien_teaks/uma/mob_rules/…` and it works the same.

### When something is wrong

Format errors show up in the server log with the id of the entry, and that entry is dropped without
breaking the rest.

---

## Commands

`/ums` is an alias of `/uma`: everything works under both names.

```
/uma tps
/uma ping [players]
/uma coliseum enter | leave
/uma rebuild_arena
/uma spawners list | place | clear
/uma difficulty get | list | set <id>
/uma bag <players> <bag> [amount]
/uma help [section]
/uma money balance | pay | give | take | set
/uma money team balance | deposit | withdraw
/uma shop [admin | reset]
/uma jobs [browse | list | join | leave | leaveall | stats | info | top | boost | admin]
/uma daily [claim | config | reset | resetplayer]
/uma rent [status | pay | extend | reset]
/uma ban add all|craft|pickup|drop|equip|place [item] [message] | remove <item> | list
/uma event list [active] | <event> status [true|false] | bee|boss|npc_missions spawn [player]
```

`/uma help` lists the sections, and `/uma help <section>` says what each command is for (it only shows the ones you can use). All of these hang from `/uma` (`/ums` is a shortcut for it) so they do not clash with the commands of other mods.

### `tps`

Shows the server's real performance, which most mods report badly:

- Average **TPS** and **MSPT** over the last 100 ticks, against the 50 ms budget.
- The **worst tick** in that window.
- MSPT for **each dimension** separately.

The colours mark when it is getting tight (yellow) or bad (red).

### `ping`

With no arguments it shows yours. With a selector, everyone's. Green below 100 ms, yellow up to
250, red above.

### `coliseum`

`enter` takes you to the arena and remembers where you came from; `leave` puts you back there.

### `spawners`

`list` counts the spawners in the coliseum, `place` puts them back according to the config wiping
the existing ones, and `clear` removes them all. `place` and `clear` need permission level 2. See
[Coliseum](#arena-spawners).

### `rebuild_arena`

Rebuilds the amphitheatre. Useful if you changed the radius or the height in the config, or if
someone wrecked it. Needs permission level 2.

### `difficulty`

`get` shows the active difficulty, `list` shows the available ones, `set` changes it for the whole
save. It is the one used by mob rules that do not declare their own. `set` needs permission level
2.

### `bag`

Hands out bags by id. Needs permission level 2.

### `/uma money`

Bank accounts. Amounts are in mangos, with optional decimals; the suffix `l` means lucas, so `1.5l` is
1500 mangos.

```
/uma money balance [player]
/uma money pay <player> <amount>
/uma money give <players> <amount>
/uma money take <players> <amount>
/uma money set <players> <amount>
```

`balance` of another player, `give`, `take` and `set` need permission level 2.

### `/uma shop`

Opens the [shop](#shop) ("Tiendita" screen) from anywhere. Permission level and whether you must be next to a
stand are in `[shop]`. `/uma shop admin` opens the full screen for editing it and `/uma shop reset` undoes the edits;
see [Permissions](#permissions).

### `/uma jobs`

Opens the jobs screen. `list` and `browse` show them, `join` and `leave` do it by hand,
`stats` shows your progress, `info` what each job pays, `top` the leaderboard, and `boost` and `admin`
(permission 2) are the experience booster and administration. See [Jobs](#jobs).

### `/uma daily`

Opens the [daily rewards](#daily-rewards). `claim` claims in chat, `config` opens the configuration screen,
`reset` restores the prizes and `resetplayer` resets a player's claims.

### `/uma rent`

With FTB Chunks and FTB Teams. Opens the claim rent screen. `/uma rent status` shows it in chat,
`/uma rent pay` pays one period now, and `/uma rent extend <player> <days>` and `/uma rent reset <player>` (permission
level 2) change a team's state.

---

## Configuration

`config/ultimatemodadditions-common.toml`

These are the broad switches. The content itself lives in [JSON](#datapacks), not here.

### `[coliseum]`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Turns the dimension on |
| `build_arena` | true | Builds the amphitheatre the first time |
| `arena_radius` | 30 | Radius of the sand floor |
| `arena_floor_y` | 64 | Height of the floor |
| `player_count_scaling` | 0.25 | Extra scaling per player |

Also the default difficulty and whether custom loot only applies inside the coliseum.

### `[coliseum.portal]`

| Option | Default | What it does |
| --- | --- | --- |
| `enforce_requirements` | true | When `false` the portal lets anyone through |
| `required_experience_levels` | 100 | Experience levels; they are not spent |

See [Coliseum](#the-portal).

### `[coliseum.spawners]`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Places spawners when the arena is built |
| `entities` | 12 hostile mobs | Which types to use, one per spawner |
| `count` | 12 | How many to place; 0 places none |
| `min_spawn_delay` | 200 | Shortest wait between batches, in ticks |
| `max_spawn_delay` | 600 | Longest wait between batches, in ticks |
| `spawn_count` | 4 | How many mobs each batch tries to place |
| `max_nearby_entities` | 8 | Stops once this many are already alive nearby |
| `required_player_range` | 24 | How close a player has to be |
| `spawn_range` | 6 | How far from the spawner mobs can appear |

See [Coliseum](#arena-spawners).

### `[mob_scaling]`

Turns scaling on, whether it only applies inside the coliseum, global multipliers and a health cap.

### `[coins]`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Mobs drop coins and bills |
| `only_in_coliseum`, `only_from_player_kills` | false | Narrow where the drops happen |
| `show_preview_tooltip` | true | Large picture when hovering cash, the wallet and the card |
| `chance_multiplier`, `boss_chance_multiplier` | 1.0 | Multiply every chance below (capped at 1.0) |
| `max_count_per_denomination` | 1 | How many of one denomination a successful roll drops |
| `dimension_blacklist` | empty | Dimensions where mobs drop no cash |

`[coins.chances]` has one chance per denomination (`5_centavos` … `20_lucas`), and `[coins.chests]` has
`enabled`, `chance` (0.0001), `min_count`, `max_count`, and `table_blacklist` and `table_whitelist`, lists
of regular expressions over the loot table id.

### `[wallet]`

| Option | Default | What it does |
| --- | --- | --- |
| `max_balance_mangos` | 100 quintillion | Most a wallet can hold, digits only |
| `withdraw_amounts_mangos` | 10 … 1000000 | Withdraw buttons |
| `max_withdraw_mangos` | 100000000 | Most one withdraw hands out |
| `loose_cash_first` | true | Spend loose cash before wallet balances |
| `max_wallets_counted` | 4 | How many wallets count toward the balance |

### `[bank]`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | ATMs, cards and accounts |
| `max_balance_mangos` | 100 quintillion | Most an account can hold |
| `card_bound_to_owner` | true | A card only works for its owner |
| `card_price_mangos` | 0 | Price of a new card |
| `stall_card_mode` | `FALLBACK` | `OFF`, `FALLBACK` or `FIRST` |
| `withdraw_amounts_mangos` | 10 … 1000000 | ATM withdraw buttons |

### `[rent]`

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Charge claim rent |
| `period_days`, `use_game_days` | 7, false | Days between payments, real or game |
| `first_period_free` | true | A new team's first period costs nothing |
| `base_price_mangos`, `price_per_chunk_mangos` | 0, 100 | The price of a period |
| `grace_days`, `warn_days` | 1.0, 1.0 | Time to pay after a failure, and warning before the due date |
| `charge_members` | true | Charge the other members when the owner cannot pay alone |
| `skip_server_teams` | true | Never charge server teams |
| `check_interval_seconds` | 60 | Seconds between checks |

### `[shop]`, `[jobs]`, `[daily]`, `[team_bank]` and `[villager]`

`[shop]`:

| Option | Default | What it does |
| --- | --- | --- |
| `enabled` | true | Turns the shop on (the one `/uma shop` and the stand open) |
| `permission_level` | 0 | Permission to use `/uma shop` |
| `require_stall_nearby`, `stall_radius` | false, 8 | Force being near a stand |
| `sell_commission_percent` | 3.0 | Commission on sales that are not commission free |
| `max_amount` | 2304 | Most one click buys or sells |
| `admin_gui` | true | Lets people with the `uma.shop.*` permissions edit the shop |
| `price_multiplier`, `sell_multiplier` | 10.0, 1.0 | Multiply the buy and sell prices (not coins) |
| `generated_require_recipe` | true | Whatever is added automatically must have a recipe |
| `generated_skip_creative` | true | Whatever is added automatically skips creative-only items |
| `generated_ignored_namespaces` | kubejs | Namespaces whose recipes do not count and whose items are not added |
| `mod_zones` | true | One zone per installed mod |
| `mod_zone_blacklist` | minecraft, neoforge, ultimatemodadditions, ftblibrary | Mods without a zone |
| `mod_zone_filters` | `ftbquests=(loot\|screen\|book)` | Limits a zone to items whose id matches the regex (`modid=regex`) |
| `mod_zone_markup`, `mod_zone_sell_ratio` | 1.3, 0.1 | Buy = crafting cost × markup; sell = buy × ratio |
| `mod_zone_max_items` | 400 | Items per zone |
| `vanilla_fill` | true | Fill the categories with whatever vanilla item is missing |
| `vanilla_fill_markup`, `vanilla_fill_sell_ratio` | 1.2, 0.1 | Same as above, for vanilla |

`[jobs]`: `enabled`, `max_per_player` (1), `income_multiplier`, `xp_multiplier`, `xp_needed_multiplier` (1.0),
`pay_to` (`ACCOUNT` or `CASH`), `show_income`, `ignore_creative`, `ignore_spawner_mobs`,
`daily_income_limit_mangos` (0 = no cap), `top_size` (10), `explore_chunk_limit` (20000),
`progress_alerts` (25, 50, 75) and `reward_commands` (true).

`[daily]`: `enabled`, `reset_hour` (0), `pay_to`, `reward_commands`, `notify_on_login`, `mod_entries` (true),
`mod_bonus` (true), `mod_bonus_chance_percent` (1.0), and the caps `mod_bonus_daily_mangos` (30),
`mod_bonus_weekly_mangos` (200) and `mod_bonus_monthly_mangos` (1000).

`[team_bank]`: `enabled`, `party_only` (only created teams), `withdraw_rank` (`MEMBER`, `OFFICER` or
`OWNER`) and `pays_rent`.

`[villager]`: `enabled`, `name`, `scale`, `max_uses`, `villager_xp`, and `trades`, a list of
`"<count>x<id>=<count>x<id>"` swaps between denominations. The money changer (**El Tío To Flashero**) shows
**all** his offers from the first level. Get him with the `flashero_spawn_egg` or by placing an exchange stand
next to an unemployed villager; he wears his own golden outfit.

The screen texts, the shop categories, the jobs and the daily prizes are generated with datagen (`runData`); to
change them without recompiling, override them with datapack files or KubeJS.

### `[loot_bags]`

Turns the bags on, whether they only drop inside the coliseum or only from player kills, and the
chance of a bag dropping directly.

---

## Full example

A small pack that touches everything: a difficulty, a mob rule, a bag, an addition to the bags that
already exist and an offer. All under the
`nadien_teaks` namespace.

It goes in `config/openloader/data/nadien_teaks/` with
[OpenLoader](https://www.curseforge.com/minecraft/mc-mods/open-loader), or in
`world/datapacks/nadien_teaks/data/nadien_teaks/` if you prefer a plain datapack.

### `uma/difficulty/brutal.json`

```json
{
  "name": "Brutal",
  "health_multiplier": 6.0,
  "damage_multiplier": 3.0,
  "speed_multiplier": 1.15,
  "armor_bonus": 8.0,
  "armor_toughness_bonus": 3.0,
  "knockback_resistance": 0.3,
  "follow_range_bonus": 16.0,
  "experience_multiplier": 3.0,
  "coin_multiplier": 4.0,
  "bag_chance_bonus": 0.08,
  "extra_loot_rolls": 1,
  "glowing": true,
  "effects": [
    { "effect": "minecraft:strength", "amplifier": 1, "duration": -1, "chance": 1.0 }
  ],
  "equipment": {
    "mainhand": { "item": "minecraft:netherite_sword", "chance": 0.4, "drop_chance": 0.02 },
    "head": { "item": "minecraft:netherite_helmet", "chance": 0.3 }
  }
}
```

### `uma/mob_rules/wither_skeletons.json`

```json
{
  "priority": 50,
  "match": { "entities": ["minecraft:wither_skeleton"] },
  "dimensions": ["ultimatemodadditions:coliseum"],
  "difficulty": "nadien_teaks:brutal",
  "replace_vanilla_drops": false,
  "experience_multiplier": 2.0,
  "drops": [
    { "item": "minecraft:netherite_scrap", "count": { "min": 1, "max": 2 }, "chance": 0.25,
      "looting_bonus": 0.05 }
  ],
  "coins": [
    { "tier": "1_lucas", "count": 1, "chance": 0.35 }
  ],
  "bags": [
    { "bag": "nadien_teaks:boss_reward", "chance": 0.05 }
  ]
}
```

### `uma/loot_bags/boss_reward.json`

```json
{
  "name": "Boss Reward",
  "tier": "legendary",
  "color": 16733525,
  "sort_order": 45,
  "rolls": { "min": 3, "max": 5 },
  "unique_rolls": true,
  "announce": true,
  "open_sound": "ultimatemodadditions:loot_bag_open",
  "guaranteed": [
    { "item": "ultimatemodadditions:20_lucas", "count": { "min": 1, "max": 2 } }
  ],
  "entries": [
    { "item": "minecraft:netherite_ingot", "count": { "min": 1, "max": 2 }, "weight": 10 },
    { "item": "minecraft:elytra", "count": 1, "weight": 2 },
    { "bag": "ultimatemodadditions:enchantment", "count": 1, "weight": 6 },
    { "loot_table": "minecraft:chests/end_city_treasure", "weight": 4 }
  ]
}
```

### `uma/loot_bag_additions/copper_everywhere.json`

```json
{
  "tiers": ["all"],
  "entries": [
    { "item": "minecraft:copper_ingot", "count": { "min": 2, "max": 8 }, "weight": 10 }
  ],
  "replace": false
}
```

### `uma/trades/boss_reward.json`

```json
{
  "name": "Boss Reward",
  "category": "bags",
  "sort_order": 90,
  "price": 50000,
  "cost": [ { "item": "minecraft:emerald", "count": 8 } ],
  "result": { "bag": "nadien_teaks:boss_reward", "count": 1 },
  "enabled": true
}
```


### The same thing in KubeJS

All of the above in a single file, `kubejs/server_scripts/nadien_teaks.js`:

```js
UMA.difficulty('nadien_teaks:brutal')
  .name('Brutal')
  .health(6).damage(3).speed(1.15)
  .armor(8).armorToughness(3).knockbackResistance(0.3).followRange(16)
  .experience(3).coins(4).bagChance(0.08).extraRolls(1)
  .glowing(true)
  .effect('minecraft:strength', 1, -1, 1.0)
  .equipment('mainhand', 'minecraft:netherite_sword', 0.4, 0.02)
  .register()

UMA.lootBag('nadien_teaks:boss_reward')
  .name('Boss Reward')
  .tier('legendary')
  .color(0xFF5555)
  .rolls(3, 5)
  .uniqueRolls(true)
  .announce(true)
  .guaranteed('ultimatemodadditions:20_lucas', 1, 2)
  .entry('minecraft:netherite_ingot', 1, 2, 10)
  .entry('minecraft:elytra', 2)
  .bagEntry('ultimatemodadditions:enchantment', 6)
  .lootTableEntry('minecraft:chests/end_city_treasure', 1.0, 4)
  .register()

UMA.mobRule('nadien_teaks:wither_skeletons')
  .priority(50)
  .entities('minecraft:wither_skeleton')
  .dimensions('ultimatemodadditions:coliseum')
  .difficulty('nadien_teaks:brutal')
  .experienceMultiplier(2)
  .drop('minecraft:netherite_scrap', 1, 2, 0.25)
  .coin('1000', 1, 1, 0.35)
  .bag('nadien_teaks:boss_reward', 0.05)
  .register()

UMA.bagDrop('nadien_teaks:copper_everywhere')
  .allTiers()
  .entry('minecraft:copper_ingot', 2, 8, 10)
  .register()

UMA.trade('nadien_teaks:boss_reward')
  .name('Boss Reward')
  .category('bags')
  .price(50000)
  .cost('minecraft:emerald', 8)
  .resultBag('nadien_teaks:boss_reward')
  .sortOrder(90)
  .register()
```

`/reload` and you are done. Format errors show up in the server log with the id of the entry, and
that entry is dropped without breaking the rest.

---

## The skill system

It used to live here and now has a mod of its own: **Ultimate Skills**, a node tree where every
node, connection, bonus and effect is defined in JSON or KubeJS. The two mods are independent —
install either one on its own, or both.
