[English](EN-4.-AssetAuthoring)

# Создание ассетов

Создавайте контент в папке [своего мода](RU-5.-CreatingAMod#new-mod). В игру устанавливается [собранный пакет](RU-5.-CreatingAMod#section-4).

<a id="section-1"></a>

## ID и метки

**Манифест `mod.json`**

| Поле | Назначение |
|---|---|
| `modId` | ID мода, например `myteam.survey` |
| `content.id` | ID записи контента |
| `content.address` | Точное значение **Address** ассета |

Игровой ID задаётся отдельно в **Item Id**, **Recipe Id**, **Milestone Id** или **Id**. Используйте [иерархические имена](RU-7.-HierarchicalTag) с префиксом `<modId>/`. Сохраняйте регистр и опубликованные ID.

**Addressables Groups**

| Поле | Назначение |
|---|---|
| **Address** | Ключ загрузки ассета |
| [Addressable labels](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Labels.html) | Регистрация в игровых каталогах, например `Catalog.Item` |
| [Group](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/Groups.html) | Группа сборки мода: `Mod_<modId>` |

Для загрузки напрямую достаточно **Address**.

<a id="section-2"></a>

## Новый ассет

1. В [Project](https://docs.unity3d.com/6000.0/Documentation/Manual/ProjectView.html) откройте `Assets/Mods/<Name>/Content`.
2. Создайте [ScriptableObject](https://docs.unity3d.com/6000.0/Documentation/Manual/class-ScriptableObject.html) через **Create** из таблицы ниже или **Duplicate** примера.
3. Назовите файл по типу и назначению: `Item Resources Copper.asset`. Задайте новый **Item Id** и остальные поля; переименование файла не меняет ID.
4. В **Window > Asset Management > Addressables > Groups** перенесите ассет в `Mod_<modId>`. Назначьте **Address** и нужные **Addressable labels**.
5. Добавьте в `mod.json → content` запись с тем же адресом. Затем [соберите и установите мод](RU-5.-CreatingAMod#section-3).

<a id="section-3"></a>

## Типы ассетов

| Категория | Тип | Назначение |
|---|---|---|
| Исследование | `MilestoneConfig` | Условия достижения вехи прогрессии |
| Исследование | `MilestoneRecipeUnlockConfig` | Рецепты, открываемые при достижении вехи |
| Исследование | `PelengCatalog` | Данные каталога пеленгатора |
| Исследование | `RecipeFragmentSetConfig` | Связь фрагментов с открываемыми рецептами |
| Исследование | `ResearchRecipeConfig` | Рецепт исследовательского процесса |
| Исследование | `ResearchSampleConfig` | Исследование предмета-образца и связанная веха |
| Исследование | `ResearchSurveyConfig` | Параметры исследовательского обследования |
| Мир | [Persistent prefab](https://docs.unity3d.com/6000.0/Documentation/Manual/CreatingPrefabs.html) | Объект мира со стабильной идентичностью для сохранений |
| Мир | `WeatherDefinition` | Длительность, частота и оформление погодного эпизода |
| Предметы | `ItemConfig` | Параметры ресурса, расходника или экипируемого предмета |
| Предметы | `ItemRecipeConfig` | Ингредиенты, результат и время изготовления предмета |
| Строительство | `BuildRecipeConfig` | Ресурсы и объект для строительства |

**Создание и Addressable labels**

Меню указаны относительно **Project > Create**. Для конфигураций используйте `content.kind = Data`.

| Тип | Create | Addressable labels |
|---|---|---|
| `MilestoneConfig` | Game > Progression ><br>Milestone | `Catalog.Milestone` |
| `MilestoneRecipeUnlockConfig` | Game > Recipes ><br>Milestone Unlock | `Catalog.Recipe.Unlock` |
| `PelengCatalog` | Expedition > Peleng ><br>Catalog | `Catalog.Peleng` |
| `RecipeFragmentSetConfig` | Game > Recipes ><br>Fragment Set | `Catalog.Recipe.FragmentSet` |
| `ResearchRecipeConfig` | Expedition > Recipes ><br>Research Recipe | `Catalog.Recipe.Research` |
| `ResearchSampleConfig` | Expedition > Research ><br>Sample | `Catalog.Research.Sample` |
| `ResearchSurveyConfig` | Expedition > Research ><br>Survey | `Catalog.Research.Sample` |
| [Persistent prefab](https://docs.unity3d.com/6000.0/Documentation/Manual/CreatingPrefabs.html) | Создание prefab из поддерживаемых игровых компонентов | `Persistence.Prefab` |
| `WeatherDefinition` | Game > Environment ><br>Weather | `Catalog.Weather` |
| `ItemConfig` | Expedition > Items ><br>Item Config | `Catalog.Item` |
| `ItemRecipeConfig` | Expedition > Recipes ><br>Item Recipe | `Catalog.Recipe` |
| `BuildRecipeConfig` | Game > Building ><br>Recipe | `Catalog.Recipe`, при необходимости `Catalog.Recipe.Initial` |

Для собственных persistent prefab в SDK пока не хватает игровых компонентов, включая `PersistentObject` и `InteractableItemPickup`.

### Другие конфигурации

| Asset | Назначение | Create |
|---|---|---|
| `CelestialBodyDefinition` | Внешний вид и параметры небесного тела | Create > Environment > Celestial Body |
| `FootstepAudioProfile` | Звуки шагов для поверхности | Create > Audio > Footstep Audio Profile |
| `LayeredAudioClip` | Аудиоклип, составленный из нескольких слоёв | Create > Audio > Layered Audio Clip |
| `ADSRClipGenerator` | Генератор звука с огибающей ADSR | Create > Audio > Generators > ADSR Clip Generator |
| `InteractActionConfig` | Действие взаимодействия | Expedition > Interact ><br>Action |
| `InteractGatherSourceConfig` | Источник добычи | Expedition > Interact ><br>Gather Source |
| `InteractGatherResultConfig` | Результат добычи | Expedition > Interact ><br>Gather Result |
| `InteractPresentationCatalog` | Оформление взаимодействия | Expedition > Interact ><br>Presentation Catalog |
| `AnalyzerZoneConfig` | Параметры зоны исследования анализатором | Create > Expedition > Research > Analyzer Zone |
| `InputPromptCatalog` | Соответствие действий ввода отображаемым подсказкам | Create > Game > UI > Input Prompt Catalog |
| `DialogueConfig` | Реплики и настройки диалога | Дублировать ResearchAndEvents/Content/Dialogue Mineral Research.asset внутри своего пакета |
| `VolumeProfile` | Набор настроек визуальных Volume-эффектов | Создать/дублировать профиль Volume в своём Content |

Эти конфигурации доступны для авторства и загрузки по адресу; автоматическая регистрация зависит от игровой системы.

<a id="section-4"></a>

## Предмет

![Предмет: поля Inspector](images/item-consumable-inspector.png)

Для расходника используйте `Production/Content/Item Consumable Restorative.asset`, для ресурса — `Item Resources Mineral.asset`.

| Поле | Значение |
|---|---|
| **Item Id** | Уникальный ID, например `myteam.survey/item/copper` |
| **Name / Description** | Таблица и ключ [Localized String](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/Scripting.html#localizedstring) с RU/EN переводами |
| **Category** | Категория из [реестра](RU-7.-HierarchicalTag), например `Resources` |
| **Sprite** | [AssetReferenceSprite](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetReferences.html) на иконку |
| **Pickup** | Собственный префаб из мода. Если не указан, используется дефолтный |
| **Shape** | Раскройте: размер и занятые клетки инвентаря |
| **Component Configs** | Раскройте: компоненты из списка ниже; без `null` |
| **Pickup Audio / Use Audio** | Звук подбора и применения; необязательные поля |

Для своей PNG задайте [**Texture Type = Sprite**, **Sprite Mode = Single**](https://docs.unity3d.com/6000.0/Documentation/Manual/texture-type-sprite.html), нажмите **Apply** и включите иконку в мод как `Texture`.

### Компоненты предмета

Формируют назначение и поведение предмета.

**Component Configs** — список [SerializeReference](https://docs.unity3d.com/6000.0/Documentation/ScriptReference/SerializeReference.html) реализаций `ItemFeatureConfig`. Доступны все 17 типов:

| Тип | Назначение |
|---|---|
| `BuildingToolConfig` | Инструмент строительства |
| `DurabilityConfig` | Максимальная прочность |
| `EquipmentConfig` | Prefab и слот экипировки |
| `FlashlightConfig` | Фонарь: расход питания и прочности |
| `FootwearConfig` | Ходьба, бег, прыжок и звуки шагов |
| `SolarBatteryConfig` | Скорость солнечной зарядки |
| `SupplySlotConfig` | Слот сменного источника питания |
| `SupplySourceConfig` | Тип, заряд и ёмкость источника |
| `ToolbarToolConfig` | Prefab инструмента в правой руке |
| `ValueChangeConfig` | Изменение параметра при применении |
| `PelengToolConfig` | Пеленгатор и расход питания |
| `AnalyzerToolConfig` | Размещение анализатора |
| `CameraToolConfig` | Дальность и площадь кадра |
| `RecorderToolConfig` | Дальность и длительность записи |
| `ResearchSampleItemConfig` | Метка исследовательского образца |
| `GatheringToolConfig` | Способы добычи инструментом |
| `ScannerToolConfig` | Действие сканирования и расход питания |

В примере расходника заполнен `ValueChangeConfig`: **Key** = `Health`, **Value** = `15`, **Supply Cost** = `0`. Нажмите **+** в **Component Configs** и выберите тип в списке [TriInspector](https://github.com/codewriter-packages/Tri-Inspector). Дополнительные атрибуты не нужны. **None** очищает компонент.

<a id="section-5"></a>

## Рецепт

![Рецепт: поля Inspector](images/recipe-inspector-overview.png)

1. Создайте **Expedition > Recipes > Item Recipe**.
2. Заполните **Recipe Id**, **Result** и положительный **Result Count**.
3. В **Ingredients** укажите предметы и положительные количества.
4. Задайте **Crafting Station Ids**, например `Crafting/FieldPrinter`, и положительную **Production Duration**.
5. Назначьте `Catalog.Recipe`. Для доступности с начала игры добавьте `Catalog.Recipe.Initial`.

Для открытия по вехе используйте `MilestoneRecipeUnlockConfig`: **Milestone**, **Recipes**, label `Catalog.Recipe.Unlock`. У такого рецепта не должно быть `Catalog.Recipe.Initial`.

<a id="section-6"></a>

## Исследование

1. Создайте предмет `ItemConfig` и веху `MilestoneConfig`.
2. Для ручной вехи оставьте автоматические условия пустыми.
3. Создайте **Research Sample**: назначьте **Source Item**, **Milestone**, положительную **Duration** и локализованное **Description**.
4. При необходимости задайте **Prerequisite**. Назначьте каждому ассету его **Addressable labels** из таблицы.

## Погода

У `WeatherDefinition` задайте **Id**, положительные **Entry / Exit Duration** и диапазон **Hold Duration**. **Weight** и **Cooldown** не должны быть отрицательными.

Назначьте свой [Volume Profile](https://docs.unity3d.com/Packages/com.unity.render-pipelines.universal@17.0/manual/Volumes.html). **Color** обозначает эпизод в редакторе таймлайна. Для простого эпизода оставьте **Effects** и **Timeline** пустыми.

<a id="section-7"></a>

## Локализация

1. В **Window > Asset Management > Localization Tables** создайте [String Table Collection](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/QuickStartGuide.html#7-string-localization-create-a-string-table-collection) с локалями **ru** и **en** в `Content/Localization`.
2. Добавьте [ключи и переводы](https://docs.unity3d.com/Packages/com.unity.localization@1.5/manual/StringTables.html). В полях **Localized String** выберите таблицу и ключ.
3. Включите обе таблицы и **Shared Table Data** в группу мода и `content` как `Data`. Адрес: `<modId>/<путь относительно Content>`.
4. Сохраните автоматически назначенные **Localization labels**. Редакторскую `StringTableCollection.asset` в bundle не включайте.

## Ссылки на ассеты

Материалы, `AudioClip` и `VolumeProfile` по прямым ссылкам внутри мода включаются как [зависимости bundle](https://docs.unity3d.com/Packages/com.unity.addressables@2.11/manual/AssetDependencies.html). Для `AssetReference` нужна запись в каталоге.

`dependencies` в манифесте задаёт версии и порядок загрузки; прямые ссылки на приватные ассеты или соседние моды запрещены.

<a id="section-9"></a>

## Ошибки

| Ошибка | Исправление |
|---|---|
| Ассет не загружается | Проверьте отметку **Addressable**, **Addressable labels**, группу `Mod_<modId>` и совпадение **Address** с `content.address` |
| Повторяется игровой ID | Измените ID у копии ассета |
| `No translation found` | Проверьте ключ, RU/EN таблицы, **Shared Data** и Localization labels |
| Изменения не видны | Переустановите пакет и перезапустите игру |

Если настройки верны, посмотрите ошибки в **Console** редактора или **Player.log** игры.
