[Русский](RU-2.-GettingStarted)

# Preparation

Install Unity, then open the SDK project. At each stage, choose **one of the two alternative methods**.

<a id="section-1"></a>

| Resource | Link |
| --- | --- |
| Unity Hub | [Download from Unity](https://unity.com/download) |
| Required Editor | [Unity 6000.7.0a3](https://unity.com/releases/editor/alpha/6000.7.0a3) |
| Windows x64 Editor | [Official installer](https://download.unity3d.com/download_unity/4e1564fc2cca/Windows64EditorInstaller/UnitySetup64-6000.7.0a3.exe) |
| SDK project ZIP | [Download project](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-project-1.0.0.zip) |
| Template TGZ | [Download Unity template](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-1.0.0.tgz) |

<a id="section-2"></a>

## 1. Install Unity

Install [Unity Hub](https://unity.com/download) and activate an appropriate license. Then choose **A or B**.

### A. Unity Hub

1. Click **Install** on the [Unity 6000.7.0a3](https://unity.com/releases/editor/alpha/6000.7.0a3) release page and allow Hub to open.
2. Install the Editor with support for the **Windows x64** target.

### B. Standalone installer

1. Download and run the [official Windows x64 installer](https://download.unity3d.com/download_unity/4e1564fc2cca/Windows64EditorInstaller/UnitySetup64-6000.7.0a3.exe).
2. In Hub, choose **Installs > Locate** and select the installed Editor.

[Unity: manage Editor installations](https://docs.unity.com/en-us/hub/install-editors). Use the project's version, not Latest Alpha.

<a id="section-3"></a>

## 2. Open the project

Choose **A or B**: both archives contain the same project.

### A. Project ZIP

1. Download and extract the entire [SDK project ZIP](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-project-1.0.0.zip) into a new folder, e.g. `D:/UnityProjects/MyModSDK`
2. In Hub: **Projects > Add > Add project from disk** → select that folder
3. Select Editor **6000.7.0a3** and open
4. Wait for package downloads and compilation

[Unity: Projects window and project management](https://docs.unity.com/en-us/hub/projects).

<a id="section-4"></a>

### B. Template through Hub

This is an alternative to the project ZIP. Requires **Unity Hub 3.18 or later**.

1. Download the [TGZ template](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-1.0.0.tgz) without extracting it.
2. Open **Unity Hub > Settings > Templates**. Set **Templates location** to a folder of your choice.
3. Copy the `.tgz` into that directory. **Expedition Mod SDK** will appear in **Templates**.
4. Open **Projects > New project**, select Editor **6000.7.0a3** and the **Expedition Mod SDK** template.
5. Set **Project name** and **Location**, then select **Create project**.
6. Wait for the Editor to open, packages to download and compilation to finish.

![Unity Hub: Settings > Templates, Templates location folder](images/hub-templates.png)

Unity: [adding templates in Hub 3.18](https://discussions.unity.com/t/now-available-unity-hub-3-18-0/1719096), [creating a project from a template](https://docs.unity.com/en-us/hub/project-create).

<a id="section-5"></a>

## Versions

| Component | Version source |
|---|---|
| Editor | ProjectSettings/ProjectVersion.txt; **6000.7.0a3** for this release |
| URP / Addressables | Included Packages/manifest.json and packages-lock.json; do not upgrade independently of the game |
| Mod API | Expedition.ModApi sources in the SDK |
| Bundle platform | Windows x64 |

<a id="section-6"></a>

## First mod

1. Open **Tutorials > Show Tutorials Window > Expedition Mod SDK** and select a language.
2. Open **Expedition > Mod SDK > Mod Workspace**.

![Mod Workspace: selection, build and installation](images/workspace.png)

Continue with [asset authoring](EN-3.-AssetAuthoring) or [building and installing a sample](EN-4.-CreatingAMod).
