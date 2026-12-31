# Comet for Windows

[**Download Comet.exe for Windows x64**](https://github.com/smashman65/Comet-Downloads/releases/latest/download/Comet.exe) · [Release notes](https://github.com/smashman65/Comet-Downloads/releases/latest)

Save the EXE somewhere convenient and open it. You can keep using the same file for future releases. No GitHub account is required.

1. Stay online while Comet installs the included **Tequila v1.0.0** and downloads verified graphics and audio libraries. Tequila Classic is selected on a fresh install. NVIDIA RTX is recommended. To retry setup or install Vodka v0.9.0, choose the build under **Shaders & files** and click **Install**.
2. Open **Shaders & files → Choose folder**. Select the extracted game folder containing `game_scarlett_master.exe`, `MicrosoftGame.Config`, `shaders.rpf` and the game DLLs together. Comet selects the EXE automatically.
3. Set graphics and controls, then use **Play**. Comet automatically prepares shaders and prioritizes common graphics pipelines. First setup can take several minutes. Keep the cache for future launches. New areas may still stutter.

Comet includes no game files. Windows 10/11 x64 with .NET Framework 4.8 is recommended. The EXE has no Windows publisher certificate, so Windows may display a warning. Download only from this repository.

### Updates

**Comet v1.0.11 includes Tequila v1.0.0 Classic.** Update Comet, reopen it, then click **Update** next to **Tequila**. Keep your shader cache. The first launch after upgrading from v0.8.0 can take 10 minutes or more while shaders are translated again. Later launches skip this step if the preparation is still current. Aircraft prompts now follow your Comet flight controls.

For **8 GB graphics cards**, Classic automatically lowers its texture streaming target. Start with **Xbox Series S**, **1920 × 1080**, **30 FPS** and **Frame generation Off**. On NVIDIA RTX, try **DLSS Balanced**. Actual performance depends on your PC.

If the game slows down or crashes, click **Open logs** and share **Tequila-latest.txt**. If you launched again, the last run is **Tequila-previous.txt**. These local reports include graphics and driver information, memory usage, shader progress and available error codes. Other logs can contain personal folder paths.

Comet checks for signed updates each time you open it and every six hours while running. When a newer version is available, click **Download update** in the left sidebar. Once Comet says the update is ready, close it and reopen the same EXE. You can skip a download and get the offer again next time.

Installed versions, settings and saves live under `%LOCALAPPDATA%\CometLauncher`. You can keep playing offline after setup.

After reopening Comet, look for **Update** next to your compatibility build. You can also open the build list to update another installed build. Comet verifies the new package before switching and keeps your saves, controls, graphics settings and cache. Use **Install** in **Shaders & files** for a build you haven't installed yet.

### Multiplayer on Tequila and Vodka

Choose **Multiplayer**, then **Install & Play** for a new installation or **Update & Play** for Comet's original build 197. Comet downloads and verifies FasterMP build 215 from [FasterMP](https://fastermp.app/download). The update backs up the old mod files and keeps your saves. If you already have 214 or 215, choose **Play GTA VI**.

Press **F8** in game to join your server. For a LAN session, choose **Home** in the [FasterMP server setup](https://fastermp.app/docs/hosting) and keep the server running while you play. **F9** opens the console.

For a manual install or upgrade, choose **Install from ZIP** and select the original build 215 or 214 `sixm-mod-p11.zip`. If the archive fails verification, check for a Comet update. Story Mode works without the mod.

**Story Mode** is the default. Comet remembers the mode separately for each build. Tequila and Vodka share the same FasterMP installation and multiplayer progress under `profiles\fastermp\data`. Both modes use your Comet keybinds. The **Story saves** page always points to story progress.

### Moving story saves

To bring PS5 progress into Comet, close the game and open **Story saves**. Note the empty manual slot shown there.

1. Click **Install Save Garage** or **Open Save Garage**. This optional app comes from [NotHGM’s official release](https://github.com/NotHGM/save-garage/releases). Select your PS5 story in Save Garage or open your GarlicSaves file there.
2. Under **Where you’ll play it**, choose **PC port (Xbox build)** → **Only its slot folder**. Select the empty manual slot Comet suggested and click **Download the folder**.
3. Return to **Story saves**. Click **Review latest export** or **Choose ZIP**, check the mission and slot, then confirm. Use **Load Game** in story mode to continue.

Comet adds one save without replacing or renumbering existing slots. It also accepts a Save Garage Xbox data/header ZIP. Console transfers and sign-in stay in Save Garage. Raw PS5 backups and PS Plus cloud saves cannot be imported directly.

For a Vodka slot, open **Shaders & files → Import story save**. Select `manifest` inside its version folder, keeping files `0`, `1` and any `blobs` record beside it.

Tequila and Vodka are independent projects. Each modified build's source, license and notices accompany the matching release. The Comet launcher source is private.
