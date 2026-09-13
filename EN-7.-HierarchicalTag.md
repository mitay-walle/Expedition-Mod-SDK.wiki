[Русский](RU-7.-HierarchicalTag)

# Hierarchical Tag

A hierarchical tag is a name with several levels: `Items/Food/Apple` identifies a section, group and specific value. This structure helps organize and select gameplay IDs.

See Epic Games' [Gameplay Tags guide](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-tags-in-unreal-engine) for the principle. Unreal separates levels with dots; Hierarchical String examples use `/`. Unreal's parent-tag matching does not automatically apply to Expedition.

## In the game

This approach is used throughout the project for gameplay IDs and categories:

| System | Fields |
|---|---|
| Items | Item Id, Category, Equipment Socket, Supply Id |
| Recipes | Recipe Id, Crafting Station Ids |
| Progression | Milestone Id, Progression Flags |
| Research | Type Id, Peleng Id |
| World | Weather Id, Tags, Persistent Prefab Id, Snap Type |
| Interactions | Presentation Id, Blocker Ids |

In the main game's Editor, [Hierarchical String](https://github.com/mitay-walle/com.mitay-walle.hierarchical-string) displays a tree of registry values. The stored value is a plain string. The SDK has no tree picker: enter the value in the string field.

[Base-game ID registry](https://github.com/mitay-walle/Expedition-Mod-SDK/blob/main/Docs/HierarchicalStringRegistry.txt) is included in the SDK at `Docs/HierarchicalStringRegistry.txt`. Categories appear in `[brackets]`, followed by values for string fields.

## In a mod

1. Give new content a unique ID prefixed with the mod ID, e.g. `myteam.survey/item/mineral`.
2. To reference existing content, copy its complete supported ID, e.g. `Crafting/FieldPrinter`.
3. Preserve case and separators. Keep published IDs stable: configurations and saves reference them.

A hierarchical name alone does not enable inheritance or prefix matching. Assign Addressable labels `Catalog.*` separately; see [IDs and labels](EN-4.-AssetAuthoring#section-1).
