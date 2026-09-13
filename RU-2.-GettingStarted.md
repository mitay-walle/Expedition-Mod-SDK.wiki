[English](EN-2.-GettingStarted)

# Подготовка

Сначала установите Unity, затем откройте проект SDK. На каждом этапе выберите **один из двух альтернативных способов**.

<a id="section-1"></a>

| Ресурс | Ссылка |
| --- | --- |
| Unity Hub | [Скачать с сайта Unity](https://unity.com/download) |
| Нужный Editor | [Unity 6000.7.0a3](https://unity.com/releases/editor/alpha/6000.7.0a3) |
| Editor Windows x64 | [Официальный установщик](https://download.unity3d.com/download_unity/4e1564fc2cca/Windows64EditorInstaller/UnitySetup64-6000.7.0a3.exe) |
| Проект SDK ZIP | [Скачать проект](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-project-1.0.0.zip) |
| Шаблон TGZ | [Скачать Unity template](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-1.0.0.tgz) |

<a id="section-2"></a>

## 1. Установка Unity

Установите [Unity Hub](https://unity.com/download) и активируйте подходящую лицензию. Затем выберите **А или Б**.

### А. Через Hub

1. На странице [Unity 6000.7.0a3](https://unity.com/releases/editor/alpha/6000.7.0a3) нажмите **Install** и разрешите открыть Hub.
2. Установите Editor с поддержкой целевой платформы **Windows x64**.

### Б. Отдельный установщик

1. Скачайте и запустите [официальный установщик Windows x64](https://download.unity3d.com/download_unity/4e1564fc2cca/Windows64EditorInstaller/UnitySetup64-6000.7.0a3.exe).
2. В Hub выберите **Installs > Locate** и укажите установленный Editor.

[Unity: управление установками Editor](https://docs.unity.com/en-us/hub/install-editors). Выбирайте версию проекта, а не Latest Alpha.

<a id="section-3"></a>

## 2. Открытие проекта

Выберите **А или Б**: архивы содержат один и тот же проект.

### А. Проект ZIP

1. Скачайте и распакуйте [проект SDK ZIP](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-project-1.0.0.zip) целиком в новую папку, например `D:/UnityProjects/MyModSDK`
2. В Hub: **Projects > Add > Add project from disk** → выберите эту папку
3. Выберите Editor **6000.7.0a3** и откройте проект
4. Дождитесь загрузки пакетов и компиляции

[Unity: окно Projects и управление проектами](https://docs.unity.com/en-us/hub/projects).

<a id="section-4"></a>

### Б. Шаблон TGZ

Выполните эти шаги **вместо варианта А**. После открытия проекта переходите к разделу [Первый мод](#section-6).

1. Скачайте и распакуйте [шаблон TGZ](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-1.0.0.tgz), затем вложенный `.tar`, если архиватор показывает его отдельно.
2. Скопируйте содержимое `package/ProjectData~` в новую папку проекта.
3. Добавьте папку в Hub и явно выберите Editor из поля `unity` в `package/package.json`.

Нативный упаковщик не включает ProjectVersion.txt. ZIP выше содержит тот же проект и исходный ProjectVersion.txt для распознавания версии в Hub.

<a id="section-5"></a>

## Совместимость

| Компонент | Источник версии |
|---|---|
| Editor | ProjectSettings/ProjectVersion.txt; для этого релиза **6000.7.0a3** |
| URP / Addressables | Packages/manifest.json и packages-lock.json из архива; не обновляйте отдельно от игры |
| Mod API | Исходники Expedition.ModApi в SDK |
| Платформа bundles | Windows x64 |

<a id="section-6"></a>

## Первый мод

1. Откройте **Tutorials > Show Tutorials Window > Expedition Mod SDK** и выберите язык.
2. Откройте **Expedition > Mod SDK > Mod Workspace**.

![Mod Workspace: выбор мода, сборка и установка](images/workspace.png)

Дальше: [создать asset](RU-3.-AssetAuthoring) или [собрать и установить пример](RU-4.-CreatingAMod).
