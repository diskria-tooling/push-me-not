# Push Me Not (Modernized Fork)

A lightweight JetBrains IDEs plugin that removes the **`Commit and Push...`** action and split-button arrow, leaving
only a clean, safe **`Commit`** button.

Prevents accidental pushes of unfinished work or WIP commits to remote repositories. Also disables the dangerous
`Ctrl+Alt+K` / `Cmd+Alt+K` shortcut.

> **Fork note:** This is an updated and modernized fork
> of [@pflingstring/push_me_not](https://github.com/pflingstring/push_me_not).

---

*## Before & After

|                                                     Before                                                      |                                                     After                                                      |
|:---------------------------------------------------------------------------------------------------------------:|:--------------------------------------------------------------------------------------------------------------:|
| ![Before](https://user-images.githubusercontent.com/6469268/104857766-00f55800-591b-11eb-9d64-f3c3faa6b376.png) | ![After](https://user-images.githubusercontent.com/6469268/104857816-5cbfe100-591b-11eb-98b5-06f5bb54959f.png) |*

---

## Why this fork?

The original plugin was released in 2021 and was hard-locked to IDEA 2020.3 (`until-build="203.*"`), preventing it from
being installed on modern IDE versions.

### What changed:

- **Modern IDE Compatibility:** Lifted the version ceiling (`until-build`). Works on modern JetBrains IDEs (2024.x,
  2025.x, 2026.x and beyond) in both New UI and Classic UI.
- **Dynamic Action Overrides:** Switched to dynamic action overriding (`overrides="true"`), enabling clean loading
  without forced IDE restarts.
- **Modern Toolchain:** Ported from the deprecated 1.x Gradle plugin to the
  latest [IntelliJ Platform Gradle Plugin 2.x](https://github.com/JetBrains/intellij-platform-gradle-plugin) with full
  Gradle 9+ and Configuration Cache support.
- **Cleaned Build:** Removed obsolete dependencies, unused Kotlin runtimes, and hardcoded local filesystem paths present
  in the original build script.

---

## Installation

### Option 1: Download from Releases (Recommended)

1. Download the latest `push_me_not-*.zip` from the [
   **Releases**](https://github.com/diskria/push-me-not/releases/latest) page.
2. In your IDE, open **Settings** (`Ctrl+Alt+S` / `Cmd+,`) → **Plugins**.
3. Click the gear icon ⚙️ at the top right → **Install Plugin from Disk...**.
4. Choose the downloaded `.zip` file. The split-button will be hidden after restart.

---

### Option 2: Build from Source

    ./gradlew buildPlugin

The resulting package will be generated at:

    build/distributions/push_me_not-*.zip

Install it via **Install Plugin from Disk...** as described above.

---

## Credits

- Original idea and implementation by [@pflingstring](https://github.com/pflingstring)
  ([push_me_not](https://github.com/pflingstring/push_me_not)).
