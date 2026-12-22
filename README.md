# Comet for Windows

[**Download Comet.exe for Windows x64**](https://github.com/smashman65/Comet-Downloads/releases/latest/download/Comet.exe) · [Release notes](https://github.com/smashman65/Comet-Downloads/releases/latest)

Save the EXE somewhere convenient and open it. You can keep using the same file for future releases. No GitHub account is required.

1. Open **Shaders & files → Choose folder**. Select the extracted game folder containing `game_scarlett_master.exe`, `MicrosoftGame.Config`, `shaders.rpf` and the game DLLs together. Comet selects the EXE automatically.
2. Choose **Install** for Vodka. Comet downloads the compatible build and verifies the required libraries from their publishers. Or use **Choose build EXE** if you already have the matching Comet-compatible version.
3. Set graphics and controls, then use **Play**. The first launch may take time to prepare shaders.

Comet includes no game files. Windows 10/11 x64 with .NET Framework 4.8 is recommended. The EXE has no Windows publisher certificate, so Windows may display a warning. Download only from this repository.

### Updates

**Comet v1.0.5 includes Vodka v0.9.0 stable.** If you have the preview, update Comet first, reopen it, then click **Update** next to Vodka. Keep your existing shader cache.

Comet checks for signed updates each time you open it and every six hours while running. When a newer version is available, click **Download update** in the left sidebar. Once Comet says the update is ready, close it and reopen the same EXE. You can skip a download and get the offer again next time.

Installed versions, settings and saves live under `%LOCALAPPDATA%\CometLauncher`. You can keep playing offline after setup.

After reopening Comet, look for **Update** next to your compatibility build. You can also open the build list to update another installed build. Comet verifies the new package before switching and keeps your saves, controls, graphics settings and cache. Use **Install** in **Shaders & files** for a build you haven't installed yet.

### Multiplayer on Vodka

GitHub currently blocks new FasterMP downloads (HTTP 451). You can update Vodka and play **Story Mode** without FasterMP. Comet keeps existing mod files and saves. Online play with this release has not been verified.

**Story Mode** is the default. Both modes use the same Comet keybinds. Multiplayer stores its own progress under `profiles\fastermp\data`. The **Story saves** page always points to story progress.

### Moving story saves

To bring PS5 progress into Comet, close the game and open **Story saves**. Note the empty manual slot shown there.

1. Click **Install Save Garage** or **Open Save Garage**. This optional app comes from [NotHGM’s official release](https://github.com/NotHGM/save-garage/releases). Select your PS5 story in Save Garage or open your GarlicSaves file there.
2. Under **Where you’ll play it**, choose **PC port (Xbox build)** → **Only its slot folder**. Select the empty manual slot Comet suggested and click **Download the folder**.
3. Return to **Story saves**. Click **Review latest export** or **Choose ZIP**, check the mission and slot, then confirm. Use **Load Game** in story mode to continue.

Comet adds one save without replacing or renumbering existing slots. It also accepts a Save Garage Xbox data/header ZIP. Console transfers and sign-in stay in Save Garage. Raw PS5 backups and PS Plus cloud saves cannot be imported directly.

For a Vodka slot, open **Shaders & files → Import story save**. Select `manifest` inside its version folder, keeping files `0`, `1` and any `blobs` record beside it.

Vodka is an independent project. Each modified build's source, license and notices accompany the matching release. The Comet launcher source is private.
