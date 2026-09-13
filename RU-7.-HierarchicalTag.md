[English](EN-7.-HierarchicalTag)

# Hierarchical Tag

Иерархический тег — имя из нескольких уровней: `Items/Food/Apple` объединяет раздел, группу и конкретное значение. Такая структура помогает выбирать и систематизировать игровые ID.

Принцип описан в [Gameplay Tags от Epic Games](https://dev.epicgames.com/documentation/unreal-engine/using-gameplay-tags-in-unreal-engine). В Unreal уровни разделяются точкой; в примерах Hierarchical String используется `/`. Механика сопоставления родительских тегов Unreal не переносится в Expedition автоматически.

## В игре

Этот подход используется по всему проекту для игровых ID и категорий:

| Система | Поля |
|---|---|
| Предметы | Item Id, Category, Equipment Socket, Supply Id |
| Рецепты | Recipe Id, Crafting Station Ids |
| Прогрессия | Milestone Id, Progression Flags |
| Исследование | Type Id, Peleng Id |
| Мир | Weather Id, Tags, Persistent Prefab Id, Snap Type |
| Взаимодействия | Presentation Id, Blocker Ids |

В редакторе основной игры [Hierarchical String](https://github.com/mitay-walle/com.mitay-walle.hierarchical-string) показывает дерево значений из реестра. В данных сохраняется обычная строка. В SDK дерево выбора отсутствует: значение вводится в строковое поле.

[Реестр ID из основной игры](https://github.com/mitay-walle/Expedition-Mod-SDK/blob/main/Docs/HierarchicalStringRegistry.txt) находится в SDK: `Docs/HierarchicalStringRegistry.txt`. Категории записаны в `[скобках]`, под ними перечислены значения для строковых полей.

## В моде

1. Для нового контента используйте уникальный ID с префиксом мода, например `myteam.survey/item/mineral`.
2. Для ссылки на существующий контент копируйте полный поддерживаемый ID, например `Crafting/FieldPrinter`.
3. Сохраняйте регистр и разделители. Опубликованные ID не меняйте: на них ссылаются другие конфигурации и сохранения.

Иерархия имени сама по себе не задаёт наследование или поиск по префиксу. Addressable labels `Catalog.*` назначаются отдельно — см. [ID и метки](RU-3.-AssetAuthoring#section-1).
