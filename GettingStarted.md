[Русский](GettingStarted) · [English](GettingStarted-EN)

[Скачать и открыть SDK](GettingStarted) | [Создание ассетов](AssetAuthoring) | [Сборка и установка](CreatingAMod) | [Архитектура](Architecture) | [Unity Manual и источники](References)

---

# Скачать и открыть SDK

**На этой странице**

[Скачать](#section-1) · [Установить Unity](#section-2) · [Открыть проект из ZIP](#section-3) · [Если скачан TGZ](#section-4) · [Совместимость с игрой](#section-5) · [Первый мод](#section-6)

> **Начните здесь:** Unity → проект из архива → Unity Hub → туториал.

<a id="section-1"></a>

## Скачать

| Что | Ссылка | Когда выбирать |
|---|---|---|
| Unity Hub | [Скачать с сайта Unity](https://unity.com/download) | Если Hub не установлен |
| Нужный Editor | [Unity 6000.7.0a3](https://unity.com/releases/editor/alpha/6000.7.0a3) | Нажмите Install для установки через Hub |
| Editor Windows x64 | [Официальный установщик](https://download.unity3d.com/download_unity/4e1564fc2cca/Windows64EditorInstaller/UnitySetup64-6000.7.0a3.exe) | Если установка через Hub не открывается |
| Проект SDK ZIP | [Скачать проект](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-project-1.0.0.zip) | **Обычный способ:** распаковать и добавить в Hub |
| Шаблон TGZ | [Скачать Unity template](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-1.0.0.tgz) | Нативный архив шаблона |

Репозиторий приватный: для скачивания войдите в GitHub под аккаунтом с доступом.

<a id="section-2"></a>

## Установить Unity

| Шаг | Действие | Проверка |
|---|---|---|
| 1 | Установите Hub, войдите в Unity ID и активируйте подходящую лицензию | Hub готов открывать проекты |
| 2 | На странице нужной версии нажмите **Install**, разрешите открыть Hub | В Installs появилась **6000.7.0a3** |
| 3 | Установите поддержку целевой платформы **Windows x64** | Доступна сборка модов для Windows |
| 4 | Если Editor установлен отдельно: **Installs > Locate** | Hub видит установленный Editor |

[Unity: управление установками Editor](https://docs.unity.com/en-us/hub/install-editors). Выбирайте версию проекта, а не Latest Alpha.

<a id="section-3"></a>

## Открыть проект из ZIP

| Шаг | Действие | Проверка |
|---|---|---|
| 1 | Распакуйте **проект SDK ZIP** целиком в новую папку, например `D:/UnityProjects/MyModSDK` | В корне находятся Assets, Packages, ProjectSettings |
| 2 | В Hub: **Projects > Add > Add project from disk** → выберите эту папку | Проект появился в списке |
| 3 | Выберите Editor **6000.7.0a3** и откройте проект | Начался импорт |
| 4 | Дождитесь загрузки пакетов и компиляции | В Console нет ошибок компиляции |
| 5 | **Tutorials > Show Tutorials Window > Expedition Mod SDK** | Выбор **Русский / English** |
| 6 | **Expedition > Mod SDK > Mod Workspace** | Доступны четыре примера модов |

[Unity: окно Projects и управление проектами](https://docs.unity.com/en-us/hub/projects).

<a id="section-4"></a>

## Если скачан TGZ

<details>
<summary><strong>Развёртывание нативного шаблона</strong></summary>

| Шаг | Действие |
|---|---|
| 1 | Распакуйте `.tgz`, затем вложенный `.tar`, если архиватор показывает его отдельно. |
| 2 | Скопируйте содержимое `package/ProjectData~` в новую папку проекта. |
| 3 | Добавьте папку в Hub и явно выберите Editor из поля `unity` в `package/package.json`. |

Нативный упаковщик не включает ProjectVersion.txt. ZIP выше содержит тот же проект и исходный ProjectVersion.txt для распознавания версии в Hub.

</details>

<a id="section-5"></a>

## Совместимость с игрой

| Компонент | Источник версии |
|---|---|
| Editor | ProjectSettings/ProjectVersion.txt; для этого релиза **6000.7.0a3** |
| URP / Addressables | Packages/manifest.json и packages-lock.json из архива; не обновляйте отдельно от игры |
| Mod API | Исходники Expedition.ModApi в SDK |
| Платформа bundles | Windows x64 |

<a id="section-6"></a>

## Первый мод

![Mod Workspace: выбор мода, сборка и установка](images/workspace.png)

В обводке: **Mod**, **Validate / Build**, **папка Mods игры**, **Install selected**. Дальше: [создать asset](AssetAuthoring) или [собрать и установить пример](CreatingAMod).

---

| ← Назад | Оглавление | Далее → |
|---|---|---|
| [Home](Home) | [Home](Home) | [Создание ассетов](AssetAuthoring) |
