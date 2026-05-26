# Android APK GitHub Actions

This guide provides a comprehensive walkthrough for modifying and repackaging the OTClient Android APK to include custom assets, scripts, or configurations.

## Table of Contents

- [1. Prerequisites](#1-prerequisites)
- [2. Obtaining the Base APK via GitHub Actions](#2-obtaining-the-base-apk-via-github-actions)
- [3. APK Editor Studio](#3-apk-editor-studio)
- [4. Extracting and Modifying data.zip](#4-extracting-and-modifying-datazip)
- [5. Repackaging the Data](#5-repackaging-the-data)
- [6. Replace data.zip](#6-replace-datazip)
- [7. Compiling in APK Editor Studio](#7-compiling-in-apk-editor-studio)
- [8. Installation and Testing](#8-installation-and-testing)
- [9. Credits](#9-credits)

---

## 1. Prerequisites
<a id="1-prerequisites"></a>

Before beginning the process, ensure you have the following requirements ready:

*   **Android Device:** An Android-based smartphone
*   **GitHub Account:** Necessary to access and download the automated builds.
*   **APK Editor Studio (v1.7.2):** [Download via Google Drive](https://drive.google.com/file/d/1y78YBh3xTJsihOlNscZTbF6DQcSzPf3U/view?usp=sharing)

---

## 2. Obtaining the Base APK via GitHub Actions
<a id="2-obtaining-the-base-apk-via-github-actions"></a>

The latest versions of the APK are automatically compiled through GitHub workflows.

1.  Navigate to the [OTClient Actions](https://github.com/opentibiabr/otclient/actions) repository page.
2.  Select the **"CI"** workflow from the sidebar.
3.  Filter the results by the `main` branch and select the most recent successful commit.
    <img width="1244" height="619" alt="image" src="https://github.com/user-attachments/assets/16c9436e-01db-4159-86b4-0bcbbb356942" />

4.  Scroll to the **Artifacts** section at the bottom of the page and download the APK package. 

<img width="1270" height="619" alt="image" src="https://github.com/user-attachments/assets/18e6911a-1563-4042-a9ec-2823c9adcf61" />

---

## 3. APK Editor Studio
<a id="3-apk-editor-studio"></a>

1.  Launch **APK Editor Studio**.
2.  Click the **Folder Icon** (Select APK) to load your downloaded file.
4.  In the central menu, click the **Open Contents** button. This will unpack the APK into a temporary directory within your `AppData` folder for editing.
    <img width="1155" height="706" alt="Select APK" src="https://github.com/user-attachments/assets/cd0ef8d1-6e4a-4dfe-b18f-70531a5c328c" />
    <img width="1155" height="706" alt="Open Contents" src="https://github.com/user-attachments/assets/d47254cf-635a-4adb-a5d8-27c0dd3039c8" />

---

## 4. Extracting and Modifying data.zip
<a id="4-extracting-and-modifying-datazip"></a>

The client's logic and visual assets are stored within the `data.zip` file.

1.  Navigate to the `assets` folder within the unpacked project.
2.  Locate `data.zip`. **Note:** You must extract this file to a separate directory  to perform edits.
    <img width="987" height="456" alt="Assets Directory" src="https://github.com/user-attachments/assets/31b73775-bba3-4a46-b9aa-0db03f8c2d95" />
3.  Inside your extraction folder, you can modify UI components, update Lua scripts, or add asset or `.spr` and `.dat`.

> [!WARNING]
> **Lua 5.2 Compatibility:** Ensure your scripts do not use `::goto::` or `continue` keywords, as they are not supported in this version. Additionally, remember that Lua is strictly **case-sensitive.**

---

## 5. Repackaging the Data
<a id="5-repackaging-the-data"></a>

Once your modifications are complete, you must rebuild the internal archive.

1.  Select all files and folders within your modified workspace.
2.  Compress them using the native Windows tool (**Right-click -> Compress to ZIP file**).
3.  **Important:** The resulting archive must be named exactly `data.zip`.
    <img width="492" height="402" alt="Compression Process" src="https://github.com/user-attachments/assets/1249a276-5274-4386-bf22-8a051cc192f9" />

---

## 6. Replace data.zip
<a id="6-replace-datazip"></a>

1.  Replace the original `data.zip` file in the `assets` folder of your APK Editor Studio project with your newly created version.
    <img width="1134" height="579" alt="File Replacement" src="https://github.com/user-attachments/assets/7f0a1879-56e7-4113-83dd-6d2ebe82bdf3" />

---

## 7. Compiling in APK Editor Studio
<a id="7-compiling-in-apk-editor-studio"></a>

1.  Return to the **APK Editor Studio** interface.
2.  Select **Save APK** from the central menu. The software will recompile and sign the modified APK.
    <img width="1103" height="686" alt="Save APK" src="https://github.com/user-attachments/assets/61646249-09eb-416e-b6d3-6f14022b1eef" />

---

## 8. Installation and Testing
<a id="8-installation-and-testing"></a>

1.  Transfer the newly generated APK to your Android device.
2.  Install the application and launch it to verify that your changes have been applied correctly.

[View Installation Walkthrough](https://github.com/user-attachments/assets/7ca11b58-d68d-42d9-8fd4-ae095ca414d3)

---

## 9. Credits
<a id="9-credits"></a>

[@kokekanon](https://github.com/kokekanon)