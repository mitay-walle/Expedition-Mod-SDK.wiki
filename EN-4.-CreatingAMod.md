[Русский](RU-4.-CreatingAMod)

# Creating, building and installing a mod

Step-by-step guide: [creating assets, Inspector fields and Addressables labels](EN-3.-AssetAuthoring).

<a id="section-1"></a>

## Source files

Each mod has its own `Assets/Mods/<Name>` folder, with `mod.json` at the root and its own assets in `Content`. Shared authoring types live in `Assets/Expedition Mod SDK/Runtime`, under `Expedition.ModApi.asmdef`. Mods do not contain executable code.

`mod.json` uses schemaVersion `2`, a unique `modId`, a `major.minor.patch` version, minimumGameVersion, dependencies and content. The source `catalog` is empty; the builder writes the final API/Editor/Addressables/URP versions, target and catalog path. Each entry's `id` and `address` start with `<modId>/`. Keep published IDs stable for content referenced by saves.

Supported kinds: Data, Prefab, Texture, Material, Audio. Additive uses an empty targetId. Replacement requires a declared game slot; a manifest entry alone does not implement a replacement. The test packages use Additive.

Runtime labels are preserved in the catalog. Game domain owners collect membership by labels across all loaded locators; the group name does not determine runtime membership. Domain labels include Catalog.Item, Catalog.Recipe, Catalog.Weather, Catalog.Milestone and Catalog.Research.Sample. The celestial body profile and dialogue currently demonstrate authoring/deserialization, not automatic integration into gameplay.

<a id="new-mod"></a>

## New mod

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

1. Expedition > Mod SDK > Configure Project creates Mod_myteam.survey and the file entry for the existing manifest
2. Assign [domain labels](EN-3.-AssetAuthoring#section-3) manually; Configure Project does not create user assets or assign all labels. TextAsset needs no domain label for explicit loading
3. Select the new mod in Mod Workspace and build
4. Update manifest content and group entries together
5. Data, Prefab, Texture, Material, Audio
6. Additive: empty targetId. Replacement: declared slot and implemented game owner required; examples have no such slots

<a id="section-2"></a>

## Authoring

Edit assets in the standard Inspector. The consumable already contains a ValueChangeConfig that changes Health. The recipe uses the verified base-game station ID `Crafting/FieldPrinter`. Volume profiles are weather dependencies, not separate Addressables entries. Mod packages must not reference private game assets or directly reference assets in another mod: such assets could otherwise be silently included in the bundle. Cross-package links require a stable ID supported by the domain and a dependencies entry.

Add each public asset to `Mod_<modId>` and assign the address declared in the manifest. Preserve domain and localization labels. The sample.author example retains its original verification address `sample.author/additive/sample-text`.

Making a configuration type available in the Inspector is insufficient for a new family: it also needs registration by a game owner, localization, saving, handle lifetime management and gameplay verification. The SDK's tools for creating all new polymorphic elements are not complete; existing elements can be edited.

<a id="section-3"></a>

## Building

![Mod Workspace: Mod, Validate, Build, Mods directory, Install](images/workspace-overview.png)


Open **Expedition > Mod SDK > Mod Workspace** → select a mod → **Validate** → **Build selected**. **Build all mods** produces four separate packages. ModBuildCommand is the only build owner. It includes only the selected mod group, temporarily makes it the default for helper bundles, uses `expedition-mod://<modId>/...`, then restores the group settings.

For external catalogs, see [Unity — Load content catalogs](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/LoadContentCatalogAsync.html). Building content separately from the main project is covered by [Unity — Load content from multiple projects](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html). Expedition SDK handles installation into Mods and manifest compatibility checks.

Output: `Builds/Packages/<modId>-<version>/mod.json` and a platform subfolder containing the catalog, hash and bundles. Run **Verify Built Bundles** before distribution.

<a id="section-4"></a>

## Installation

1. Close the game. The mod set is fixed at startup; hot switching is unsupported.
2. Locate the game's `Application.persistentDataPath/Mods`. For the current Survival_2024 Windows project, this is usually `%USERPROFILE%/AppData/LocalLow/DefaultCompany/Survival_2024/Mods`, depending on Company/Product settings.
3. Select this folder in Mod Workspace and click **Install selected**, or manually copy the entire `<modId>-<version>` folder from Builds/Packages.
4. Install dependencies first. Do not keep two versions of one modId installed together. To update, close the game, remove only the old package folder and install the new one.
5. Restart the game. Verify catalog loading and actual gameplay use. Successful copying does not prove the gameplay scenario.

The installer does not overwrite a different installed version. Reinstalling identical content changes nothing. It checks versions, dependencies, conflicts, catalog/hash/bundles and verifies the copied bytes. Compatibility is checked against the current SDK contract and game version 0.1.0; it does not automatically detect the version of an arbitrary executable.

<a id="section-5"></a>

## Verification status

- All four packages build with real Addressables BuildPlayerContent for Windows x64.
- All 22 declared assets were loaded from external catalog locations in built bundles. The expected TextAsset was read.
- Installation of all packages and repeated identical installation were verified in a separate temporary directory.
- Tutorials: separate Russian / English editions with six pages each, a shared language-selection container, identical action criteria, correct sub-assets and preservation of the current scene.
- Gameplay verification of all 15 original scenario units in Editor/standalone, pickup/build prefabs, stable replacements and AI remain unfinished integration work.

<a id="section-6"></a>

## Verified Survival integration

All four catalogs were connected through the normal startup from persistentDataPath/Mods. Game owners registered three sample items, recipe sample.production/recipe/restorative and weather sample.world/weather/amber. This proves registration, not completion of the full gameplay scenario.

The three test items use allowed references to the base IronMineral presentation: pickup GUID `50657e48d704d3a4eafff44f314eec59`, sprite GUID `2bd969b03cd9b244e8769b0ece3ed32a`, subobject `IronMineral`. These assets are absent from the SDK and mod bundles; the compatible base-game catalog resolves them. Items retain their own stable IDs. External references have no local object in a clean SDK.

Helper MonoScripts/built-in bundles receive a distinct modId prefix so that packages can be loaded together.
