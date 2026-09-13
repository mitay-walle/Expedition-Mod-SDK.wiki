[Русский](References) · [English](References-EN)

[Download and open SDK](GettingStarted-EN) | [Asset authoring](AssetAuthoring-EN) | [Build and install](CreatingAMod-EN) | [Architecture](Architecture-EN) | [Unity Manual and references](References-EN)

---

# References

**On this page**

[Unity Manual](#section-1)

The SDK design was informed by:

- [Introduction to Modding Unity Games With Addressables](https://www.kodeco.com/14494028-introduction-to-modding-unity-games-with-addressables) — the separate Unity project and secondary-catalog workflow.
- [Unity Addressables: Build content in a separate project](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html) — official multi-project requirements and version compatibility.
- [Unity Addressables: Load additional catalogs](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/LoadContentCatalogAsync.html) — runtime secondary-catalog loading and catalog lifetime.
- [Unity Addressables: Asset dependencies](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetDependencies.html) — why referenced runtime types must already exist in the game.
- [Unity managed code stripping](https://docs.unity3d.com/Manual/managed-code-stripping.html) — why Player stripping is not used to manufacture SDK reference assemblies.
- [Unity Addressables sample repository](https://github.com/Unity-Technologies/Addressables-Sample) — reference examples only; its README explicitly says samples are not guaranteed to be tested or maintained.

Project decisions and limitations are recorded in [Architecture](Architecture-EN).

<a id="section-1"></a>

## Unity Manual

| Window or task | Manual |
|---|---|
| Project | [Unity Manual](https://docs.unity3d.com/6000.0/Documentation/Manual/ProjectView.html) |
| Inspector | [Unity Manual](https://docs.unity3d.com/6000.0/Documentation/Manual/UsingTheInspector.html) |
| ScriptableObject | [Unity Manual](https://docs.unity3d.com/6000.0/Documentation/Manual/class-ScriptableObject.html) |
| Prefab | [Unity Manual](https://docs.unity3d.com/6000.0/Documentation/Manual/CreatingPrefabs.html) |
| Sprite Import Settings | [Unity Manual](https://docs.unity3d.com/6000.0/Documentation/Manual/texture-type-sprite.html) |
| Addressables overview | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AddressableAssetsOverview.html) |
| Addressables Groups | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Groups.html) |
| Addressables Labels | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Labels.html) |
| AssetReference | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetReferences.html) |
| Asset dependencies | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetDependencies.html) |
| String Tables | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/StringTables.html) |
| Content catalogs | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/LoadContentCatalogAsync.html) |
| Multiple projects | [Unity Manual](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html) |


---

| ← Previous | Contents | Next → |
|---|---|---|
| [Architecture](Architecture-EN) | [Home](Home) | [Home](Home) |
