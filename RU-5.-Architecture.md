[English](EN-5.-Architecture)

# Архитектура

Каждый мод — отдельная папка `Assets/Mods/<Name>` с `mod.json` и `Content`. `ModBuildCommand` собирает её в **Content Directory** с собственным каталогом. Адреса используют схему `expedition-mod://<modId>/…`.

Игра и SDK используют одинаковые версии Editor, Addressables, URP и публичного API. `Expedition.ModApi` содержит общие исходники конфигураций; игровые сервисы остаются в игре.

При запуске `ModCatalogLoader` проверяет пакеты из `persistentDataPath/Mods` и подключает их каталоги. Игровые системы находят контент по **Addressable labels** среди всех подключённых каталогов. Это локальная загрузка; изменение набора модов требует перезапуска.

[Content Directories](https://docs.unity3d.com/6000.6/Documentation/Manual/content-directories-introduction.html) остаются подключёнными до завершения Addressables. Владельцы ассетов освобождают свои handles после использования.
