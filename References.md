[Русский](References) · [English](References-EN)

[Скачать и открыть SDK](GettingStarted) | [Создание ассетов](AssetAuthoring) | [Сборка и установка](CreatingAMod) | [Архитектура](Architecture) | [Unity Manual и источники](References)

---

# Источники

**На этой странице**

[Unity Manual](#section-1)

При проектировании SDK использовались:

- [Introduction to Modding Unity Games With Addressables](https://www.kodeco.com/14494028-introduction-to-modding-unity-games-with-addressables) — отдельный Unity-проект и подключение дополнительного каталога.
- [Unity Addressables: Build content in a separate project](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html) — официальные требования к нескольким проектам и совместимости версий.
- [Unity Addressables: Load additional catalogs](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/LoadContentCatalogAsync.html) — загрузка дополнительных каталогов в runtime и время их жизни.
- [Unity Addressables: Asset dependencies](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetDependencies.html) — почему типы, используемые assets, уже должны присутствовать в игре.
- [Unity managed code stripping](https://docs.unity3d.com/Manual/managed-code-stripping.html) — почему stripping Player не используется для получения reference assemblies SDK.
- [Unity Addressables sample repository](https://github.com/Unity-Technologies/Addressables-Sample) — справочные примеры; README предупреждает, что их проверка и поддержка не гарантированы.

Решения проекта и ограничения описаны на странице [Архитектура](Architecture).

<a id="section-1"></a>

## Unity Manual

| Окно или задача | Руководство |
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

| ← Назад | Оглавление | Далее → |
|---|---|---|
| [Архитектура](Architecture) | [Home](Home) | [Home](Home) |
