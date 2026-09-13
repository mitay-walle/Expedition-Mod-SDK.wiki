[Русский](GettingStarted) · [English](GettingStarted-EN)

[Download and open SDK](GettingStarted-EN) | [Asset authoring](AssetAuthoring-EN) | [Build and install](CreatingAMod-EN) | [Architecture](Architecture-EN) | [Unity Manual and references](References-EN)

---

# Download and open the SDK

**On this page**

[Downloads](#section-1) · [Install Unity](#section-2) · [Open the project ZIP](#section-3) · [Using the TGZ](#section-4) · [Match the game](#section-5) · [First mod](#section-6)

> **Start here:** Unity → project archive → Unity Hub → tutorial.

<a id="section-1"></a>

## Downloads

| Download | Link | Use |
|---|---|---|
| Unity Hub | [Download from Unity](https://unity.com/download) | Install Hub if needed |
| Required Editor | [Unity 6000.7.0a3](https://unity.com/releases/editor/alpha/6000.7.0a3) | Click Install to open Hub |
| Windows x64 Editor | [Official installer](https://download.unity3d.com/download_unity/4e1564fc2cca/Windows64EditorInstaller/UnitySetup64-6000.7.0a3.exe) | If Hub installation does not open |
| SDK project ZIP | [Download project](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-project-1.0.0.zip) | **Standard option:** extract and add to Hub |
| Template TGZ | [Download Unity template](https://github.com/mitay-walle/Expedition-Mod-SDK/releases/download/sdk-v1.0.0/expedition-mod-sdk-1.0.0.tgz) | Native template archive |

The repository is private. Sign in to GitHub with an account that has access before downloading.

<a id="section-2"></a>

## Install Unity

| Step | Action | Check |
|---|---|---|
| 1 | Install Hub, sign in with Unity ID and activate an appropriate license | Hub can open projects |
| 2 | Click **Install** on the required version's page and allow Hub to open | **6000.7.0a3** appears in Installs |
| 3 | Install support for the **Windows x64** target | Windows mod builds are available |
| 4 | For a separately installed Editor: **Installs > Locate** | Hub recognizes the installation |

[Unity: manage Editor installations](https://docs.unity.com/en-us/hub/install-editors). Use the project's version, not Latest Alpha.

<a id="section-3"></a>

## Open the project ZIP

| Step | Action | Check |
|---|---|---|
| 1 | Extract the entire **SDK project ZIP** into a new folder, e.g. `D:/UnityProjects/MyModSDK` | Assets, Packages and ProjectSettings are at the root |
| 2 | In Hub: **Projects > Add > Add project from disk** → select that folder | Project appears in the list |
| 3 | Select Editor **6000.7.0a3** and open | Import starts |
| 4 | Wait for package downloads and compilation | Console has no compilation errors |
| 5 | **Tutorials > Show Tutorials Window > Expedition Mod SDK** | Choose **Русский / English** |
| 6 | **Expedition > Mod SDK > Mod Workspace** | Four sample mods are available |

[Unity: Projects window and project management](https://docs.unity.com/en-us/hub/projects).

<a id="section-4"></a>

## Using the TGZ

<details>
<summary><strong>Extract the native template</strong></summary>

| Step | Action |
|---|---|
| 1 | Extract `.tgz`, then the nested `.tar` if your archive application shows it separately. |
| 2 | Copy the contents of `package/ProjectData~` into a new project folder. |
| 3 | Add it to Hub and explicitly select the Editor version from `unity` in `package/package.json`. |

The native packer omits ProjectVersion.txt. The ZIP above contains the same project plus the original ProjectVersion.txt for version detection in Hub.

</details>

<a id="section-5"></a>

## Match the game

| Component | Version source |
|---|---|
| Editor | ProjectSettings/ProjectVersion.txt; **6000.7.0a3** for this release |
| URP / Addressables | Included Packages/manifest.json and packages-lock.json; do not upgrade independently of the game |
| Mod API | Expedition.ModApi sources in the SDK |
| Bundle platform | Windows x64 |

<a id="section-6"></a>

## First mod

![Mod Workspace: selection, build and installation](images/workspace.png)

Outlined: **Mod**, **Validate / Build**, **game Mods folder**, **Install selected**. Continue with [asset authoring](AssetAuthoring-EN) or [building and installing a sample](CreatingAMod-EN).

---

| ← Previous | Contents | Next → |
|---|---|---|
| [Home](Home) | [Home](Home) | [Asset authoring](AssetAuthoring-EN) |
