# Comet for Windows

[**Download Comet.exe for Windows x64**](https://github.com/smashman65/Comet-Downloads/releases/latest/download/Comet.exe) · [Release notes](https://github.com/smashman65/Comet-Downloads/releases/latest)

Save the EXE somewhere convenient and open it. You can keep using the same file for future releases. No GitHub account is required.

1. Open **Shaders & files → Choose folder**. Select the extracted game folder containing `game_scarlett_master.exe`, `MicrosoftGame.Config`, `shaders.rpf` and the game DLLs together. Comet selects the EXE automatically.
2. Choose **Install** for Vodka. Comet downloads the compatible build and verifies the required libraries from their publishers. Or use **Choose build EXE** if you already have the matching Comet-compatible version.
3. Set graphics and controls, then use **Play**. The first launch may take time to prepare shaders.

Comet includes no game files. Windows 10/11 x64 with .NET Framework 4.8 is recommended. The EXE has no Windows publisher certificate, so Windows may display a warning. Download only from this repository.

### Updates

Comet checks for signed updates each time you open it and every six hours while running. When a newer version is available, click **Download update** in the left sidebar. Once Comet says the update is ready, close it and reopen the same EXE. You can skip a download and get the offer again next time.

Installed versions, settings and saves live under `%LOCALAPPDATA%\CometLauncher`. You can keep playing offline after setup.

After reopening Comet, look for **Update** next to your compatibility build. You can also open the build list to update another installed build. Comet verifies the new package before switching and keeps your saves, controls, graphics settings and cache. Use **Install** in **Shaders & files** for a build you haven't installed yet.

### Moving story saves

**Shaders & files → Import story save** accepts a compatible Vodka story slot. Select the `manifest` file inside its version folder, keeping files `0`, `1` and any `blobs` record beside it. Comet refuses occupied slots. PS5 backups and PS Plus cloud saves cannot be imported directly.

Vodka is an independent project. Each modified build's source, license and notices accompany the matching release. The Comet launcher source is private.
