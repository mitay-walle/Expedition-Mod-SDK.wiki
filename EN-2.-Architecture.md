[Русский](RU-2.-Architecture)

The SDK is a separate Unity project for creating Expedition content. It includes **game configuration types, sample mods and build tools**. The game and SDK use matching configuration types, allowing the game to read assets created in the SDK.

## Mod contents

Each mod has its own `Assets/Mods/<Name>` folder:

- **`mod.json`** describes the mod: ID, name, version, dependencies and asset list.
- **`Content`** contains the author's configurations, images, audio, translations and prefabs.

A **configuration** defines content parameters. For example, `ItemConfig` describes an item, its icon, inventory shape and behaviour components. `ItemRecipeConfig` connects ingredients to the resulting item and crafting duration.

The game executes the behaviour. Item components use existing actions such as consuming an item, equipping it or gathering resources. This kind of mod does not add new `.cs` scripts. Custom prefabs require components already available in both the game and SDK.

## Connections

Assets can reference each other: **recipe → item → icon**, **research → sample and milestone**. Include your own images, audio and prefabs in the mod; enter player-facing text in **RU/EN** tables.

| Value | Role |
|---|---|
| **Game ID** | Identity of an item, recipe or other configuration; keep it stable after publication |
| **Address** | Address used to load an asset |
| **Addressable labels** | Identify the game system that registers the content, for example `Catalog.Item` |
| **Group** | Collects assets for building one mod |

See [asset authoring](EN-4.-AssetAuthoring) and [hierarchical names](EN-7.-HierarchicalTag).

## Build and install

**Mod Workspace** builds source assets into a package containing `mod.json`, a catalog and content files. Install the entire package in the game; players do not need the SDK source project.

At startup, the game reads mods from `persistentDataPath/Mods`, checks compatibility and dependencies, then loads their content. Adding, updating or removing a mod requires a **game restart**.

Start with [SDK setup](EN-3.-GettingStarted), then [create and build a mod](EN-5.-CreatingAMod#new-mod).
