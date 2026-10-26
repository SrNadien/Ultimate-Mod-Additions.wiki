# Wiki de Ultimate Mod Additions (Español)

NeoForge 21.1.240 · Minecraft 1.21.1 · modid `ultimatemodadditions`

Todo el contenido del mod se define en JSON y, si KubeJS está instalado, también por script.
Nada está grabado en el código: dificultades, drops, bolsas e intercambios se cambian desde un
datapack sin recompilar nada.

Los ejemplos de esta página usan el namespace **`nadien_teaks:`**. Poné el tuyo — el mod nunca mira
el namespace, sólo la carpeta.

## Índice

| Sección | De qué trata |
| --- | --- |
| [Datapacks](#datapacks) | Dónde van los archivos, cómo se recargan, tipos compartidos |
| [Dificultades](#dificultades) | `uma/difficulty` — escalado de mobs |
| [Reglas de mobs](#reglas-de-mobs) | `uma/mob_rules` — qué suelta cada mob y qué tan duro es |
| [Bolsas de botín](#bolsas-de-botín) | `uma/loot_bags` y `uma/loot_bag_additions` |
| [Intercambios](#intercambios) | `uma/trades` — el puesto de intercambio |
| [Monedas](#monedas) | Monedas, billetes, la billetera, el cajero, los trabajos y la renta de claims |
| [Tienda](#tienda) | `/uma shop`, el puesto de intercambio, zonas por mod y cómo editarla |
| [Recompensas diarias](#recompensas-diarias) | `/uma daily` — diaria, semanal y mensual |
| [Cuenta del equipo](#cuenta-del-equipo) | `/uma money team` con FTB Teams |
| [Permisos](#permisos) | Nodos para LuckPerms y FTB Ranks |
| [Baneo de ítems](#baneo-de-ítems) | `bans.json5`, `/uma ban` y qué pasa con un ítem prohibido |
| [Eventos](#eventos) | Abeja cargada, jefe periódico, NPCs con misiones, dinero inicial y aviso de misiones |
| [Coliseo](#coliseo) | La dimensión, el anfiteatro, el portal y la llave |
| [KubeJS](#kubejs) | El binding `UMA` y todos sus métodos |
| [Comandos](#comandos) | `/uma` y `/ums` |
| [Configuración](#configuración) | El TOML de configuración |
| [Ejemplo completo](#ejemplo-completo) | Un archivo de cada tipo, en JSON y en KubeJS |

## Qué agrega el mod

| Cosa | Id | Qué hace |
| --- | --- | --- |
| Dimensión coliseo | `ultimatemodadditions:coliseum` | Una dimensión propia con un anfiteatro romano que el mod construye solo. A los mobs de adentro los escala la dificultad activa y sueltan monedas y bolsas. |
| Portal del coliseo | `ultimatemodadditions:coliseum_portal` | El bloque que llena un marco de obsidiana llorosa prendido. Caminás adentro y te lleva; comprueba el requisito jugador por jugador. No se craftea ni se levanta: aparece al prender un marco. |
| Llave del coliseo | `ultimatemodadditions:coliseum_key` | Prende un portal. Clic derecho en cada una de las cuatro esquinas del marco de obsidiana llorosa; en la cuarta se gasta la llave. Se craftea, nunca se compra. |
| Puesto de intercambio | `ultimatemodadditions:exchange_stand` | La tienda en bloque. Ocupa 5×3 de planta y 3 de alto y toda la estructura se puede tocar. Clic derecho abre la [tienda](#tienda). |
| Monedas y billetes | `5_centavos` … `20_lucas` | Diecisiete piezas de plata argentina: siete monedas y diez billetes. Los mobs, los cofres, los trabajos y las misiones las reparten. |
| Billetera | `ultimatemodadditions:wallet` | Guarda un saldo de hasta 100 quintillones. Cuenta para todo lo que comprás. |
| Cajero | `ultimatemodadditions:atm` | El banco. Recibe tu tarjeta de débito y maneja tu cuenta. |
| Tarjeta de débito | `ultimatemodadditions:debit_card` | Tu tarjeta Visa personal, la llave de tu cuenta. También anda en el puesto de intercambio. |
| Huevo del cambista | `ultimatemodadditions:flashero_spawn_egg` | Hace aparecer a El Tío To Flashero, el aldeano cambista. Está en la pestaña creativa del mod. |
| Bolsas de botín | `loot_bag_common` … `loot_bag_enchantment` | Ocho rarezas de contenedor. Clic derecho abre una, agachado abre la pila. Lo que sale se define en `uma/loot_bags/`. |

---

## Datapacks

### Dónde van los archivos

Todo cuelga de `data/<cualquier_namespace>/uma/…`. El namespace no importa, usá el tuyo. Sirven
tres lugares:

- un datapack normal, en `world/datapacks/nadien_teaks/data/nadien_teaks/uma/…`
- la carpeta de KubeJS, en `kubejs/data/nadien_teaks/uma/…`
- el propio mod, si lo estás compilando

Se recargan con `/reload`. No hace falta reiniciar.

### Carpetas

| Carpeta | Qué define |
| --- | --- |
| `uma/difficulty/` | Perfiles de escalado de mobs |
| `uma/mob_rules/` | Qué mob usa qué dificultad y qué suelta |
| `uma/loot_bags/` | El contenido de cada bolsa |
| `uma/loot_bag_additions/` | Botín extra agregado a bolsas que ya existen |
| `uma/trades/` | Ofertas del puesto de intercambio |

### Tipos compartidos

#### Rango de enteros

Donde esta página diga *rango*, podés escribir un número suelto o un objeto:

```json
"count": 3
"count": { "min": 1, "max": 4 }
```

#### `match` — filtro de items y bloques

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

- `items` y `tags` se comparan contra objetos; `blocks` y `block_tags` contra bloques.
- `regex` corre sobre el id completo (`minecraft:diamond`) y sólo se consulta cuando no coincidió
  nada por lista ni por etiqueta.
- `exclude` le gana a todo lo demás.

#### `entity` — filtro de entidades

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

- `categories` acepta `monster`, `creature`, `ambient`, `water_creature`, `axolotls`,
  `underground_water_creature`, `water_ambient` y `misc`.
- `boss` mira la etiqueta `c:bosses`.
- Si dejás `entities`, `tags` y `regex` vacíos, coincide con **cualquier** entidad que pase los
  demás filtros.

#### `components`

Cualquier entrada que entregue un objeto acepta `components`, con el formato de componentes de 1.21:

```json
{
  "item": "minecraft:enchanted_book",
  "components": {
    "minecraft:stored_enchantments": { "levels": { "minecraft:mending": 1 } }
  }
}
```

---

## Dificultades

`data/<namespace>/uma/difficulty/<id>.json`

Un perfil de dificultad es un paquete de multiplicadores que se le aplica a un mob al aparecer.
`easy`, `normal`, `hard` y `nightmare` vienen con el mod.

```json
{
  "name": "Dificil",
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

### Campos

| Campo | Tipo | Por defecto | Qué hace |
| --- | --- | --- | --- |
| `name` | texto | — | Nombre visible, opcional |
| `health_multiplier` | decimal | 1.0 | Multiplica la vida máxima |
| `damage_multiplier` | decimal | 1.0 | Multiplica el daño de ataque |
| `speed_multiplier` | decimal | 1.0 | Multiplica la velocidad de movimiento |
| `armor_bonus` | decimal | 0.0 | Suma armadura |
| `armor_toughness_bonus` | decimal | 0.0 | Suma dureza de armadura |
| `knockback_resistance` | decimal | 0.0 | Suma resistencia al empuje (0–1) |
| `follow_range_bonus` | decimal | 0.0 | Suma rango de persecución |
| `experience_multiplier` | decimal | 1.0 | Multiplica la experiencia que suelta |
| `coin_multiplier` | decimal | 1.0 | Multiplica las monedas que suelta |
| `bag_chance_bonus` | decimal | 0.0 | Suma a la probabilidad de bolsa |
| `extra_loot_rolls` | entero | 0 | Tiradas extra de botín |
| `glowing` | booleano | false | Deja al mob brillando |
| `effects` | lista | vacía | Efectos de poción permanentes o temporales |
| `equipment` | objeto | vacío | Equipo por ranura |

### `effects`

```json
{ "effect": "minecraft:strength", "amplifier": 0, "duration": -1, "chance": 1.0 }
```

`duration: -1` es permanente. `chance` va de 0 a 1.

### `equipment`

Las claves son ranuras: `mainhand`, `offhand`, `head`, `chest`, `legs`, `feet`.

```json
"equipment": {
  "head":  { "item": "minecraft:netherite_helmet", "chance": 0.5, "drop_chance": 0.01 },
  "chest": { "item": "minecraft:netherite_chestplate", "chance": 0.5 }
}
```

| Campo | Por defecto | Qué hace |
| --- | --- | --- |
| `item` | obligatorio | Qué se equipa |
| `count` | 1 | Cantidad |
| `chance` | 1.0 | Probabilidad de que lo lleve |
| `drop_chance` | 0.085 | Probabilidad de que lo suelte al morir |
| `components` | — | Componentes del objeto |

### Cómo se elige la dificultad

1. Si la regla de mob que coincide trae `difficulty`, se usa ese perfil.
2. Si trae `inline_difficulty`, se usa ese perfil escrito en línea.
3. Si no, se usa la dificultad activa del coliseo (`/uma difficulty set`).

Ver [Reglas de mobs](#reglas-de-mobs).

---

## Reglas de mobs

`data/<namespace>/uma/mob_rules/<id>.json`

Deciden qué dificultad usa cada mob y qué suelta al morir. Se comprueban de mayor a menor
`priority`; la primera que coincide gana.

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

### Campos

| Campo | Tipo | Por defecto | Qué hace |
| --- | --- | --- | --- |
| `priority` | entero | 0 | Más alto se comprueba antes |
| `match` | filtro de entidad | cualquiera | A qué mobs aplica |
| `dimensions` | lista de ids | vacía = todas | En qué dimensiones aplica |
| `difficulty` | id | — | Perfil de dificultad a usar |
| `inline_difficulty` | objeto | — | Un perfil escrito en línea en vez de `difficulty` |
| `replace_vanilla_drops` | booleano | false | Borra el botín vanilla del mob |
| `drops` | lista | vacía | Botín propio |
| `coins` | lista | vacía | Monedas que suelta |
| `bags` | lista | vacía | Bolsas que suelta |
| `experience_multiplier` | decimal | 1.0 | Multiplica la experiencia que suelta |
| `stop_matching` | booleano | false | Corta la búsqueda aunque no aplique nada |

El filtro va en `match` y usa el formato de [filtro de entidades](#entity--filtro-de-entidades).

### `drops`

Cada entrada puede entregar un objeto, una tabla de botín o una bolsa.

| Campo | Por defecto | Qué hace |
| --- | --- | --- |
| `item` | — | Objeto a soltar |
| `count` | 1 | Cantidad (rango) |
| `chance` | 1.0 | Probabilidad, de 0 a 1 |
| `weight` | 1 | Sólo se usa dentro de bolsas |
| `looting_bonus` | 0.0 | Se suma a `chance` por nivel de saqueo |
| `components` | — | Componentes del objeto |
| `loot_table` | — | Tira una tabla de botín entera |
| `bag` | — | Entrega una bolsa por su id |

Si hay `bag`, se ignora `item`.

### `coins`

```json
{ "tier": "100_mangos", "count": { "min": 1, "max": 3 }, "chance": 0.5 }
```

`tier` es la denominación, como id de ítem (`"5_centavos"`, `"2_mangos"`, `"10_lucas"`). Se siguen aceptando
los números viejos (`"500"`) y los nombres `bronze`, `silver`, `gold` y `platinum`.

La cantidad final se multiplica por el `coin_multiplier` de la dificultad.

### `bags`

```json
{ "bag": "ultimatemodadditions:common", "count": 1, "chance": 0.06 }
```

A `chance` se le suma el `bag_chance_bonus` de la dificultad.

---

## Bolsas de botín

### `uma/loot_bags/<id>.json`

Cada archivo es una bolsa. Hacé todas las que quieras: `tier` decide sobre cuál de los ocho items
se apoya, y con eso su textura y su rareza.

```json
{
  "name": "Bolsa epica",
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

| Campo | Tipo | Por defecto | Qué hace |
| --- | --- | --- | --- |
| `name` | texto | — | Nombre visible de la bolsa |
| `tier` | texto | `common` | Rareza, ver la tabla de abajo |
| `rolls` | rango | 1 | Cuántas entradas se sortean |
| `guaranteed` | lista | vacía | Botín fijo, siempre sale |
| `entries` | lista | vacía | Pozo aleatorio, se sortea por `weight` |
| `unique_rolls` | booleano | false | Impide que salga dos veces la misma entrada |
| `color` | entero | 0xFFFFFF | Color decimal del nombre |
| `open_sound` | id | — | Sonido al abrirla |
| `announce` | booleano | false | Le avisa a todo el servidor cuando se abre |
| `sort_order` | entero | 0 | Orden en JEI |

Las entradas usan el mismo formato que los `drops` de una [regla de mob](#drops), incluidos
`loot_table` y `bag` para bolsas anidadas.

### Rarezas

| `tier` | Item base | Se compra en el puesto |
| --- | --- | --- |
| `common` | `loot_bag_common` | sí |
| `uncommon` | `loot_bag_uncommon` | sí |
| `epic` | `loot_bag_epic` | no |
| `mythic` | `loot_bag_mythic` | no |
| `legendary` | `loot_bag_legendary` | no |
| `omega` | `loot_bag_omega` | no |
| `food` | `loot_bag_food` | no |
| `enchantment` | `loot_bag_enchantment` | no |

`rare` sigue aceptándose como alias de `epic` para datapacks viejos.

### `uma/loot_bag_additions/<id>.json`

Para **agregar** botín a bolsas que ya existen sin reescribirlas. Se aplican después de que
cargaron todas las bolsas, así que funcionan sobre las del mod, las de otro datapack o las de
KubeJS.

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

| Campo | Por defecto | Qué hace |
| --- | --- | --- |
| `bag` | — | Una bolsa concreta |
| `bags` | vacía | Varias bolsas concretas |
| `tiers` | vacía | Todas las bolsas de esas rarezas; `["all"]` alcanza a todas |
| `entries` | vacía | Se suma al pozo aleatorio |
| `guaranteed` | vacía | Se suma al botín fijo |
| `replace` | false | Si es `true`, borra el contenido previo antes de agregar |

`bag`, `bags` y `tiers` se suman: la adición se aplica a toda bolsa que encaje con cualquiera de
los tres.

### Cómo se abren

Clic derecho abre una. Agachado abre la pila entera. El botín va al inventario y lo que no entra
cae al piso.

---

## Intercambios

`data/<namespace>/uma/trades/<id>.json`

Son las ofertas del **puesto de intercambio** (`ultimatemodadditions:exchange_stand`).

```json
{
  "name": "Bolsa poco comun",
  "category": "bags",
  "sort_order": 20,
  "price": 700,
  "cost": [ { "item": "minecraft:emerald", "count": 4 } ],
  "result": { "bag": "ultimatemodadditions:uncommon", "count": 1 },
  "stock": -1,
  "enabled": true
}
```

| Campo | Tipo | Por defecto | Qué hace |
| --- | --- | --- | --- |
| `name` | texto | el nombre del resultado | Etiqueta en la lista |
| `category` | texto | `general` | Agrupación libre |
| `price` | entero | 0 | Precio en dinero |
| `cost` | lista | vacía | Objetos concretos que además hay que pagar |
| `result` | objeto | obligatorio | Qué se entrega |
| `sort_order` | entero | 0 | Orden en la lista |
| `stock` | entero | -1 | Reservado, -1 es ilimitado |
| `enabled` | booleano | true | Si está en `false` la oferta no aparece |

### `price` y `cost`

`price` es en mangos y se paga con **cualquier** mezcla de monedas y billetes, las billeteras del
inventario y, con tu tarjeta de débito encima, tu cuenta del banco; devuelve el vuelto. `cost` pide
objetos exactos. Se pueden usar los dos a la vez.

```json
"cost": [ { "item": "minecraft:emerald", "count": 4 } ]
```

### `result`

```json
"result": { "item": "minecraft:golden_apple", "count": 1 }
"result": { "bag": "ultimatemodadditions:common", "count": 1 }
```

| Campo | Por defecto | Qué hace |
| --- | --- | --- |
| `item` | — | Objeto a entregar |
| `count` | 1 | Cantidad |
| `bag` | — | Entrega una bolsa por su id; le gana a `item` |
| `components` | — | Componentes del objeto |

### Qué no se puede comprar

El puesto **rechaza** ciertas ofertas aunque las definas, y tampoco las muestra en la pantalla ni
en JEI:

- Bolsas de rareza `epic` o superior, más las de comida y encantamiento. Sólo `common` y `uncommon`
  se compran.
- Cualquier cosa que esté en la etiqueta `ultimatemodadditions:not_purchasable`. La llave del
  coliseo está ahí de fábrica.

Para permitir o bloquear más cosas, editá esa etiqueta desde un datapack:

```json
{
  "replace": false,
  "values": ["nadien_teaks:mi_objeto"]
}
```

### La pantalla del puesto

El puesto abre la [tienda](#tienda) con su propia pantalla. Lo que se registra en `uma/trades/` sin objetos de
`cost` (solo `price`) también aparece ahí, en la categoría que diga `category`. Las ofertas que piden
objetos concretos no se pueden mostrar en la tienda, porque solo trabaja con plata.

El puesto es un bloque de varias piezas: al colocarlo se llenan alrededor bloques invisibles que cubren
toda la estructura (5×3 de planta y 3 de alto), así que apuntando a cualquier parte se ve el contorno y el
clic derecho abre la tienda. Hace falta lugar libre para colocarlo, se rompe todo junto y suelta un solo
ítem. Los puestos puestos antes de esta versión conservan la hitbox chica.

---

## Monedas

La plata es argentina: **1 peso es 1 mango, y 1 luca son 1000 mangos**. Los saldos se muestran como
"2338,47" (mangos con coma decimal y siempre dos decimales) y por dentro se guardan en centavos, así que las monedas de 25 y 50 centavos no
necesitan decimales.

### Monedas y billetes

| Ítem | Valor | Nombre |
| --- | --- | --- |
| `5_centavos`, `10_centavos`, `25_centavos`, `50_centavos` | 0,05, 0,10, 0,25, 0,50 | 5, 10, 25 y 50 centavos |
| `2_pe`, `5_pe`, `10_pe` | 2, 5, 10 | 2, 5 y 10 pesos |
| `2_mangos`, `5_mangos`, `10_mangos`, `20_mangos`, `50_mangos`, `100_mangos` | 2 a 100 | Billetes de 2 a 100 mangos |
| `1_lucas`, `2_lucas`, `10_lucas`, `20_lucas` | 1000, 2000, 10000, 20000 | Billetes de 1, 2, 10 y 20 lucas |

Una moneda y un billete con el mismo número valen lo mismo. Pasale el mouse por encima para ver una
imagen grande.

### Cómo se usan

No hay recetas de conversión. Se usan con una en la mano:

- **Clic derecho** junta toda la plata suelta del inventario en la menor cantidad de piezas y te dice
  el total.
- **Agachado + clic derecho** rompe una pieza en las denominaciones de abajo.

Funciona apuntando a un bloque o al cielo.

### Billetera

Se craftea con cuero y un lingote de oro. Guarda un **saldo**, no huecos de ítems, así que aguanta hasta
`[wallet] max_balance_mangos` (100 quintillones por defecto, en la escala larga del español). Clic
derecho para abrirla: **Depositar todo** le pasa toda tu plata suelta y los botones de abajo sacan
importes fijos como billetes y monedas. La billetera cuenta para todo lo que comprás; se gasta primero la
plata suelta salvo que apagues `[wallet] loose_cash_first`. Si la abrís vacía dice "esta re seco xD".

### Cajero y tarjeta de débito

El **cajero** se craftea con hierro, vidrio y redstone. Tiene una ranura para tu **tarjeta de débito
Visa**: la tarjeta es la llave de tu cuenta del banco y solo anda para quien se la emitieron
(`[bank] card_bound_to_owner`). En el cajero podés depositar toda tu plata y tus billeteras, retirar
el importe que escribas a mano (o con los botones −, + y ±) o pedir una tarjeta nueva (`[bank] card_price_mangos`, gratis por defecto).

Las cuentas son por jugador y aguantan hasta `[bank] max_balance_mangos`. Con tu tarjeta en el
inventario el [puesto de intercambio](#intercambios) puede cobrarte de la cuenta: `[bank]
stall_card_mode` es `FALLBACK` (primero la plata suelta), `FIRST` u `OFF`. Sin plata, el puesto dice
"estás re seco xD" en vez de 0.

### De dónde sale la plata

- **Mobs**: cada denominación se tira por separado, en cualquier parte del mundo: 70 % para 5 centavos
  hasta 1 % para lucas. Cada probabilidad está en `[coins.chances]`, y `[coins]` tiene un multiplicador
  global, uno para jefes y una lista negra de dimensiones.
- **Cofres de botín** de cualquier mod, Lootr incluido, guardan una pieza con 0,01 % de probabilidad
  (`[coins.chests]`).
- **El Tío To Flashero**, un aldeano que trabaja en el puesto de intercambio, cambia monedas por billetes
  y al revés. Su nombre, sus trades y los usos están en `[villager]`.
- **Trabajos**, abajo.
- **FTB Quests**, abajo.

### Trabajos

`/uma jobs` abre la pantalla de trabajos. A la izquierda va tu skin, vestida con la armadura de cuero
del color del oficio y con la herramienta del trabajo en la mano; arriba a la derecha, una grilla con el
ícono de cada trabajo (un puntito verde marca los tuyos); abajo, dos pestañas: **Acciones** (qué paga cada
cosa) y **Recompensas** (títulos y premios por nivel, en verde los ya logrados). Las flechas ← → pasan de un
trabajo a otro.

El mod trae diecisiete: minero, leñador, granjero, cazador, pescador, constructor, artesano, fundidor,
explorador, criador, encantador, alquimista, excavador, armero, armadurero, cocinero y caminante del
Nether. Por defecto un jugador tiene **un** trabajo (`[jobs] max_per_player`).

Los trabajos son archivos, `uma/jobs/<id>.json`:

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
    { "every": 10, "money": 100.0, "commands": [ "say %player% subió de nivel" ] }
  ],
  "actions": [
    { "type": "break_block", "target": "#c:ores/diamond", "pay": 50.0, "xp": 25.0 }
  ]
}
```

| Campo | Qué hace |
| --- | --- |
| `name`, `description`, `icon` | Lo que muestra la pantalla (el ícono es un ítem) |
| `max_level` | Nivel máximo, hasta 1.000.000 |
| `xp_base`, `xp_growth` | La experiencia para el próximo nivel es `xp_base * [jobs] xp_needed_multiplier * xp_growth ^ (nivel - 1)`. Por defecto el nivel 2 pide 20.000 y cada nivel pide un 6 % más |
| `income_per_level` | El pago de las acciones crece esta fracción por nivel. Por defecto es 0: pagar no depende del nivel |
| `titles` | Nombre que se muestra a partir de cada nivel |
| `rewards` | Premios al llegar a un nivel (`level`) o cada tantos niveles (`every`): `money`, `items` y `commands` (`%player%` es el jugador) |
| `actions` | Qué paga. Gana la primera acción del trabajo que coincida |

Por defecto el premio de plata arranca en 15 mangos al llegar al nivel 2 y crece un 4 % por nivel; hay premios
de ítems en los niveles 5, 10, 25, 50, 75 y 100.

Una acción tiene un `type`, un `target` (un id, un `#tag`, o vacío para cualquier cosa), `pay` en mangos,
`xp`, y para cultivos `fully_grown`, que solo paga si el cultivo está maduro. Los tipos son
`break_block`, `place_block`, `kill_entity`, `fish`, `craft`, `smelt`, `brew`, `enchant`, `breed`, `tame` y
`explore` (chunks nuevos, sin `target`).

`/uma jobs` tiene más cosas:

```
/uma jobs [browse | list | join <trabajo> | leave <trabajo> | leaveall]
/uma jobs stats                    tus trabajos, nivel, ganado hoy y total
/uma jobs info <trabajo>           qué paga y cuánto
/uma jobs top <trabajo>            los mejores
/uma jobs boost add <all|trabajo> [multiplicador] [minutos]
/uma jobs boost clear <all|trabajo>
/uma jobs boost list
/uma jobs admin employ | fire | setlevel | addxp <jugador> <trabajo> [valor]
```

El **duplicador de experiencia** (`/uma jobs boost`, permiso 2) multiplica la experiencia de todos los trabajos
(`all`) o de uno solo, para siempre o por unos minutos. Si hay uno para `all` y otro para un trabajo, se
multiplican. Avisa a todos los jugadores.

`[jobs]` en la config define adónde va el pago (`ACCOUNT` o `CASH`), los multiplicadores de ingreso,
experiencia y dificultad de nivel, un tope de ganancia por día, las alertas de progreso (25 %, 50 % y 75 % por
defecto), si los premios pueden ejecutar comandos, y si cuentan los jugadores en creativo y los mobs de spawner.
Los trabajos y sus premios se generan con datagen; se pueden pisar con archivos de datapack o con KubeJS.

### Renta de claims

Con FTB Chunks y FTB Teams instalados, cada equipo que tiene claims paga renta cada
`[rent] period_days` (días reales, o días del juego con `use_game_days`): un `base_price_mangos` fijo más
`price_per_chunk_mangos` por cada chunk protegido, de la cuenta del dueño y después de los otros
miembros. El primer período es gratis, se avisa `warn_days` antes, y un pago fallido abre un período de
gracia de `grace_days` tras el cual se quitan todos los claims. La renta se pausa con el servidor
apagado, y reclamar de nuevo después de un desalojo no da otro período gratis. `/uma rent` abre una pantalla
con el estado y un botón de Pagar ahora.

### Recompensa de FTB Quests

FTB Quests recibe un tipo de recompensa nuevo, **Dinero**: una cantidad en mangos que se paga a la cuenta
del banco del jugador, o como plata suelta si se apaga la opción.

### En datapacks

Donde una regla de mob pide una denominación, se escribe como texto:

```json
"coins": [ { "tier": "5_mangos", "count": { "min": 1, "max": 3 }, "chance": 0.5 } ]
```

Valen los ids de ítem (`10_lucas`). Se siguen aceptando los números viejos (`"500"`) y los nombres
`bronze`, `silver`, `gold` y `platinum`. Los ítems viejos `coin_10` … `coin_20000` de mundos existentes
pasan a la denominación nueva más cercana por valor.

---

## Tienda

Hay una sola tienda con dos caras: `/uma shop` abre la pantalla **«Tiendita»** y el
[puesto de intercambio](#intercambios) abre la misma pantalla con el cartel **«SHOP»**. Usan los mismos datos,
así que lo que se agrega a una aparece en la otra.

### Cómo se usa

- Las flechas `<` `>` de arriba cambian de categoría; las de abajo y la rueda del mouse cambian de página.
- **Clic izquierdo** compra 1 de lo que apuntes; con Shift, 64. **Clic derecho** vende 1; con Shift, todo lo que
  tengas. Pasando el mouse sale el precio de compra y de venta.
- Se paga de tu cuenta del banco (o con plata suelta si los bancos están apagados). Vender cobra una
  comisión (`[shop] sell_commission_percent`, 3 % por defecto) salvo en las monedas y billetes.
- Lo que no entra en el inventario va a **Entregas**; el botón lo retira.

### Qué trae

Diez categorías hechas a mano (Monedas, Básicos, Bloques, Comida, Materiales, Minerales, Mesas de trabajo,
Decoración, Tecnología, y Combate y herramientas). Además:

- **Completado automático**: todo ítem de vanilla que ninguna categoría lista se agrega a la que le
  corresponde (se decide por la pestaña del modo creativo donde vive el ítem), con el precio calculado según lo
  que cuesta fabricarlo (`vanilla_fill`).
- **Una zona por cada mod instalado**, con precios calculados de las recetas. FTB Quests queda limitado a
  sus cajas de loot, pantallas y libro, y FTB Library no tiene zona.
- Lo que se agrega solo (el completado y las zonas de mods) **tiene que tener receta**, no puede ser un ítem
  de creativo (bloques de operador, huevos) y no cuenta lo que existe solo por KubeJS: las recetas con id del
  espacio `kubejs` no valen como receta y los ítems de `kubejs` no tienen zona
  (`generated_ignored_namespaces`).
- **Todos los precios de compra se multiplican por `price_multiplier`** (10 por defecto) menos los de monedas
  y billetes; `sell_multiplier` hace lo mismo con la venta. Los precios que fijás a mano en la pantalla no se
  tocan.
- Las ofertas de `uma/trades/` que solo piden plata.

### Categorías y productos en datapack

`data/<namespace>/uma/shop/<id>.json` define una categoría:

```json
{
  "name": "Armas",
  "icon": "minecraft:iron_sword",
  "order": 10,
  "items": [
    { "item": "minecraft:iron_sword", "buy": 350.0, "sell": 35.0 },
    { "item": "minecraft:diamond", "buy": 1200.0, "sell": 150.0, "taxed": false }
  ]
}
```

`name` puede ser una clave de traducción o texto común, `buy` y `sell` están en mangos (0 desactiva esa
punta), y `taxed` en `false` evita la comisión. `item` es un id o un objeto con componentes.
`data/<namespace>/uma/shop_additions/<id>.json` suma productos a una categoría que ya existe:

```json
{ "category": "ultimatemodadditions:food", "items": [ { "item": "minecraft:cake", "buy": 150.0, "sell": 15.0 } ] }
```

### KubeJS

```js
UMA.shopCategory('nadien_teaks:armas').name('Armas').icon('minecraft:iron_sword').order(10)
  .item('minecraft:iron_sword', 350, 35).register()

UMA.shopItems('nadien_teaks:extra').category('ultimatemodadditions:food')
  .item('minecraft:cake', 150, 15).register()
```

### Editarla desde el juego

`/uma shop admin` abre la pantalla completa, con buscador y orden, y un botón **Admin**:

- **+ Zona** crea una zona con el nombre que escribiste en el buscador y el ítem de tu mano como ícono.
- **Compra / Venta** y **+ Ítem en mano** agregan lo que tengas en la mano principal con esos precios.
- **$** cambia los precios de un producto (una caja vacía deja ese precio igual), **x** lo quita, y **- Zona**
  quita la zona.

Los cambios quedan guardados en el mundo. `/uma shop reset` los deshace todos. Hacen falta los permisos
[`uma.shop.add`, `uma.shop.remove` y `uma.shop.reset`](#permisos) (o ser op), y `[shop] admin_gui` apaga esta edición.

### Configuración de la tienda

Todo esto está en [`[shop]`](#shop-tienda-jobs-daily-y-villager).

---

## Recompensas diarias

`/uma daily` abre una pantalla con tres marcos: **Diaria**, **Semanal** y **Mensual**. Se reclama con un clic en el
marco o en el botón de abajo; después el botón cuenta cuánto falta.

- **Diaria**: una vez por día real (la hora de reinicio se cambia con `[daily] reset_hour`). Lleva **racha**: si
  faltás un día, vuelve a 1. Cada día de la racha da el premio siguiente de la lista y, al terminarla, vuelve a empezar.
- **Semanal**: una vez por semana, de lunes a domingo.
- **Mensual**: una vez por mes calendario.

Al conectarte te avisa si tenés algo para reclamar.

### Los premios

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

`period` es `daily`, `weekly` o `monthly`. Cada entrada puede dar `money` (en mangos), `items` y `commands`.
Todos los archivos del mismo período se juntan en una sola lista. Con KubeJS:

```js
UMA.dailyReward('nadien_teaks:extra').period('weekly').reward(50).item('minecraft:diamond', 1).register()
```

### Premios con ítems de los mods

Cada mod instalado suma una entrada a las tres listas, con un ítem suyo que **cambia cada día, semana o mes**.
Solo se usan ítems que tienen receta, que no son de creativo ni de operador, y que cuestan menos que el tope
del período (`mod_bonus_daily_mangos`, `mod_bonus_weekly_mangos`, `mod_bonus_monthly_mangos`). En la diaria entran
en el ciclo de la racha; la semanal y la mensual dan el premio base y, además, el de un mod que va rotando.
Además hay un **bono** aparte: cada mod tiene un `mod_bonus_chance_percent` (1 % por defecto) de dar uno de sus
ítems en cada reclamo. `mod_entries` y `mod_bonus` los apagan.

### Configurarlas desde el juego

`/uma daily config` abre una pantalla para quien tenga op o el permiso [`uma.daily.config`](#permisos): el bono de
mods (encendido, porcentaje y topes), la hora de reinicio y el aviso al entrar a la izquierda; a la derecha, por
período, la lista de premios con `+ Fila`, `- Fila`, el monto, `+ Mano` (suma el ítem de tu mano) y `Sin ítems`.
Los ajustes se guardan en el TOML y los premios editados en el mundo. Una vez editada, la lista de un período
queda fija y deja de sumar los ítems de los mods hasta que se restaure.

Otros comandos: `/uma daily claim [daily|weekly|monthly]` reclama por chat, `/uma daily reset` restablece los premios a
los originales (pide op o el permiso) y `/uma daily resetplayer <jugador>` (permiso 2) reinicia los reclamos de alguien.

---

## Cuenta del equipo

Con FTB Chunks y FTB Teams, cada equipo creado (party) tiene una cuenta compartida que solo ven y usan sus
miembros:

```
/uma money team balance
/uma money team deposit <importe>      (también /uma money pay team <importe>)
/uma money team withdraw <importe>
```

Depositar lo puede hacer cualquier miembro; retirar pide el rango `[team_bank] withdraw_rank` (oficial por
defecto). Con `pays_rent` activo, la [renta de claims](#renta-de-claims) se cobra primero de esta cuenta.

---

## Permisos

Funcionan con LuckPerms, FTB Ranks o cualquier mod que use la API de permisos de NeoForge. Sin ninguno, alcanza
con ser op (permiso 2).

| Nodo | Para qué |
| --- | --- |
| `uma.shop.add` | Agregar zonas y productos desde la pantalla de la tienda |
| `uma.shop.remove` | Quitar zonas y productos |
| `uma.shop.reset` | `/uma shop reset` |
| `uma.daily.config` | `/uma daily config` y `/uma daily reset` |

---

## Baneo de ítems

Los ítems prohibidos no se pueden craftear, tener en el inventario, tirar, equipar ni colocar. Se configuran en
`config/ultimatemodadditions/bans.json5` (se crea sola y se relee cuando cambia, sin reiniciar):

```json5
{
  enabled: true,
  remove_recipes: true,
  scan_interval_ticks: 10,
  notify_cooldown_ticks: 40,
  banned: ["minecraft:tnt_minecart"],
  disabled: ["avaritia:neutron_collector"],
  rules: [
    { item: "minecraft:elytra", modes: ["equip"], message: "Nada de volar" }
  ]
}
```

| Campo | Qué hace |
| --- | --- |
| `banned` | Ítems prohibidos en todos los modos; se muestran como BANEADO |
| `disabled` | Igual, pero se muestran como DESHABILITADO (ítems sin receta en el pack) |
| `rules` | Prohibición solo para algunos modos: `craft`, `pickup`, `drop`, `equip`, `place` o `all`, con un `message` opcional |
| `remove_recipes` | Saca del juego las recetas de los ítems con el modo `craft` |
| `scan_interval_ticks` | Cada cuántos ticks se revisa el inventario de cada jugador |

Qué pasa con un ítem prohibido:

- Se le saca al jugador del inventario y aparece un aviso (`[Baneado]`) con el motivo.
- No se craftea: se le sacan las recetas al recargar (también se esconde de JEI).
- Con el modo `drop` el ítem no se puede tirar (vuelve al inventario) y con `place` no se puede colocar.
- En el cliente el tooltip cambia el nombre a BANEADO y explica la regla.

Los operadores también banean en el juego, y eso se guarda en el mundo:

```
/uma ban add all|craft|pickup|drop|equip|place [ítem] [mensaje]
/uma ban remove <ítem>
/uma ban list
```

Sin ítem, `add` banea el de la mano. Para que además pierda la receta hay que ponerlo en `bans.json5` (o con
`UMA.ban` de KubeJS) y hacer `/reload`.

---

## Eventos

Cuatro eventos con su propio archivo JSON5 en `config/ultimatemodadditions/`. Todos se crean solos con valores
por defecto, se releen cuando cambian y se pueden pisar desde KubeJS con `UMA.config('<archivo>', {...})`.
Cada evento se prende y se apaga en el mundo con `/uma event <evento> status true|false`.

| Evento | Archivo | Qué hace |
| --- | --- | --- |
| `bee` | `bee.json5` | Una **abeja cargada** aparece sola cerca de los jugadores (o se invoca agachado con un bloque de panal, o con `/uma event bee spawn`) y suelta objetos al azar durante unas rondas. Al irse suelta monedas |
| `boss` | `periodic_boss.json5` | De vez en cuando aparece un **jefe** (vanilla o de un mod) potenciado x5, x10 o x20, con habilidades únicas, y un aviso con coordenadas y dimensión. Suelta un premio al morir |
| `npc_missions` | `npc_missions.json5` | **NPCs** sin IA y con nombre aparecen delante de los jugadores con una misión de entrega de nivel fácil, difícil, ultra o hardcore. Se entrega con clic derecho y paga al completarla |
| `welcome` | `welcome.json5` | **Dinero inicial** (2500 mangos la primera vez que entra cada jugador) y **aviso de misiones** de FTB Quests al entrar |

### Abeja cargada

`wait_ticks` es el tiempo entre dos drops y `rounds_min`/`rounds_max` cuántas veces suelta. `items` es la lista
de la que sale cada drop (los repetidos pesan más, `"2x mod:item"` suelta dos y `"mod:item[componentes]"`
conserva componentes); con `rare_chance` el drop sale de `rare_items`. `excluded` nunca suelta, `coins` define las
monedas finales (de `min` a `max`), `manual_drops` son drops extra y `only_manual` hace que solo suelte eso. El
bloque `spawn` controla la aparición sola (`chance` por revisión, `player_cooldown_ticks` de descanso por jugador).

### Jefe periódico

`check_ticks`, `chance`, `min_days_between` y `first_day` controlan cuándo aparece. El jefe sale de las etiquetas
de `boss_tags` más `extra_bosses`, menos `excluded_bosses`. Cada nivel de `levels` (5, 10, 20) multiplica su vida
(hasta `max_health_cap`; lo que falta se compensa reduciendo el daño que recibe) y le da la cantidad de habilidades
de `abilities_per_level`. Las habilidades son `lightning`, `minions`, `shockwave`, `regeneration`, `shield`,
`fire_rain` y `wither_aura`, cada una con `enabled` y `every_ticks`. `rewards` funciona como la abeja, con
`tries` por nivel y `levels` en cada drop manual. El loot normal del jefe no cae.

### NPCs con misiones

`levels` tiene `easy`, `hard`, `ultra` y `hardcore`, cada uno con `name`, `color`, `weight` (probabilidad relativa),
`deliveries` y `prizes` (`[ítem, mínimo, máximo]`), `prize_count` y `xp`. `mobs` son las entidades que se usan de
cuerpo (las que no existen se saltan), `dimensions` dónde aparecen y `spawn_period_ticks` cada cuánto.

### Bienvenida

`starting_money` ingresa `mangos` en la cuenta la primera vez; cambiar `key` lo vuelve a dar a todos.
`quest_notice` recuerda abrir el libro de misiones (solo con FTB Quests si `only_with_ftb_quests` es true); los
textos vacíos usan los traducidos del mod.

### Valores por defecto

| Archivo | Valores |
| --- | --- |
| `bee.json5` | Suelta cada 60 ticks, de 5 a 12 rondas, 1 % de ítem raro, de 1 a 5 monedas al irse. Aparece sola: revisa cada 1200 ticks, 15 % por jugador, descanso de 12000 ticks por jugador, a 4-10 bloques. Se invoca agachado con un bloque de panal |
| `periodic_boss.json5` | Revisa cada 100 ticks con 0,1 % de probabilidad, desde el día 20 y al menos 20 días entre uno y otro, a 120-300 bloques. Niveles x5, x10 y x20 con 1, 2 y 3 habilidades, vida máxima 1024 y 4 de daño por nivel. Habilidades cada 160 (rayos), 300 (esbirros), 160 (onda), 100 (regeneración), 400 (escudo), 120 (lluvia de fuego) y 60 ticks (aura marchita) |
| `npc_missions.json5` | Aparece uno cada 6000 ticks por jugador si no hay otro a 48 bloques, a 6-10 bloques adelante, solo en el Overworld. Pesos fácil 50, difícil 30, ultra 15 y hardcore 5, con 1, 1, 2 y 3 premios |
| `welcome.json5` | 2500 mangos al entrar por primera vez (mensaje a los 160 ticks) y aviso de misiones a los 200 ticks, solo con FTB Quests |
| `bans.json5` | Activado, revisa el inventario cada 10 ticks, avisa como máximo cada 40 ticks y trae como baneados y deshabilitados las listas del pack Endless World (214 y 23 ítems); los ítems de mods que no estén instalados se saltan sin escribir nada en la consola |

Las listas de ítems, premios y misiones que trae el mod son las del pack Endless World (con ítems de varios mods); los de mods que no estén instalados se saltan sin escribir nada en la consola. Se reemplazan por las tuyas en el archivo.

---

## Coliseo

`ultimatemodadditions:coliseum`

Una dimensión propia con un anfiteatro romano construido por el mod. No es un mundo plano: el
generador está vacío y la arena se levanta sola la primera vez que carga la dimensión.

### Qué tiene

- Arena de arena con muro de podio alrededor.
- Cinco gradas escalonadas.
- Muralla exterior con arcos en dos niveles.
- Cuatro puertas en cruz.
- Iluminación y un portal de vuelta junto a la puerta norte.

Se entra por el **portal** o con `/uma coliseum enter`. Siempre aparecés sobre la arena.

Si te caés fuera del anfiteatro, el mod te devuelve a la arena en vez de dejarte caer al vacío.

### El portal

Se arma **igual que uno del Nether pero con obsidiana llorosa**: marco rectangular, mínimo 4×5
contando el marco (2×3 de hueco), hasta 23×23. Las cuatro esquinas tienen que estar.

Para prenderlo, **clic derecho con la [llave del coliseo](#la-llave) en cada una de las cuatro
esquinas**. El mod te va avisando por cuántas vas (`Esquina 2 de 4`). En la cuarta se gasta una
llave y el portal se abre. El orden no importa y podés dar la vuelta al marco entre clic y clic.

Si rompés un bloque del marco, el portal se apaga solo, como el del Nether.

Adentro del coliseo hay un portal ya abierto junto a la puerta norte que te devuelve de donde
viniste. Ese no pide nada.

#### Requisitos para pasar

Que el portal esté abierto no alcanza: te tiene que dejar pasar a vos. Hacen falta **100 niveles de
experiencia** de vanilla, que no se gastan.

Si no cumplís, el portal te rechaza y te dice por chat qué te falta y cuánto llevás. Se comprueba
**por jugador**: no podés meter ni arrastrar a alguien que no cumpla, porque a cada uno se le mira
lo suyo al entrar. Salir del coliseo no pide nada.

Todo esto se cambia en `[coliseum.portal]`:

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enforce_requirements` | true | Si es `false` el portal deja pasar a cualquiera |
| `required_experience_levels` | 100 | Niveles de experiencia; no se gastan |

Para probarlo sin farmear: `/xp set @s 100 levels`.

### Generadores de la arena

Al construir la arena se ponen generadores repartidos en un anillo sobre la arena, cada uno sobre
un bloque de arenisca cincelada. Cada generador lleva **un tipo de mob**, repartidos en orden por
la lista de la config, así que aparecen todos los tipos que pongas. El que caería sobre el punto de
aparición se saltea.

De serie son doce: zombi, esqueleto, araña, creeper, husk, stray, bruja, saqueador, blaze,
esqueleto wither, vindicador y enderman.

```
/uma spawners list
/uma spawners place
/uma spawners clear
```

`clear` **saca todos** los generadores del coliseo, incluidos los que pongas a mano. `place` los
vuelve a poner según la config, borrando los anteriores primero. Los dos piden permiso 2; `list` lo
puede usar cualquiera.

Para sacarlos para siempre, poné `enabled = false` en `[coliseum.spawners]` y corré
`/uma spawners clear`.

#### Config de generadores

En `[coliseum.spawners]`:

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Pone generadores al construir la arena |
| `entities` | 12 mobs hostiles | Qué tipos usar, uno por generador |
| `count` | 12 | Cuántos poner; 0 no pone ninguno |
| `min_spawn_delay` | 200 | Espera mínima entre tandas, en ticks |
| `max_spawn_delay` | 600 | Espera máxima entre tandas, en ticks |
| `spawn_count` | 4 | Cuántos mobs intenta sacar cada tanda |
| `max_nearby_entities` | 8 | Se frena si ya hay tantos vivos cerca |
| `required_player_range` | 24 | A qué distancia tiene que haber un jugador |
| `spawn_range` | 6 | A cuántos bloques del generador pueden salir |

Los ids que no existan se saltean con un aviso en el log, así que podés poner mobs de otros mods
sin romper nada si no están instalados.

Los mobs que salen de estos generadores igual pasan por las [reglas de mobs](#reglas-de-mobs) y por
la dificultad activa: salen escalados y sueltan monedas y bolsas como cualquier otro.

### La llave

`ultimatemodadditions:coliseum_key` se craftea con un lingote de oro, una perla de ender y una
pepita de oro en columna. **No se puede comprar** en el puesto de intercambio: está en la etiqueta
`ultimatemodadditions:not_purchasable`.

Sirve para prender el portal y se gasta al completar las cuatro esquinas. Una llave abre un portal;
después el portal queda abierto para siempre, hasta que rompas el marco.

### Dificultad

La dimensión tiene una dificultad activa que vale para toda la partida, y la usan todas las reglas
de mob que no declaran una propia:

```
/uma difficulty get
/uma difficulty list
/uma difficulty set ultimatemodadditions:nightmare
```

Ver [Dificultades](#dificultades) y [Reglas de mobs](#reglas-de-mobs).

### Reconstruirlo

```
/uma rebuild_arena
```

Sirve si cambiaste el radio o la altura en la config, o si alguien lo destrozó. Pide permiso 2.

### Config del coliseo

En `[coliseum]`:

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Activa la dimensión |
| `build_arena` | true | Construye el anfiteatro al cargar |
| `arena_radius` | 30 | Radio en bloques del piso de arena |
| `arena_floor_y` | 64 | Altura del piso |
| `player_count_scaling` | 0.25 | Cuánto escala por jugador |

---

## KubeJS

Si KubeJS está instalado, el mod agrega el binding global `UMA`. **Sólo funciona en los scripts de
servidor** (`kubejs/server_scripts/`), porque los datos cargan junto con el datapack. Si lo llamás
desde `startup_scripts` o `client_scripts`, la entrada se descarta al entrar al mundo y el mod te
avisa en el log. Se vuelven a inyectar en cada `/reload`, así que el orden de carga no es algo de lo
que tengas que preocuparte.

La API es de **builders encadenados**. Cada uno arranca con `UMA.<tipo>('id')`, le vas pegando
métodos, y termina con `.register()`. **Sin `.register()` no pasa nada.**

Los ids sin namespace se resuelven a `ultimatemodadditions:`.

```js
UMA.lootBag('nadien_teaks:mitica')
  .name('Bolsa mitica')
  .tier('mythic')
  .rolls(5, 7)
  .guaranteed('ultimatemodadditions:10_lucas', 1)
  .entry('minecraft:netherite_block', 1, 2, 10)
  .register()
```

### Los builders

| Builder | Equivale a |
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

`effect(id, amplificador, duracion, probabilidad)` — una duración de `-1` es permanente.
`equipment(ranura, item, probabilidad, probabilidadDeSoltarlo)` — ranuras: `mainhand`, `offhand`,
`head`, `chest`, `legs`, `feet`.

### `UMA.mobRule(id)`

```js
UMA.mobRule('nadien_teaks:zombis')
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

`drop(item, min, max, probabilidad)` · `coin(denominacion, min, max, probabilidad)` ·
`bag(idBolsa, probabilidad)`.

### `UMA.lootBag(id)`

```js
UMA.lootBag('nadien_teaks:mitica')
  .name('Bolsa mitica')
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

`entry(item, peso)` o `entry(item, min, max, peso)`. `guaranteed(item)`, `guaranteed(item, cantidad)`
o `guaranteed(item, min, max)`.

### `UMA.bagDrop(id)`

Agrega botín a bolsas que ya existen, sin reescribirlas.

```js
UMA.bagDrop('nadien_teaks:cobre_en_todas')
  .allTiers()
  .entry('minecraft:copper_ingot', 2, 8, 10)
  .register()

UMA.bagDrop('nadien_teaks:extra_legendaria')
  .bag('ultimatemodadditions:legendary')
  .guaranteed('ultimatemodadditions:20_lucas', 1)
  .register()

UMA.bagDrop('nadien_teaks:solo_altas')
  .tiers('epic', 'mythic', 'legendary', 'omega')
  .entry('minecraft:nether_star', 1, 1, 4)
  .register()
```

`bag(id)`, `bags(...)` y `tiers(...)` se suman. `allTiers()` es atajo de `tiers('all')`.
`replace(true)` borra el contenido previo antes de agregar.

### `UMA.trade(id)`

```js
UMA.trade('nadien_teaks:mitica')
  .name('Bolsa mitica')
  .category('bags')
  .price(50000)
  .cost('minecraft:emerald', 8)
  .resultBag('nadien_teaks:mitica')
  .sortOrder(90)
  .register()
```

`result(item)` / `result(item, cantidad)` para objetos, `resultBag(id)` para bolsas. `price` es
dinero y se paga con cualquier combinación de monedas, con vuelto.

### `UMA.shopCategory(id)`, `UMA.shopItems(id)` y `UMA.dailyReward(id)`

```js
UMA.shopCategory('nadien_teaks:armas').name('Armas').icon('minecraft:iron_sword').order(10)
  .item('minecraft:iron_sword', 350, 35).register()

UMA.shopItems('nadien_teaks:extra').category('ultimatemodadditions:food')
  .item('minecraft:cake', 150, 15).register()

UMA.dailyReward('nadien_teaks:extra').period('monthly').reward(500).item('minecraft:diamond', 4).register()
```

`item(id, compra, venta)` en las de tienda, y `reward(monto)` abre una entrada nueva a la que `item(id, cantidad)`
le va sumando objetos.

### `UMA.config(sistema, json)` y `UMA.ban(modo, ítem, mensaje)`

`UMA.config('bee', {...})` pisa valores de los archivos JSON5 de [Eventos](#eventos) y de `bans` (los objetos
se mezclan; las listas reemplazan a las del archivo). `UMA.ban('all', 'minecraft:tnt', 'Nada de TNT')` suma un
baneo fijo (`all`, `craft`, `pickup`, `drop`, `equip` o `place`):

```js
UMA.config('bee', { rounds_max: 20, spawn: { chance: 0.3 } })
UMA.config('periodic_boss', { min_days_between: 5 })
UMA.ban('craft', 'minecraft:tnt_minecart')
```

Los nombres de sistema son `bee`, `periodic_boss`, `npc_missions`, `welcome` y `bans`.

### Escapes para casos raros

Cuando un builder no cubre algo, los métodos `raw*` aceptan un objeto tal cual:

```js
UMA.mobRule('nadien_teaks:raro')
  .rawMatch({ regex: ['^minecraft:.*_zombie$'], exclude: ['minecraft:drowned'] })
  .register()

UMA.lootBag('nadien_teaks:libros')
  .rawEntry({
    item: 'minecraft:enchanted_book',
    weight: 10,
    components: { 'minecraft:stored_enchantments': { levels: { 'minecraft:mending': 1 } } }
  })
  .register()
```

También siguen los métodos viejos `UMA.addLootBag(id, obj)`, `UMA.addTrade(id, obj)` y compañía,
que reciben el JSON entero. Sirven para portar datapacks tal cual, pero para escribir de cero
conviene el builder.

### Ejemplos listos para usar

En `run/kubejs/` hay un `uma_ejemplos.js` en cada carpeta, comentado y probado:

- `server_scripts/uma_ejemplos.js` — todo lo de UMA: bolsas, adiciones, trades, una dificultad, una
  regla de mob y una oferta con precio. Usa `minecraft:bedrock` y
  `minecraft:iron_golem_spawn_egg` como items de referencia.
- `startup_scripts/uma_ejemplos.js` — explica por qué UMA no va ahí y muestra qué sí: registrar
  items nuevos con `StartupEvents.registry`, para después repartirlos con las bolsas de UMA.
- `client_scripts/uma_ejemplos.js` — tooltips avisando qué pide cada objeto.

### Sin escribir scripts

KubeJS también carga `kubejs/data/`, así que podés dejar los JSON en
`kubejs/data/nadien_teaks/uma/mob_rules/…` y funciona igual.

### Si algo está mal

Los errores de formato salen en el log del servidor con el id de la entrada, y esa entrada se
descarta sin romper el resto.

---

## Comandos

`/ums` es un alias de `/uma`: todo funciona con los dos nombres.

```
/uma tps
/uma ping [jugadores]
/uma coliseum enter | leave
/uma rebuild_arena
/uma spawners list | place | clear
/uma difficulty get | list | set <id>
/uma bag <jugadores> <bolsa> [cantidad]
/uma help [section]
/uma money balance | pay | give | take | set
/uma money team balance | deposit | withdraw
/uma shop [admin | reset]
/uma jobs [browse | list | join | leave | leaveall | stats | info | top | boost | admin]
/uma daily [claim | config | reset | resetplayer]
/uma rent [status | pay | extend | reset]
/uma ban add all|craft|pickup|drop|equip|place [ítem] [mensaje] | remove <ítem> | list
/uma event list [active] | <evento> status [true|false] | bee|boss|npc_missions spawn [jugador]
```

`/uma help` lista las secciones y `/uma help <sección>` dice para qué sirve cada comando (solo muestra los que podés usar). Todos estos comandos cuelgan de `/uma` (`/ums` es un atajo) para no chocar con los comandos de otros mods.

### `tps`

Muestra el rendimiento real del servidor, que casi todos los mods reportan mal:

- **TPS** y **MSPT** medio de los últimos 100 ticks, contra el presupuesto de 50 ms.
- El **peor tick** de ese periodo.
- El MSPT de **cada dimensión** por separado.

Los colores marcan cuándo va justo (amarillo) o mal (rojo).

### `ping`

Sin argumentos muestra el tuyo. Con un selector, el de todos. Verde por debajo de 100 ms, amarillo
hasta 250, rojo por encima.

### `coliseum`

`enter` te lleva a la arena y guarda de dónde veniste; `leave` te devuelve ahí.

### `spawners`

`list` cuenta los generadores del coliseo, `place` los pone según la config borrando los que haya, y
`clear` los saca todos. `place` y `clear` piden permiso 2. Ver
[Coliseo](#generadores-de-la-arena).

### `rebuild_arena`

Reconstruye el anfiteatro. Sirve si cambiaste el radio o la altura en la config, o si alguien lo
destrozó. Pide permiso 2.

### `difficulty`

`get` muestra la dificultad activa, `list` las disponibles, `set` la cambia para toda la partida. Es
la que usan las reglas de mob que no declaran una propia. `set` pide permiso 2.

### `bag`

Entrega bolsas por id. Pide permiso 2.

### `/uma money`

Cuentas del banco. Los importes son en mangos, con decimales opcionales; el sufijo `l` son lucas, así
que `1.5l` son 1500 mangos.

```
/uma money balance [jugador]
/uma money pay <jugador> <importe>
/uma money give <jugadores> <importe>
/uma money take <jugadores> <importe>
/uma money set <jugadores> <importe>
```

`balance` de otro jugador, `give`, `take` y `set` piden permiso nivel 2.

### `/uma shop`

Abre la [tienda](#tienda) (pantalla «Tiendita») desde cualquier lado. El nivel de permiso y si hay que
estar al lado de un puesto están en `[shop]`. `/uma shop admin` abre la pantalla completa para editarla y
`/uma shop reset` deshace lo editado; ver [Permisos](#permisos).

### `/uma jobs`

Abre la pantalla de trabajos. `list` y `browse` los muestran, `join` y `leave` lo hacen a
mano, `stats` muestra tu progreso, `info` qué paga cada trabajo, `top` el ranking, y `boost` y `admin` (permiso 2)
son del duplicador de experiencia y de administración. Ver [Trabajos](#trabajos).

### `/uma daily`

Abre las [recompensas diarias](#recompensas-diarias). `claim` reclama por chat, `config` abre la pantalla de
configuración, `reset` restablece los premios y `resetplayer` reinicia los reclamos de un jugador.

### `/uma rent`

Con FTB Chunks y FTB Teams. Abre la pantalla de renta de claims. `/uma rent status` la muestra en el chat,
`/uma rent pay` paga un período ahora, y `/uma rent extend <jugador> <días>` y `/uma rent reset <jugador>` (permiso
nivel 2) cambian el estado de un equipo.

---

## Configuración

`config/ultimatemodadditions-common.toml`

Son los interruptores generales. El contenido en sí vive en [JSON](#datapacks), no acá.

### `[coliseum]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Activa la dimensión |
| `build_arena` | true | Construye el anfiteatro la primera vez |
| `arena_radius` | 30 | Radio del piso de arena |
| `arena_floor_y` | 64 | Altura del piso |
| `player_count_scaling` | 0.25 | Escalado extra por jugador |

También la dificultad por defecto y si el botín custom sólo aplica dentro del coliseo.

### `[coliseum.portal]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enforce_requirements` | true | Si es `false` el portal deja pasar a cualquiera |
| `required_experience_levels` | 100 | Niveles de experiencia; no se gastan |

Ver [Coliseo](#el-portal).

### `[coliseum.spawners]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Pone generadores al construir la arena |
| `entities` | 12 mobs hostiles | Qué tipos usar, uno por generador |
| `count` | 12 | Cuántos poner; 0 no pone ninguno |
| `min_spawn_delay` | 200 | Espera mínima entre tandas, en ticks |
| `max_spawn_delay` | 600 | Espera máxima entre tandas, en ticks |
| `spawn_count` | 4 | Cuántos mobs intenta sacar cada tanda |
| `max_nearby_entities` | 8 | Se frena si ya hay tantos vivos cerca |
| `required_player_range` | 24 | A qué distancia tiene que haber un jugador |
| `spawn_range` | 6 | A cuántos bloques del generador pueden salir |

Ver [Coliseo](#generadores-de-la-arena).

### `[mob_scaling]`

Activa el escalado, si sólo aplica dentro del coliseo, multiplicadores globales y tope de vida.

### `[coins]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Los mobs sueltan monedas y billetes |
| `only_in_coliseum`, `only_from_player_kills` | false | Acotan dónde caen |
| `show_preview_tooltip` | true | Imagen grande al pasar el mouse por la plata, la billetera y la tarjeta |
| `chance_multiplier`, `boss_chance_multiplier` | 1.0 | Multiplican todas las probabilidades de abajo (tope 1.0) |
| `max_count_per_denomination` | 1 | Cuántas de una denominación suelta una tirada exitosa |
| `dimension_blacklist` | vacía | Dimensiones donde los mobs no sueltan plata |

`[coins.chances]` tiene una probabilidad por denominación (`5_centavos` … `20_lucas`), y `[coins.chests]`
tiene `enabled`, `chance` (0.0001), `min_count`, `max_count`, y `table_blacklist` y `table_whitelist`,
listas de expresiones regulares sobre el id de la tabla de botín.

### `[wallet]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `max_balance_mangos` | 100 quintillones | Lo máximo que aguanta una billetera, solo dígitos |
| `withdraw_amounts_mangos` | 10 … 1000000 | Botones de retiro |
| `max_withdraw_mangos` | 100000000 | Lo máximo que entrega un retiro |
| `loose_cash_first` | true | Gastar la plata suelta antes que el saldo de las billeteras |
| `max_wallets_counted` | 4 | Cuántas billeteras cuentan para el saldo |

### `[bank]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Cajeros, tarjetas y cuentas |
| `max_balance_mangos` | 100 quintillones | Lo máximo que aguanta una cuenta |
| `card_bound_to_owner` | true | La tarjeta solo anda para su dueño |
| `card_price_mangos` | 0 | Precio de una tarjeta nueva |
| `stall_card_mode` | `FALLBACK` | `OFF`, `FALLBACK` o `FIRST` |
| `withdraw_amounts_mangos` | 10 … 1000000 | Botones de retiro del cajero |

### `[rent]`

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Cobrar renta de claims |
| `period_days`, `use_game_days` | 7, false | Días entre pagos, reales o del juego |
| `first_period_free` | true | El primer período de un equipo nuevo no cuesta |
| `base_price_mangos`, `price_per_chunk_mangos` | 0, 100 | El precio de un período |
| `grace_days`, `warn_days` | 1.0, 1.0 | Tiempo para pagar tras un fallo, y aviso antes del vencimiento |
| `charge_members` | true | Cobrar a los otros miembros si el dueño no alcanza |
| `skip_server_teams` | true | No cobrar nunca a los equipos de servidor |
| `check_interval_seconds` | 60 | Segundos entre chequeos |

### `[shop]`, `[jobs]`, `[daily]`, `[team_bank]` y `[villager]`

`[shop]`:

| Opción | Por defecto | Qué hace |
| --- | --- | --- |
| `enabled` | true | Activa la tienda (la que abren `/uma shop` y el puesto) |
| `permission_level` | 0 | Permiso para usar `/uma shop` |
| `require_stall_nearby`, `stall_radius` | false, 8 | Obligar a estar cerca de un puesto |
| `sell_commission_percent` | 3.0 | Comisión de las ventas que no son libres de comisión |
| `max_amount` | 2304 | Lo máximo que compra o vende un clic |
| `admin_gui` | true | Permite editar la tienda con los permisos `uma.shop.*` |
| `price_multiplier`, `sell_multiplier` | 10.0, 1.0 | Multiplican los precios de compra y de venta (no las monedas) |
| `generated_require_recipe` | true | Lo agregado solo tiene que tener receta |
| `generated_skip_creative` | true | Lo agregado solo salta los ítems que solo existen en creativo |
| `generated_ignored_namespaces` | kubejs | Espacios de nombres cuyas recetas no cuentan y cuyos ítems no se agregan |
| `mod_zones` | true | Una zona por cada mod instalado |
| `mod_zone_blacklist` | minecraft, neoforge, ultimatemodadditions, ftblibrary | Mods sin zona |
| `mod_zone_filters` | `ftbquests=(loot\|screen\|book)` | Limita una zona a los ítems cuyo id coincide con la regex (`modid=regex`) |
| `mod_zone_markup`, `mod_zone_sell_ratio` | 1.3, 0.1 | Compra = costo de fabricación × markup; venta = compra × ratio |
| `mod_zone_max_items` | 400 | Ítems por zona |
| `vanilla_fill` | true | Completar las categorías con lo de vanilla que falte |
| `vanilla_fill_markup`, `vanilla_fill_sell_ratio` | 1.2, 0.1 | Igual que arriba, para vanilla |

`[jobs]`: `enabled`, `max_per_player` (1), `income_multiplier`, `xp_multiplier`, `xp_needed_multiplier` (1.0),
`pay_to` (`ACCOUNT` o `CASH`), `show_income`, `ignore_creative`, `ignore_spawner_mobs`,
`daily_income_limit_mangos` (0 = sin tope), `top_size` (10), `explore_chunk_limit` (20000),
`progress_alerts` (25, 50, 75) y `reward_commands` (true).

`[daily]`: `enabled`, `reset_hour` (0), `pay_to`, `reward_commands`, `notify_on_login`, `mod_entries` (true),
`mod_bonus` (true), `mod_bonus_chance_percent` (1.0), y los topes `mod_bonus_daily_mangos` (30),
`mod_bonus_weekly_mangos` (200) y `mod_bonus_monthly_mangos` (1000).

`[team_bank]`: `enabled`, `party_only` (solo equipos creados), `withdraw_rank` (`MEMBER`, `OFFICER` u
`OWNER`) y `pays_rent`.

`[villager]`: `enabled`, `name`, `scale`, `max_uses`, `villager_xp`, y `trades`, una lista de cambios
`"<cantidad>x<id>=<cantidad>x<id>"` entre denominaciones. El cambista (**El Tío To Flashero**) muestra
**todas** sus ofertas desde el primer nivel. Se consigue con el huevo `flashero_spawn_egg` o poniendo un puesto de
intercambio junto a un aldeano sin trabajo; con la ropa dorada propia.

Los textos de cada pantalla, las categorías de la tienda, los trabajos y los premios diarios se generan con
datagen (`runData`); para cambiarlos sin recompilar se pisan con archivos de datapack o con KubeJS.

### `[loot_bags]`

Activa las bolsas, si solo caen dentro del coliseo o solo por muertes de un jugador, y la probabilidad de
que una bolsa caiga directamente.

---

## Ejemplo completo

Un pack chiquito que toca todo: una dificultad, una regla de mob, una bolsa, una adición a las
bolsas que ya existen y una oferta. Todo bajo el namespace `nadien_teaks`.

Va en `config/openloader/data/nadien_teaks/` con
[OpenLoader](https://www.curseforge.com/minecraft/mc-mods/open-loader), o en
`world/datapacks/nadien_teaks/data/nadien_teaks/` si preferís un datapack normal.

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

### `uma/mob_rules/esqueletos_wither.json`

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
    { "bag": "nadien_teaks:premio_jefe", "chance": 0.05 }
  ]
}
```

### `uma/loot_bags/premio_jefe.json`

```json
{
  "name": "Premio de jefe",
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

### `uma/loot_bag_additions/cobre_en_todas.json`

```json
{
  "tiers": ["all"],
  "entries": [
    { "item": "minecraft:copper_ingot", "count": { "min": 2, "max": 8 }, "weight": 10 }
  ],
  "replace": false
}
```

### `uma/trades/premio_jefe.json`

```json
{
  "name": "Premio de jefe",
  "category": "bags",
  "sort_order": 90,
  "price": 50000,
  "cost": [ { "item": "minecraft:emerald", "count": 8 } ],
  "result": { "bag": "nadien_teaks:premio_jefe", "count": 1 },
  "enabled": true
}
```

### Lo mismo en KubeJS

Todo lo de arriba en un solo archivo, `kubejs/server_scripts/nadien_teaks.js`:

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

UMA.lootBag('nadien_teaks:premio_jefe')
  .name('Premio de jefe')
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

UMA.mobRule('nadien_teaks:esqueletos_wither')
  .priority(50)
  .entities('minecraft:wither_skeleton')
  .dimensions('ultimatemodadditions:coliseum')
  .difficulty('nadien_teaks:brutal')
  .experienceMultiplier(2)
  .drop('minecraft:netherite_scrap', 1, 2, 0.25)
  .coin('1000', 1, 1, 0.35)
  .bag('nadien_teaks:premio_jefe', 0.05)
  .register()

UMA.bagDrop('nadien_teaks:cobre_en_todas')
  .allTiers()
  .entry('minecraft:copper_ingot', 2, 8, 10)
  .register()

UMA.trade('nadien_teaks:premio_jefe')
  .name('Premio de jefe')
  .category('bags')
  .price(50000)
  .cost('minecraft:emerald', 8)
  .resultBag('nadien_teaks:premio_jefe')
  .sortOrder(90)
  .register()
```

`/reload` y listo. Los errores de formato salen en el log del servidor con el id de la entrada, y
esa entrada se descarta sin romper el resto.

---

## El sistema de habilidades

Estaba acá y ahora tiene mod propio: **Ultimate Skills**, un árbol de nodos donde cada nodo, cada
conexión, cada bono y cada efecto se define en JSON o KubeJS. Los dos mods son independientes: se
instala cualquiera de los dos suelto, o los dos.
