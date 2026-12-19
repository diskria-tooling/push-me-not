# Push Me Not

A tiny JetBrains IDE plugin that hides the **Commit and Push...** button and disables the `Ctrl+Alt+K` / `Cmd+Alt+K`
shortcut, leaving only a safe **Commit** button.

> Fork of `@pflingstring/push_me_not`. The original plugin stopped working on **2026.3.2** (likely since **2026.3**), so
> I updated it to work on current IDEs. I'm not publishing this to the JetBrains Marketplace — grab the build from
> **Releases**.

|              Before               |              After              |
|:---------------------------------:|:-------------------------------:|
| ![Before](screenshots/before.png) | ![After](screenshots/after.png) |

## Installation

1. Download `push_me_not-*.zip` from **Releases**.
2. Open **Settings** (`Ctrl+Alt+S` / `Cmd+,`) → **Plugins** → ⚙️ → **Install Plugin from Disk...**.
3. Select the downloaded `.zip` file and reopen your project (or restart the IDE).

### Build from Source

```bash
./gradlew buildPlugin
```

## Credits

Original plugin by `@pflingstring`.
