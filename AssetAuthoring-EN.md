[Русский](AssetAuthoring) · [English](AssetAuthoring-EN)

[Download and open SDK](GettingStarted-EN) | [Asset authoring](AssetAuthoring-EN) | [Build and install](CreatingAMod-EN) | [Architecture](Architecture-EN) | [Unity Manual and references](References-EN)

---

# Creating and labeling assets

**On this page**

[Identifiers and labels](#section-1) · [Create an asset in an existing mod](#section-2) · [Types and labels](#section-3) · [Configure an item](#section-4) · [Configure a recipe](#section-5) · [Research and weather](#section-6) · [Localization and dependencies](#section-7) · [Create your own package](#section-8) · [Common errors](#section-9)

This guide covers the SDK source project. Install the built folder from Builds/Packages into the game; do not copy source `.asset`, `.cs` or `.meta` files there. Read the Unity version from ProjectSettings/ProjectVersion.txt.

Links below cover official Addressables 2.11, Localization 1.5 and Unity 6 APIs. Exact versions remain defined by ProjectVersion.txt and Packages/manifest.json. `Catalog.*`, gameplay IDs, `mod.json` and Mods are Expedition contracts, not built-in Unity conventions.

<a id="section-1"></a>

## Identifiers and labels

| Value | Where | Purpose |
|---|---|---|
| modId | mod.json | Unique package name, e.g. `myteam.survey` |
| Gameplay ID | Inspector: Item Id, Recipe Id, Milestone Id or Id | Identity used by game owners and saves |
| Address | Addressables Groups | Asset load key |
| content.id | Manifest content entry | Unique package entry; does not assign a gameplay ID automatically |
| content.address | Same entry | Must exactly match the group's Address |
| [Label](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Labels.html) | Addressables Groups | Selects the game catalog that registers the asset |
| [Group](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Groups.html) | Addressables Groups | Selects the build package; does not register content in the game |

Example: Mineral.asset uses Item Id `myteam.survey/item/mineral`, Address/content.address `myteam.survey/mineral.asset`, label `Catalog.Item`, group `Mod_myteam.survey`. content.id may equal Address. Prefix IDs and Addresses with `<modId>/`; case matters. Keep published gameplay IDs and persistent prefab addresses stable.

GameObject Tags, Inspector Asset Labels and filenames do not replace **Addressables Labels**. `Item`, `Recipes`, `Weather` and `Mod.Example` do not replace domain `Catalog.*` labels.

<a id="section-2"></a>

## Create an asset in an existing mod

Unity Manual: [Project](https://docs.unity3d.com/6000.0/Documentation/Manual/ProjectView.html) · [Inspector](https://docs.unity3d.com/6000.0/Documentation/Manual/UsingTheInspector.html).

Configurations use [ScriptableObject](https://docs.unity3d.com/6000.0/Documentation/Manual/class-ScriptableObject.html); Create entries use [CreateAssetMenu](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/CreateAssetMenuAttribute.html). Types already exist in the SDK; no new C# script is needed to create an instance.

| Step | Action |
|---|---|
| 1 | Open `Assets/Mods/<Name>/Content` in Project. Start with Production. |
| 2 | Use the **Create** menu below, or Duplicate an example **within the same mod**. Unity assigns a new GUID and preserves authored values. |
| 3 | Assign a new gameplay ID and fill in fields. Renaming a copied file does not change Item Id/Recipe Id. |
| 4 | Open **Window > Asset Management > Addressables > Groups**. Drag the asset into `Mod_<modId>`. Do not make the whole Content folder Addressable. |
| 5 | Set Address and exact labels. Configure Project expects `<modId>/<path relative to Content>`, with extension and `/`, e.g. `myteam.survey/mineral.asset`. Localization tables restored by the builder require the same format. |
| 6 | Add one `content` manifest entry per explicit Addressable group entry, and vice versa. |
| 7 | In **Expedition > Mod SDK > Mod Workspace**, select the mod, **Validate**, then **Build selected**. Run **Expedition > Mod SDK > Verify Built Bundles** afterwards. |
| 8 | Install and verify registration by the game owner, then actual use. Validate checks manifest/group structure, not every label, domain field or gameplay effect. |

`Create Test Mods` generates supplied examples. It does not register every new user asset or repair arbitrary configurations.

<a id="section-3"></a>

## Types and labels

Create paths below are relative to Project's **Create** menu. ScriptableObject configurations use content.kind `Data`.

| Asset | Purpose | Create | Addressables labels |
|---|---|---|---|
| ItemConfig: resource/consumable/item | Resource, consumable or equipment parameters | Expedition > Items > Item Config | `Catalog.Item` |
| ItemRecipeConfig | Ingredients, output and crafting time | Expedition > Recipes > Item Recipe | `Catalog.Recipe` |
| Initially known recipe | Recipe available at game start | Same recipe menu | `Catalog.Recipe`, `Catalog.Recipe.Initial` |
| MilestoneConfig | Progression milestone conditions | Game > Progression > Milestone | `Catalog.Milestone` |
| MilestoneRecipeUnlockConfig | Recipes unlocked by a milestone | Game > Recipes > Milestone Unlock | `Catalog.Recipe.Unlock` |
| RecipeFragmentSetConfig | Links fragments to unlockable recipes | Game > Recipes > Fragment Set | `Catalog.Recipe.FragmentSet` |
| ResearchRecipeConfig | Research-process recipe | Expedition > Recipes > Research Recipe | `Catalog.Recipe.Research` |
| ResearchSampleConfig | Research of an item sample and its milestone | Expedition > Research > Sample | `Catalog.Research.Sample` |
| ResearchSurveyConfig | Research survey parameters | Expedition > Research > Survey | `Catalog.Research.Sample` |
| WeatherDefinition | Weather duration, frequency and presentation | Game > Environment > Weather | `Catalog.Weather` |
| PelengCatalog | Direction-finder catalog data | Expedition > Peleng > Catalog | `Catalog.Peleng` |
| BuildRecipeConfig | Construction resources and resulting object | Game > Building > Recipe | `Catalog.Recipe`, optionally `Catalog.Recipe.Initial` |
| [Persistent prefab](https://docs.unity3d.com/6000.0/Documentation/Manual/CreatingPrefabs.html) | World object with stable save identity | Create from supported game components | `Persistence.Prefab` |

These labels identify existing load paths, not proof of all Player mechanics. Do not label arbitrary prefabs Persistence.Prefab: they must satisfy the base game's PersistentObject and component contracts.

### Types without automatic integration

| Asset | Purpose | Create |
|---|---|---|
| CelestialBodyDefinition | Celestial body appearance and parameters | Create > Environment > Celestial Body |
| FootstepAudioProfile | Surface footstep sounds | Create > Audio > Footstep Audio Profile |
| LayeredAudioClip | Audio clip assembled from layers | Create > Audio > Layered Audio Clip |
| ADSRClipGenerator | Sound generator with an ADSR envelope | Create > Audio > Generators > ADSR Clip Generator |
| InteractActionConfig, InteractGatherSourceConfig, InteractGatherResultConfig, InteractPresentationCatalog | Interaction action, gathering source/result and presentation | Create > Expedition > Interact > Action / Gather Source / Gather Result / Presentation Catalog |
| AnalyzerZoneConfig | Analyzer research-zone parameters | Create > Expedition > Research > Analyzer Zone |
| InputPromptCatalog | Input actions mapped to displayed prompts | Create > Game > UI > Input Prompt Catalog |
| DialogueConfig | Dialogue lines and settings | Duplicate ResearchAndEvents/Content/ResearchDialogue.asset within your package |
| VolumeProfile | Visual Volume effect settings | Create/duplicate in your Content folder |

Include such assets as `Data`/`Mod.Example` for explicit loading and bundle verification. Invented `Catalog.Dialogue` or `Catalog.Sky` labels do nothing without a game consumer. AI mob authoring and the original 15-unit scenario remain unfinished.

<a id="section-4"></a>

## Configure an item

![Inspector: Address, Group, Catalog.Item, Item Id, Name, Description](images/item-inspector.png)


Duplicate Production/Content/Mineral.asset in the same folder. Change Item Id, Name and Description, then register the copy.

| Inspector field | Value |
|---|---|
| Item Id | New stable ID, e.g. `sample.production/item/copper` |
| Name / Description | Localized String: your table and key, with RU/EN translations |
| Category | Nonempty supported category; examples use `Resources` |
| Pickup | Compatible persistent pickup; allowed base IronMineral reference in [Creating a mod](CreatingAMod-EN) |
| [Sprite Import Settings](https://docs.unity3d.com/6000.0/Documentation/Manual/texture-type-sprite.html) | [AssetReferenceSprite / AssetReference](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetReferences.html). Own PNG: Texture Type = Sprite (2D and UI), Sprite Mode = Single, Apply; add to group/manifest as Texture |
| Shape | Inventory dimensions/occupied cells; check that it fits |
| Component Configs | Existing game component/use data; no null elements |
| Pickup Audio / Use Audio | Supported audio data; keep optional references as in the working example |

Restorative contains a polymorphic ValueChangeConfig changing Health. Duplicate it within Production and change ID, localization and existing values. The Inspector cannot yet select all new [SerializeReference](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SerializeReference.html) types: increasing Size with null does not create behavior. Equipment/tools use ItemConfig and nested configurations; complete new-tool authoring remains unfinished.

Base pickup/sprite references may look empty in a clean SDK because those assets exist only in the game. Use only documented allowed GUIDs. Do not copy private prefabs/paid images; arbitrary private-project GUIDs are not a supported API.

<a id="section-5"></a>

## Configure a recipe

![Recipe: Catalog.Recipe, Recipe Id, Result, Ingredients, Crafting Station Ids](images/recipe-inspector.png)


Create **Expedition > Recipes > Item Recipe** in the same mod as its result and ingredients.

| Field | Required value |
|---|---|
| Recipe Id | Unique stable ID |
| Result / Result Count | Your ItemConfig / positive count |
| Ingredients | At least one Item with positive Count |
| Crafting Station Ids | At least one supported ID; no duplicates; example `Crafting/FieldPrinter` |
| Production Duration | Positive |

| Unlock behavior | Setup |
|---|---|
| Register recipe | `Catalog.Recipe` |
| Available initially | Also `Catalog.Recipe.Initial` |
| Unlock by milestone | Create Game > Recipes > Milestone Unlock; assign Milestone and Recipes; label `Catalog.Recipe.Unlock`; omit Initial |

<a id="section-6"></a>

## Research and weather

| Research step | Setup |
|---|---|
| Create source item and milestone | ItemConfig and MilestoneConfig |
| Manual milestone | Leave Crafted Or Picked Up Items, Discovered Recipes, Built Recipes and Progression Flags empty |
| Research Sample | Assign Milestone, Source Item, positive Duration and localized Description |
| Access restriction | Optional Prerequisite |
| Registration | Label all three separately; references do not register them |

| WeatherDefinition field | Setup |
|---|---|
| Id | Unique |
| Weight / Cooldown | Nonnegative |
| Entry Duration / Exit Duration | Positive |
| Hold Duration | Minimum positive, maximum at least minimum |
| Profile | Your own VolumeProfile |
| Color | Timeline editor color, not atmosphere color |
| Effects and Entry/Hold/Exit Timeline | Empty for simple weather without game VFX; timelines require a compatible Effects prefab, not an arbitrary GameObject |

<a id="section-7"></a>

## Localization and dependencies

Official guides: [String Tables](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/StringTables.html), [LocalizedString](https://docs.unity3d.com/Packages/com.unity.localization@1.5/api/UnityEngine.Localization.LocalizedString.html).

| Step | Action |
|---|---|
| 1 | Window > Asset Management > Localization Tables: create a uniquely named String Table Collection using existing ru/en locales |
| 2 | Save under Content/Localization; add keys and both translations; select table/key in Localized String, not display text |
| 3 | Add RU table, EN table and Shared Table Data to the mod group and manifest as Data, each with its own Address; do not bundle editor-only StringTableCollection.asset |
| 4 | Preserve Localization labels. Do not replace them with Catalog.Item. Build preparation returns declared tables from generated Unity groups to the owning mod |
| 5 | Verify both languages in the game UI; loading a table alone does not prove all LocalizedString references work |

| Reference | Rule |
|---|---|
| Direct material/AudioClip/VolumeProfile in the same mod | Included as a dependency; no separate Addressable entry required. See [Asset dependencies](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetDependencies.html) |
| AssetReference | Must resolve through a catalog; explicitly register your target or use an allowed base reference |
| Example VolumeProfile | Keep implicit; separate registration may produce multiple Object locations and fail one-address/one-asset validation |
| ItemConfig from another mod in Result/Ingredients | Rejected: dependencies define order/minimum versions, not stable-ID semantics for Object fields. Keep linked assets together unless the domain supports external IDs |

<a id="section-8"></a>

## Create your own package

See Unity's [Load content from multiple projects](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html). This manifest and Configure Project are Expedition-specific.

Create `Assets/Mods/Survey/Content`, add your own `readme.txt`, and place this `mod.json` beside Content:

```json
{
  "schemaVersion": "2",
  "modId": "myteam.survey",
  "version": "0.1.0",
  "displayName": "Survey",
  "description": "My content pack",
  "minimumGameVersion": "0.1.0",
  "catalog": "",
  "dependencies": [],
  "content": [
    {
      "id": "myteam.survey/readme.txt",
      "address": "myteam.survey/readme.txt",
      "kind": "Data",
      "mode": "Additive",
      "targetId": ""
    }
  ]
}
```

| Step | Action |
|---|---|
| Configure | Expedition > Mod SDK > Configure Project creates Mod_myteam.survey and the file entry for the existing manifest |
| Label | Assign domain labels manually; Configure Project does not create user assets or assign all labels. TextAsset needs no domain label for explicit loading |
| Build | Select the new mod in Mod Workspace and build |
| Extend | Update manifest content and group entries together |
| kind | Data, Prefab, Texture, Material, Audio |
| mode | Additive: empty targetId. Replacement: declared slot and implemented game owner required; examples have no such slots |

<a id="section-9"></a>

## Common errors

| Symptom | Check |
|---|---|
| Asset bundled but absent from item/weather owner | Exact Catalog.* label, type and game registration |
| Group contains N entries, manifest declares M | Add missing manifest entry or remove extra explicit group entry; implicit dependencies are not entries |
| Address declared but not in group | content.address vs Address, case/extension and selected modId group |
| Duplicate ItemConfig/recipe ID | Change copied ID, not only filename |
| Pickup prefab required / missing sprite | Compatible base reference or supported custom prefab/Addressable sprite |
| No translation found | Table, key, RU/EN rows, Shared Data and Localization labels in catalog |
| Another AssetBundle with the same files is already loaded | Rebuild all packages with current ModBuildCommand and per-mod MonoScripts/built-in names |
| Installed changes invisible | Stop game/Play Mode, replace entire package folder, restart |

See [Creating and installing a mod](CreatingAMod-EN) for build/install, save compatibility and verification limits.


---

| ← Previous | Contents | Next → |
|---|---|---|
| [Download and open SDK](GettingStarted-EN) | [Home](Home) | [Build and install](CreatingAMod-EN) |
