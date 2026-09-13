[Русский](RU-4.-AssetAuthoring)

# Asset authoring

Create content inside [your mod](EN-5.-CreatingAMod#new-mod). Install the [built package](EN-5.-CreatingAMod#section-4) in the game.

<a id="section-1"></a>

## IDs and labels

**Manifest `mod.json`**

| Field | Purpose |
|---|---|
| `modId` | Mod ID, for example `myteam.survey` |
| `content.id` | Content entry ID |
| `content.address` | Exact asset **Address** |

Set the gameplay ID separately in **Item Id**, **Recipe Id**, **Milestone Id** or **Id**. Use [hierarchical names](EN-7.-HierarchicalTag) prefixed with `<modId>/`. Preserve case and published IDs.

**Addressables Groups**

| Field | Purpose |
|---|---|
| **Address** | Asset loading key |
| [Addressable labels](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Labels.html) | Game catalog registration, such as `Catalog.Item` |
| [Group](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Groups.html) | Mod build group: `Mod_<modId>` |

For direct loading, **Address** is sufficient.

<a id="section-2"></a>

## New asset

1. Open `Assets/Mods/<Name>/Content` in [Project](https://docs.unity3d.com/6000.0/Documentation/Manual/ProjectView.html).
2. Create a [ScriptableObject](https://docs.unity3d.com/6000.0/Documentation/Manual/class-ScriptableObject.html) through **Create** below, or **Duplicate** an example.
3. Name the file by type and purpose: `Item Resources Copper.asset`. Set a new **Item Id** and the remaining fields; renaming a file does not change its ID.
4. In **Window > Asset Management > Addressables > Groups**, move the asset into `Mod_<modId>`. Set its **Address** and required **Addressable labels**.
5. Add a `mod.json → content` entry with that address. Then [build and install the mod](EN-5.-CreatingAMod#section-3).

<a id="section-3"></a>

## Asset types

| Category | Type | Purpose |
|---|---|---|
| Building | `BuildRecipeConfig` | Construction resources and resulting object |
| Items | `ItemConfig` | Resource, consumable or equipment parameters |
| Items | `ItemRecipeConfig` | Ingredients, output and crafting time |
| Research | `MilestoneConfig` | Progression milestone conditions |
| Research | `MilestoneRecipeUnlockConfig` | Recipes unlocked by a milestone |
| Research | `PelengCatalog` | Direction-finder catalog data |
| Research | `RecipeFragmentSetConfig` | Links fragments to unlockable recipes |
| Research | `ResearchRecipeConfig` | Research-process recipe |
| Research | `ResearchSampleConfig` | Research of an item sample and its milestone |
| Research | `ResearchSurveyConfig` | Research survey parameters |
| World | [Persistent prefab](https://docs.unity3d.com/6000.0/Documentation/Manual/CreatingPrefabs.html) | World object with stable save identity |
| World | `WeatherDefinition` | Weather duration, frequency and presentation |

**Creation and Addressable labels**

Menu paths start at **Project > Create**. Use `content.kind = Data` for configurations.

| Type | Create | Addressable labels |
|---|---|---|
| `BuildRecipeConfig` | Game > Building ><br>Recipe | `Catalog.Recipe`, optionally `Catalog.Recipe.Initial` |
| `ItemConfig` | Expedition > Items ><br>Item Config | `Catalog.Item` |
| `ItemRecipeConfig` | Expedition > Recipes ><br>Item Recipe | `Catalog.Recipe` |
| `MilestoneConfig` | Game > Progression ><br>Milestone | `Catalog.Milestone` |
| `MilestoneRecipeUnlockConfig` | Game > Recipes ><br>Milestone Unlock | `Catalog.Recipe.Unlock` |
| `PelengCatalog` | Expedition > Peleng ><br>Catalog | `Catalog.Peleng` |
| `RecipeFragmentSetConfig` | Game > Recipes ><br>Fragment Set | `Catalog.Recipe.FragmentSet` |
| `ResearchRecipeConfig` | Expedition > Recipes ><br>Research Recipe | `Catalog.Recipe.Research` |
| `ResearchSampleConfig` | Expedition > Research ><br>Sample | `Catalog.Research.Sample` |
| `ResearchSurveyConfig` | Expedition > Research ><br>Survey | `Catalog.Research.Sample` |
| [Persistent prefab](https://docs.unity3d.com/6000.0/Documentation/Manual/CreatingPrefabs.html) | Create from supported game components | `Persistence.Prefab` |
| `WeatherDefinition` | Game > Environment ><br>Weather | `Catalog.Weather` |

Custom persistent prefabs still require game components missing from the SDK, including `PersistentObject` and `InteractableItemPickup`.

### Other configurations

| Asset | Purpose | Create |
|---|---|---|
| `CelestialBodyDefinition` | Celestial body appearance and parameters | Create > Environment > Celestial Body |
| `FootstepAudioProfile` | Surface footstep sounds | Create > Audio > Footstep Audio Profile |
| `LayeredAudioClip` | Audio clip assembled from layers | Create > Audio > Layered Audio Clip |
| `ADSRClipGenerator` | Sound generator with an ADSR envelope | Create > Audio > Generators > ADSR Clip Generator |
| `InteractActionConfig` | Interaction action | Expedition > Interact ><br>Action |
| `InteractGatherSourceConfig` | Gathering source | Expedition > Interact ><br>Gather Source |
| `InteractGatherResultConfig` | Gathering result | Expedition > Interact ><br>Gather Result |
| `InteractPresentationCatalog` | Interaction presentation | Expedition > Interact ><br>Presentation Catalog |
| `AnalyzerZoneConfig` | Analyzer research-zone parameters | Create > Expedition > Research > Analyzer Zone |
| `InputPromptCatalog` | Input actions mapped to displayed prompts | Create > Game > UI > Input Prompt Catalog |
| `DialogueConfig` | Dialogue lines and settings | Duplicate ResearchAndEvents/Content/Dialogue Mineral Research.asset within your package |
| `VolumeProfile` | Visual Volume effect settings | Create/duplicate in your Content folder |

These configurations support authoring and loading by address; automatic registration depends on the game system.

<a id="section-4"></a>

## Item

![Item Inspector fields](images/item-consumable-inspector.png)

Use `Production/Content/Item Consumable Restorative.asset` for a consumable or `Item Resources Mineral.asset` for a resource.

| Field | Value |
|---|---|
| **Item Id** | Unique ID, such as `myteam.survey/item/copper` |
| **Name / Description** | [Localized String](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Scripting.html#localizedstring) table and key with RU/EN translations |
| **Category** | Category from the [registry](EN-7.-HierarchicalTag), such as `Resources` |
| **Sprite** | [AssetReferenceSprite](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetReferences.html) for the icon |
| **Pickup** | Your mod’s prefab. If left empty, the default prefab is used |
| **Shape** | Expand: inventory size and occupied cells |
| **Component Configs** | Expand: components listed below; no `null` entries |
| **Pickup Audio / Use Audio** | Optional pickup and use sounds |

For your PNG, set [**Texture Type = Sprite**, **Sprite Mode = Single**](https://docs.unity3d.com/6000.0/Documentation/Manual/texture-type-sprite.html), click **Apply**, and include the icon in the mod as `Texture`.

### Item components

Define the item’s purpose and behavior.

**Component Configs** stores [SerializeReference](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SerializeReference.html) implementations of `ItemFeatureConfig`. All 17 available types:

| Type | Purpose |
|---|---|
| `BuildingToolConfig` | Building tool |
| `DurabilityConfig` | Maximum durability |
| `EquipmentConfig` | Equipment prefab and socket |
| `FlashlightConfig` | Flashlight power and durability cost |
| `FootwearConfig` | Walking, sprinting, jumping and footsteps |
| `SolarBatteryConfig` | Solar charging rate |
| `SupplySlotConfig` | Replaceable power-source slot |
| `SupplySourceConfig` | Supply type, charge and capacity |
| `ToolbarToolConfig` | Right-hand toolbar tool prefab |
| `ValueChangeConfig` | Actor value change on use |
| `PelengToolConfig` | Direction finder and power use |
| `AnalyzerToolConfig` | Analyzer placement |
| `CameraToolConfig` | Camera range and frame area |
| `RecorderToolConfig` | Recorder range and duration |
| `ResearchSampleItemConfig` | Research-sample marker |
| `GatheringToolConfig` | Tool gathering methods |
| `ScannerToolConfig` | Scan action and power cost |

The consumable example contains `ValueChangeConfig`: **Key** = `Health`, **Value** = `15`, **Supply Cost** = `0`. Click **+** in **Component Configs**, then select a type in [TriInspector](https://github.com/codewriter-packages/Tri-Inspector). No additional attributes are needed. **None** clears the component.

<a id="section-5"></a>

## Recipe

![Recipe Inspector fields](images/recipe-inspector-overview.png)

1. Create **Expedition > Recipes > Item Recipe**.
2. Set **Recipe Id**, **Result**, and a positive **Result Count**.
3. Add items and positive amounts to **Ingredients**.
4. Set **Crafting Station Ids**, such as `Crafting/FieldPrinter`, and a positive **Production Duration**.
5. Assign `Catalog.Recipe`. Add `Catalog.Recipe.Initial` for availability from the start.

For a milestone unlock, use `MilestoneRecipeUnlockConfig`: **Milestone**, **Recipes**, and `Catalog.Recipe.Unlock`. Omit `Catalog.Recipe.Initial` on that recipe.

<a id="section-6"></a>

## Research

1. Create an `ItemConfig` and a `MilestoneConfig`.
2. Leave automatic conditions empty for a manual milestone.
3. Create a **Research Sample**: assign **Source Item**, **Milestone**, a positive **Duration**, and localized **Description**.
4. Set **Prerequisite** if needed. Assign each asset its **Addressable labels** from the table.

## Weather

Set `WeatherDefinition` **Id**, positive **Entry / Exit Duration**, and a positive **Hold Duration** range. **Weight** and **Cooldown** must be nonnegative.

Assign your own [Volume Profile](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/manual/Volumes.html). **Color** identifies the episode in the timeline editor. Leave **Effects** and **Timeline** empty for a simple episode.

<a id="section-7"></a>

## Localization

1. In **Window > Asset Management > Localization Tables**, create a [String Table Collection](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/QuickStartGuide.html#7-string-localization-create-a-string-table-collection) with **ru** and **en** locales under `Content/Localization`.
2. Add [keys and translations](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/StringTables.html). Select the table and key in **Localized String** fields.
3. Include both tables and **Shared Table Data** in the mod group and `content` as `Data`. Address: `<modId>/<path relative to Content>`.
4. Preserve automatically assigned **Localization labels**. Exclude the editor-only `StringTableCollection.asset` from the bundle.

## Asset references

Direct references to materials, `AudioClip`, and `VolumeProfile` within the mod are included as [bundle dependencies](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetDependencies.html). An `AssetReference` needs a catalog entry.

Manifest `dependencies` specifies versions and load order; direct references to private assets or neighboring mods are prohibited.

<a id="section-9"></a>

## Errors

| Error | Fix |
|---|---|
| Asset fails to load | Check the **Addressable** checkbox, **Addressable labels**, the `Mod_<modId>` group, and that **Address** matches `content.address` |
| Duplicate gameplay ID | Change the copied asset's ID |
| `No translation found` | Check the key, RU/EN tables, **Shared Data**, and Localization labels |
| Changes not visible | Reinstall the package and restart the game |

If the settings are correct, check errors in the Editor **Console** or the game’s **Player.log**.
