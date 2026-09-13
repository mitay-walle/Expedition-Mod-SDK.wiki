[Русский](RU-4.-CreatingAMod)

# Build and install

<a id="section-1"></a>

## Mod files

| Path | Contents |
|---|---|
| `Assets/Mods/<Name>/mod.json` | ID, version, dependencies and content entries |
| `Assets/Mods/<Name>/Content` | The mod's own assets |
| `Builds/Packages/<modId>-<version>` | Built package for installation |

Mods contain data and assets. Addressables does not compile new `.cs` files: prefab components must already exist in the game and SDK.

<a id="new-mod"></a>

## New mod

1. Create `Assets/Mods/Survey/Content` and add your own `readme.txt`.
2. Create `mod.json` beside **Content**:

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

3. Run **Expedition > Mod SDK > Configure Project**. Assets declared in the manifest receive the group `Mod_myteam.survey`.
4. Assign [Addressable labels](EN-3.-AssetAuthoring#section-3) to game configurations. This `TextAsset` needs no label.
5. Open **Mod Workspace**, refresh the list, and select the new mod.

Use these `content.kind` values: `Data`, `Prefab`, `Texture`, `Material`, or `Audio`. For `Additive`, leave `targetId` empty. `Replacement` requires an implemented game replacement; existing examples currently use `Additive`.

<a id="section-2"></a>

## Assets

[Configure the assets](EN-3.-AssetAuthoring). **Address** must match `content.address`; each group entry needs one manifest entry.

For new addresses, use `<modId>/<path relative to Content>`. Existing addresses can remain unchanged when files are renamed. Preserve published gameplay IDs.

Keep domain and localization **Addressable labels**. The mod itself needs no label.

<a id="section-3"></a>

## Build

![Mod Workspace](images/workspace-overview.png)

1. Open **Expedition > Mod SDK > Mod Workspace**.
2. Select a mod, click **Validate**, then **Build selected**.
3. **Build all mods** produces a separate package for each mod.
4. Click **Open packages**.

The builder creates `mod.json`, a [catalog](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/LoadContentCatalogAsync.html), a hash and bundles. The SDK's `expedition-mod://` scheme resolves them within the installed folder. See Unity's [content from multiple projects](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html).

<a id="section-4"></a>

## Install

1. Close the game or stop **Play Mode**.
2. In **Mod Workspace**, select the `Mods` folder inside the **main game's** [Application.persistentDataPath](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Application-persistentDataPath.html).
3. Click **Install selected**. Alternatively, copy the entire `<modId>-<version>` folder there.
4. Install dependencies. For an update, remove the old version of that mod; two versions of one `modId` cannot be installed together.
5. Restart the game.

The current Survival Windows path is usually `%USERPROFILE%/AppData/LocalLow/DefaultCompany/Survival_2024/Mods`. Use the game's folder, not the SDK folder or the folder beside the executable.

<a id="section-5"></a>

## Support

Building and loading all four packages, plus registration of three items, a recipe and weather, have been verified. The full gameplay scenario, custom pickup/build prefabs, AI and address replacements remain unfinished.

<a id="section-6"></a>

## Base references

Examples use the base `IronMineral` presentation. These references have no local object in a clean SDK; the game's base catalog resolves them.

| Reference | Value |
|---|---|
| Pickup GUID | `50657e48d704d3a4eafff44f314eec59` |
| Sprite GUID | `2bd969b03cd9b244e8769b0ece3ed32a` |
| Sprite subobject | `IronMineral` |

These game assets are not distributed with the SDK. Mod items retain their own IDs.
