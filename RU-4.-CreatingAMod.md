[English](EN-4.-CreatingAMod)

# Сборка и установка

<a id="section-1"></a>

## Файлы мода

| Путь | Содержимое |
|---|---|
| `Assets/Mods/<Name>/mod.json` | ID, версия, зависимости и записи контента |
| `Assets/Mods/<Name>/Content` | Собственные ассеты мода |
| `Builds/Packages/<modId>-<version>` | Готовый пакет для установки |

Мод содержит данные и ассеты. Addressables не компилирует новые `.cs`: компоненты prefab должны уже существовать в игре и SDK.

<a id="new-mod"></a>

## Новый мод

1. Создайте `Assets/Mods/Survey/Content` и положите туда свой `readme.txt`.
2. Рядом с **Content** создайте `mod.json`:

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

3. Выполните **Expedition > Mod SDK > Configure Project**. Для ассетов из манифеста появится группа `Mod_myteam.survey`.
4. Для игровых конфигураций назначьте [Addressable labels](RU-3.-AssetAuthoring#section-3). Для этого `TextAsset` label не нужен.
5. Откройте **Mod Workspace**, обновите список и выберите новый мод.

В `content` указывайте `kind`: `Data`, `Prefab`, `Texture`, `Material` или `Audio`. У `Additive` поле `targetId` пустое. Режим `Replacement` требует реализованной в игре замены; существующие примеры пока используют `Additive`.

<a id="section-2"></a>

## Ассеты

[Заполните поля ассетов](RU-3.-AssetAuthoring). **Address** должен совпадать с `content.address`; каждой записи группы соответствует одна запись манифеста.

Для нового адреса используйте `<modId>/<путь относительно Content>`. Назначенные адреса можно сохранить при переименовании файлов. Не меняйте опубликованные игровые ID.

Сохраняйте доменные и локализационные **Addressable labels**. Служебный label мода не требуется.

<a id="section-3"></a>

## Сборка

![Mod Workspace](images/workspace-overview.png)

1. Откройте **Expedition > Mod SDK > Mod Workspace**.
2. Выберите мод и нажмите **Проверить**, затем **Собрать мод**.
3. Кнопка **Собрать все моды** выпускает отдельный пакет для каждого мода.
4. Нажмите **Открыть готовые пакеты**.

Сборщик создаёт `mod.json`, [catalog](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/LoadContentCatalogAsync.html), hash и bundles. Схема SDK `expedition-mod://` связывает их с установленной папкой. Подход Unity: [контент из отдельного проекта](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/MultiProject.html).

<a id="section-4"></a>

## Установка

1. Закройте игру или остановите **Play Mode**.
2. В **Mod Workspace** укажите папку `Mods` внутри [Application.persistentDataPath](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/Application-persistentDataPath.html) **основной игры**.
3. Нажмите **Установить пакет**. Альтернатива: скопируйте туда целиком папку `<modId>-<version>`.
4. Установите зависимости. Для обновления удалите старую версию этого мода; две версии одного `modId` одновременно не допускаются.
5. Запустите игру заново.

Для текущего Survival на Windows путь обычно `%USERPROFILE%/AppData/LocalLow/DefaultCompany/Survival_2024/Mods`. Нужна папка игры, а не SDK или папка рядом с exe.

<a id="section-5"></a>

## Поддержка

Проверены сборка и загрузка четырёх пакетов, регистрация трёх предметов, рецепта и погоды. Полный игровой сценарий, собственные pickup/build prefab, AI и адресные замены ещё не завершены.

<a id="section-6"></a>

## Базовые ссылки

Примеры используют представление базового `IronMineral`. В чистом SDK эти ссылки не имеют локального объекта; в игре их разрешает базовый каталог.

| Ссылка | Значение |
|---|---|
| Pickup GUID | `50657e48d704d3a4eafff44f314eec59` |
| Sprite GUID | `2bd969b03cd9b244e8769b0ece3ed32a` |
| Sprite subobject | `IronMineral` |

Эти игровые ассеты не распространяются с SDK. У самих модовых предметов остаются собственные ID.
