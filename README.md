
[English](https://github.com/ZzEdovec/onlinefix-linux/blob/main/README.md) | [Русский](https://github.com/ZzEdovec/onlinefix-linux/blob/main/README_ru.md)

![OFME Window](https://zzedovec.github.io/images/ofmeBanner.png)

# OnlineFix Linux Launcher
**A simple and convenient launcher for running games with custom multiplayer fixes on Linux**
## ⚠️ Project Status
Development is currently on hold due to the atrocious state of the codebase, the complete obsolescence of JavaFX as a GUI toolkit, and JPHP as a programming language (Java 8 support is scheduled to end in 2030, and there have been no signs of active JPHP development since 2020).

Updates will only be released if something breaks due to external changes, such as modifications to Proton packaging or an upgrade to Steam Runtime.

The launcher remains fully functional as of the commit that introduced this README update. Steam Runtime 4.0 is supported. There's nothing to worry about — you can continue using it as usual.

A migration to **Winery**, my brand-new project written in Vala, is planned. Alternatively, I may develop a successor to this launcher with a significantly expanded feature set in the future.

Stay tuned for updates by following my [Telegram channel](https://t.me/queinucentral).
## ✨ Features
- Launch games without manually configuring `WINEDLLOVERRIDES` and other parameters
- Automatically fetch game covers from Steam
- Steam overlay support
- Automatic installation of OnlineFix and FreeTP games
- Specific patches for certain types of fixes
- Automatic extraction of icons from games
- Create desktop and application menu shortcuts for games
- Download games directly from the launcher (requires `aria2` and an OnlineFix source from Hydra Launcher)
## ❕ Compatibility
- SteamFix
    - OnlineFix - full 64-bit support, 32-bit may have issues
    - FreeTP - only fixes older than 2026
- Custom OnlineFix servers (Photon Launcher)
    - Full support
- SteamFix + EOSFix (combined)
    - OnlineFix - full support
    - FreeTP - completely broken
- EOSFix
    - OnlineFix - with EOSAuthHooker, legacy mode untested
    - FreeTP - completely broken
## 📦 Dependencies
Before using the launcher, make sure the following packages are installed:
- `ffmpeg`
- `steam`
- `icoextract` (optional) – for better extraction of icons from .exe files
- `aria2` (optional) – for downloading games

‼️ These must be installed as regular packages. Flatpak and Snap versions **are not supported and will not be!** If you use them, the launcher will not work correctly – and this is not the developer's fault.
## ⬇️ Installation
If you are using Arch Linux or an Arch-based distribution, install the package [onlinefix-linux-launcher-bin](https://aur.archlinux.org/packages/onlinefix-linux-launcher-bin) from the AUR (for example, `yay -S onlinefix-linux-launcher-bin`).
If you are using a different distribution, use the installer from the [Releases](https://github.com/ZzEdovec/onlinefix-linux/releases) section.
## 🏗 Building from Source
To build the launcher, you will need [DevelNext](https://develnext.org):
1. Open DevelNext
2. Clone the repository to any folder on your disk:
```bash
git clone https://github.com/ZzEdovec/onlinefix-linux
```
3. Open the `.dnproject` file in DevelNext
4. A message about missing dependencies will appear, install them in the `Project > Packages` tab:
	- [jphp-animatefx-ext](https://github.com/jphp-group/jphp-animatefx-ext/releases)
	- [jphp-controlsfx-ext](https://github.com/jphp-group/jphp-controlsfx-ext/releases)
	- [jphp-vdf-ext](https://github.com/GIGNIGHT/jphp-vdf-ext) (manual compilation to `dnbundle` via [jppm](https://github.com/jphp-group/jphp/releases) is required)
	- [jphp-websocket-client](https://github.com/jphp-group/jphp-websocket-client/releases)
5. Click the build button at the top of the window

After building, you will get the launcher executable file.
