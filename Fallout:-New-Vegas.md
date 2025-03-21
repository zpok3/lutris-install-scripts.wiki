# Requirements
- [Fallout: New Vegas + MO2 Lutris install script](https://github.com/zpok3/lutris-install-scripts/blob/main/fallout-new-vegas-ultimate-ed-mo2-gog.yaml)
  - Click `Download raw file` at the top right to download.
- [GE-Proton](https://github.com/GloriousEggroll/proton-ge-custom)
  - We use this instead of Wine because it handles most dependency issues.
  - You can use [ProtonPlus](https://flathub.org/apps/com.vysp3r.ProtonPlus) Flatpak to install it.

- [An English copy of Fallout: New Vegas from GOG](https://www.gog.com/en/game/fallout_new_vegas_ultimate_edition)
  - Sign in to GOG in Lutris to allow it to download the installer files.

- [Mod Organizer 2 - ModdingLinked Edition](https://www.nexusmods.com/site/mods/874)
  - Archive from **Miscellaneous Files**

- [xNVSE](https://www.nexusmods.com/newvegas/mods/67883)

- [FNV 4GB Patcher](https://www.nexusmods.com/newvegas/mods/62552?tab=files&file_id=1000079136) (Direct link to Linux version of the patcher)

# Installation
1. Click the Add Game (+) button at the top left of Lutris.

2. Select `Install from a local install script`, on the next page select the downloaded script, then click `Install > Install`.

3. If you want you can change the installation directory. Afterwards click `Continue`.

4. Now you must select the MO2 ModdingLinked Edition, xNVSE, and FNV 4GB Patcher archives. Once you're done with that, click `Install` to begin.

5. When the Fallout: New Vegas installer starts up, select `English > OK`, then check the box to agree to the EULA you definitely read, then click `Install`.

# Post Installation
## Configuring MO2
1. Open the terminal and enter this command:
```
mkdir ~/Downloads/Modding/FNV\ Mods
```

2. In Lutris, double click on `Fallout: New Vegas Ultimate Edition` to start MO2.

> [!important]
It's important to use GE-Proton as Mod Organizer 2.5 will crash running under Wine-GE-8-26 (unless there is already a portable instance available, then MO2 will start up just fine with Wine-GE).
3. Select `Create a portable instance`, click `Next`.

4. Select `New Vegas`, click `Next`.

5. Select `GOG`, click `Next`.

6. When asked about profile settings, **enable all options** and click `Next`.

7. Check the `Show advanced options` box and set the downloads path to the folder we created earlier (should be `Z:\home\YOURUSERNAME\Downloads\Modding\FNV Mods`).

> [!note]
> We do this because I can't be bothered to walk you through setting up NXM links. Use the manual download button, save files to `~/Downloads/Modding/FNV Mods` and right click > Query Info before installing mods to get the same version info you would get from using the mod manager download button.

![screenshot showing the mo2 downloads pane context menu](https://raw.githubusercontent.com/zpok3/lutris-install-scripts/refs/heads/main/imgs/query-info-example.webp)

8. Click `Connect to Nexus`.

9. On the last page, select `Finish`.

10. If you see a pop-up called `Show tutorial?`, select `No`.

11. If you see a pop-up called `Register?`, select `Yes`.

12. If you see a pop-up called `INI file is read-only`, select `Remember my choice` from the drop-down at the bottom then click `Clear the read-only flag`.

13. If you see a pop-up called `FalloutNV_lang.esp was found`, select `Yes`.

## BSA Decompressor and Ultimate Edition ESM Fixes
1. Download [FNV BSA Decompressor](https://www.nexusmods.com/newvegas/mods/65854) and [Ultimate Edition ESM Fixes](https://www.nexusmods.com/newvegas/mods/77170) and extract them to `~/Downloads/Modding`.

2. Use this option in Lutris to run them:

![screenshot of lutris' run exe inside wine prefix option](https://raw.githubusercontent.com/zpok3/lutris-install-scripts/refs/heads/main/imgs/run-exe-inside-prefix.webp)

3. For Ultimate Edition ESM Fixes, right click on the game in Lutris, click `Browse files`, open the terminal in the prefix folder (press Alt+Shift+F4 or right click + Open in Terminal if you use GNOME) and run this command to create the folder we will output the patched ESMs to:
```
mkdir drive_c/Modding/Viva\ New\ Vegas/mods/Fixed\ ESMs
```

4. Set the `ESM Fixes` path to:
```
C:\Modding\Viva New Vegas\mods\Fixed ESMs
```

5. When they finish doing their thing, you will probably see a blank window similar to this image. The exit button should be in the top right.

![blank window seen after completion of bsa decompression/esm patching](https://raw.githubusercontent.com/zpok3/lutris-install-scripts/refs/heads/main/imgs/blank-page.webp)

6. Start MO2 and enable the mod `Fixed ESMs` by ticking its checkbox.

# Performance Guide
Most of the information in the [Performance Guide](https://performance.moddinglinked.com/falloutnv.html) is for Windows. You should still follow it, at least for the NVTF configuration, Fog Culling, updated zlib, and FPS limit calculator. Running the game with [MangoHUD](https://github.com/flightlessmango/MangoHud) enabled and the environment variable `MANGOHUD_CONFIG=fps_limit=120,fps_limit_method=early` is about as close as you can get to RTSS Front Edge Sync, according to the description [here](https://github.com/flightlessmango/MangoHud?tab=readme-ov-file#environment-variables):
> Choose `late` (default) for the lowest latency or `early` for the smoothest frametimes

Other options are using the environment variable `DXVK_FRAME_RATE` or [Gamescope](https://github.com/ValveSoftware/gamescope).
Additionally if you use RADV, the environment variable `RADV_DEBUG=noatocdithering` may be something you want to set if you want to disable dithering on transparency multisampling.

# Lutris Configuration
You may want to set GE-Proton (Latest) as the default Wine version. To do this, open Wine options here:

![screenshot highlighting the global wine options location](https://raw.githubusercontent.com/zpok3/lutris-install-scripts/refs/heads/main/imgs/wine-runner-config.webp)

Then set Wine version to GE-Proton (Latest):

![image showing default wine version in lutris set to ge-proton (latest)](https://raw.githubusercontent.com/zpok3/lutris-install-scripts/refs/heads/main/imgs/ge-proton.webp)

Alternatively, you can set the game to use GE-Proton if you want to be able to create 32-bit Wine prefixes as Proton doesn't support 32-bit prefixes. Right click the game > Configure > Runner options.

If you really want to use Wine for some reason, use Soda or Caffe from [here](https://github.com/bottlesdevs/wine/releases). Extract the contents of the downloaded archive to:
```
~/.local/share/lutris/runners/wine
```
Or if you use Flatpak:
```
~/.var/app/net.lutris.Lutris/data/lutris/runners/wine
```
You'll also need the GStreamer codec suite for audio to work properly.

# Finish
You can now start following Viva New Vegas from [here](https://vivanewvegas.moddinglinked.com/utilities.html#MO2Downloads).