# Comet for Windows

[**Download Comet.exe for Windows x64**](https://github.com/smashman65/Comet-Downloads/releases/latest/download/Comet.exe) · [Release notes](https://github.com/smashman65/Comet-Downloads/releases/latest)

Save the EXE somewhere convenient and open it. You can keep using the same file for future releases. No GitHub account is required.

1. Stay online while Comet installs the included **Tequila v0.7.1** and downloads verified graphics and audio libraries. Tequila classic for NVIDIA RTX is selected on a fresh install. To retry setup or install Vodka v0.9.0, choose the build under **Shaders & files** and click **Install**.
2. Open **Shaders & files → Choose folder**. Select the extracted game folder containing `game_scarlett_master.exe`, `MicrosoftGame.Config`, `shaders.rpf` and the game DLLs together. Comet selects the EXE automatically.
3. Set graphics and controls, then use **Play**. Comet automatically prepares shaders and prioritizes common graphics pipelines. First setup can take several minutes. Keep the cache for future launches. New areas may still stutter.

Comet includes no game files. Windows 10/11 x64 with .NET Framework 4.8 is recommended. The EXE has no Windows publisher certificate, so Windows may display a warning. Download only from this repository.

### Updates

**Comet v1.0.8 adds FasterMP support to Tequila.** After updating Comet, click **Update** next to Tequila even if it already shows v0.7.1. Keep your shader cache. The first launch checks it again.

Comet checks for signed updates each time you open it and every six hours while running. When a newer version is available, click **Download update** in the left sidebar. Once Comet says the update is ready, close it and reopen the same EXE. You can skip a download and get the offer again next time.

Installed versions, settings and saves live under `%LOCALAPPDATA%\CometLauncher`. You can keep playing offline after setup.

After reopening Comet, look for **Update** next to your compatibility build. You can also open the build list to update another installed build. Comet verifies the new package before switching and keeps your saves, controls, graphics settings and cache. Use **Install** in **Shaders & files** for a build you haven't installed yet.

### Multiplayer on Tequila and Vodka

If you already installed FasterMP through Comet, choose **Multiplayer → Play GTA VI**. The default FasterMP keys are **F8** for the server browser and **F9** for the console.

GitHub currently blocks new FasterMP downloads (HTTP 451). If you have the original FasterMP p11.202 archive, choose **Multiplayer → Install from ZIP** and select `sixm-mod-p11.zip`. Comet checks the archive before installing it. Story Mode works without the mod.

**Story Mode** is the default. Comet remembers the mode separately for each build. Tequila and Vodka share the same FasterMP installation and multiplayer progress under `profiles\fastermp\data`. Both modes use your Comet keybinds. The **Story saves** page always points to story progress.

### Moving story saves

To bring PS5 progress into Comet, close the game and open **Story saves**. Note the empty manual slot shown there.

1. Click **Install Save Garage** or **Open Save Garage**. This optional app comes from [NotHGM’s official release](https://github.com/NotHGM/save-garage/releases). Select your PS5 story in Save Garage or open your GarlicSaves file there.
2. Under **Where you’ll play it**, choose **PC port (Xbox build)** → **Only its slot folder**. Select the empty manual slot Comet suggested and click **Download the folder**.
3. Return to **Story saves**. Click **Review latest export** or **Choose ZIP**, check the mission and slot, then confirm. Use **Load Game** in story mode to continue.

Comet adds one save without replacing or renumbering existing slots. It also accepts a Save Garage Xbox data/header ZIP. Console transfers and sign-in stay in Save Garage. Raw PS5 backups and PS Plus cloud saves cannot be imported directly.

For a Vodka slot, open **Shaders & files → Import story save**. Select `manifest` inside its version folder, keeping files `0`, `1` and any `blobs` record beside it.

Tequila and Vodka are independent projects. Each modified build's source, license and notices accompany the matching release. The Comet launcher source is private.
