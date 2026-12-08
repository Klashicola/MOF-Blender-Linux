# MOF_Linux

A Linux-compatible fork of [Ultikynnys/MOF-Blender](https://github.com/Ultikynnys/MOF-Blender) that enables **Ministry of Flat (MOF)** UV unwrapping inside Blender on Arch-based Linux distributions using **Proton** or **Wine**.

> [!WARNING]
> **Experimental & AI-Assisted Project**
> This fork is an experimental wrapper and includes AI-assisted code changes. It is provided as-is for testing and personal workflows—always back up your `.blend` files before running external UV tools.

## How It Works

Instead of blocking non-Windows systems, `MOF_Linux` extracts `unwrapconsole3.exe` from your Ministry of Flat `.zip` and runs it automatically through the first available compatibility runner:

1. **`umu-run`** (`umu-launcher` on Arch/AUR)
2. **`proton`** on `PATH`
3. **Steam Proton** (scans `~/.local/share/Steam`, `~/.steam/*`, Flatpak Steam, `libraryfolders.vdf`, and `compatibilitytools.d` / `/usr/share/steam/compatibilitytools.d` for Proton-GE)
4. **Wine fallback** (`wine` or `wine64`) if no Proton installation is found

## Requirements

- **Blender 4.4+**
- **Ministry of Flat** `.zip` (download from [quelsolaar.com/ministry_of_flat](https://www.quelsolaar.com/ministry_of_flat/))
- **Proton or Wine** on Linux (for example on Arch Linux: Steam with Proton, `umu-launcher`, or `sudo pacman -S wine`)

## Installation

1. Replace `__init__.py` in your `MOF-Blender` addon folder (or install the modified addon in Blender via **Edit → Preferences → Add-ons**).
2. Open the addon's preferences and set **Executable Zip Path** to your downloaded Ministry of Flat `.zip` file.
3. Verify the **Compatibility Runner** line shows **PROTON** or **WINE**.

## Usage

1. Select one or more mesh objects that already have at least one UV map.
2. Open the **3D Viewport Sidebar (`N`) → Blender MOF**.
3. Choose your **Target UV Map** and unwrap settings, then click **Auto UV Unwrap**.

## Credits & Bug Reports

- **Original Blender Wrapper:** [Ultikynnys/MOF-Blender](https://github.com/Ultikynnys/MOF-Blender)
- **Ministry of Flat Unwrapper:** Eskil Steenberg ([Quel Solaar](https://www.quelsolaar.com/))
- **Linux Proton/Wine Fork:** **Mx.Cylinda/cylindasan** — report bugs on Twitter or Discord.
- **Wine:** [WineHQ](https://www.winehq.org/) (Alexandre Julliard & Wine contributors)
- **Proton:** [Valve Software](https://github.com/ValveSoftware/Proton) & [CodeWeavers](https://www.codeweavers.com/)
- **UMU Launcher & Proton-GE:** [Open Wine Components](https://openwinecomponents.org/) (Thomas "GloriousEggroll" Crider & contributors — [umu-launcher](https://github.com/Open-Wine-Components/umu-launcher))
- **AI-Assisted Code:** Gemini
