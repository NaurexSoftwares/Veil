# Veil
Copyright (c) 2026 NaurexSoftwares

<p align="center">
  <img src="https://github.com/NaurexSoftwares/naurexsoftwares/blob/NaurexSoftwares-wb/wsf20395/softwares/Veil/icon.png?raw=true" alt="Veil Icon" width="128" />
</p>

**Veil** is a Windows desktop manager developed by **Naurex Softwares**. It provides a clean and efficient way to manage multiple desktop environments by toggling file visibility rather than moving data, ensuring a lightweight and secure experience.

## Overview

Unlike traditional workspace managers that rely on heavy virtualization or moving files between folders, Veil uses native Windows file attributes to mask and unmask your desktop items. This creates the illusion of multiple, isolated workspaces (e.g., Work, Gaming, Personal) while keeping all your data exactly where it belongs on your disk.

## Key Features

- **Dynamic Workspace Creation:** Add, remove, and switch between custom environments instantly.
- **Dual-Path Management:** Simultaneously manages both User and Public desktop directories to ensure a completely clean screen.
- **Real-Time Synchronization:** Equipped with a `FileSystemWatcher` that tracks new, renamed, or deleted files automatically.
- **Integrated File Manager:** A side-by-side panel allows you to move specific files between workspaces efficiently.
- **Modern UI/UX:** A borderless, minimalist interface built with custom WPF controls, including a custom-styled ComboBox and an overlay-based safety dialog.
- **Safe & Secure:** No files are ever deleted or moved. Veil only modifies the `Hidden` attribute, providing a non-destructive workflow.
- **Customization:** Full support for Dark and Light modes, and multi-language support (English and Portuguese BR).

## Technology Stack

- **Language:** VB.NET
- **Framework:** WPF (.NET Framework)
- **APIs:** Native Windows Shell API (`shell32.dll`) for instant desktop refreshing.
- **UI Architecture:** Borderless Windowing with `WindowChrome` integration for seamless maximizing that respects the Windows Taskbar.

## Installation & Usage

1. **Prerequisites:** Ensure you have the .NET Framework installed.
2. **Execution:** For full functionality, especially when managing Public Desktop shortcuts, it is recommended to run the application with Administrative Privileges.
3. **Setup:** On the first launch, your current desktop items will be assigned to the "Default" workspace. You can then create new workspaces and start organizing your files.

## Safety & Failsafe

If you ever need to restore visibility to all files without using the software, simply enable "Hidden Items" in Windows File Explorer or use the built-in transfer feature when removing a workspace within the application.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---
Developed by **Naurex Softwares**
