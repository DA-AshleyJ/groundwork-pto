# Groundwork PTO

The power take-off (PTO) powers the hydraulics on supported equipment. The panel shows which attachment you are controlling. Check its heading before moving a loaded body, especially when a truck and trailer both have hydraulic equipment.

![The UK Aggregate Tipper raised behind a tractor, with its hydraulic ram extended](uk-aggregate-tipper.jpg)

## Install on Windows

Use the [latest launcher](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/latest) with Steam Groundwork Simulator 0.1.4.10. Select **Groundwork PTO** in **GitHub mods** or [download the package](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/latest/download/groundwork-pto.gwsmod) and choose **Install from file**. Install the launcher update as well to pick up changes to the vehicle controls and sound.

## Choose the right equipment

- **[UK Aggregate Tipper](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/mods/uk-aggregate-tipper.md)** requires the Groundwork PTO package. Install both, then select the trailer in **Play → Session mods**. The launcher brings its PTO into the session.
- **[MAN TGS Hooklift](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/mods/man-hooklift.md)** includes its hooklift controls. Select the MAN for its truck and drawbar functions. You only need the separate PTO package if you also select the UK tipper.

## Operate the UK tipper

Hitch the trailer, stop and set the parking brake. From the towing vehicle, open the control dial and choose **Equipment → Engage PTO**. On a controller, hold the **right stick up** to raise the bed or **down** to lower it. Release the stick to hold the angle.

On the keyboard, hold the key shown beside **Raise bed** or **Lower bed**. The supplied profile pairs **I** with **Numpad 8** to raise and **K** with **Numpad 2** to lower. Release the key to hold the angle. Lower the bed fully and choose **Equipment → Stop PTO** to close the panel and return to driving.

![Earlier full PTO panel with bed angle at 28.6 degrees, Raise highlighted and pressure and temperature readings](groundwork-pto-full.png)

The earlier panel pictured here shows five number pad shortcuts. In sessions where the Equipment dial controls the PTO, use the dial to open and close the panel. The older keyboard toggles for PTO and panel visibility are disabled in this mode.

## Switch functions on the MAN

Park and choose **Engage PTO** for an empty hook. With a tipper mounted, select **Tipper PTO** to empty it or **Hooklift PTO** to lift the entire body on or off the truck. **Control Drawbar** selects a hitched drawbar trailer.

The MAN uses the **left stick**. Move it right to load or tip, left to lower, and centre it before attaching or releasing a body. **Stop PTO** returns the stick to steering.

If an action is missing, check the hitch, the parking brake and the vehicle you are sitting in. See [panel layout and keyboard settings](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/INSTALLING-MODS.md#configure-the-pto-panel) to customise the display.

[All mod guides](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/mods/README.md) · [Launcher setup](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/INSTALLING-MODS.md) · [Project home](https://github.com/DA-AshleyJ/groundwork-mod-launcher)

## Build from source

For Steam 0.1.4.10, open an x64 Visual Studio Developer Command Prompt and run the following from the repository root. The resulting `GroundworkPTO.dll` is the shared module for the launcher runtime. [Current source](src/steam-0.1.4.10/)

```powershell
New-Item -ItemType Directory -Path .\build -Force
.\src\steam-0.1.4.10\build_groundwork_pto.cmd .\build - 0.1.4.10
```

For the legacy standalone profile, run `src\build.cmd`. It builds `src\build\GroundworkTipperPTO.dll` from the [historical launcher source](https://github.com/DA-AshleyJ/groundwork-mod-launcher/tree/c10379a5a11de1760c302bacf844fbe5c04f711c/Vehicle%20Mod%20Loader/NativePTO).

The [input code](src/tipper_pto.c#L361) registers a Windows message hook on the game's input thread to handle PTO key bindings and panel updates. [Default configuration](src/Tipper%20PTO.ini)

## Scan results

Historical snapshot from 1 December 2026. These hashes apply only to the files scanned then. Both launcher PTO packages contain the same DLL, verified by hashing their archive members. Review the DLL results alongside the package reports.

| Scanned file | VirusTotal result | Vendor review |
| --- | --- | --- |
| DLL in both launcher PTO packages | [1/68, Cynet](https://www.virustotal.com/gui/file/7e20baa5224cb1f79eed40df212e50ff328e4f5ec86f92f9f1e5b3570567e219) | Requested from Cynet |
| DLL in UK Aggregate Tipper v2 standalone ZIP | [2/68, Cynet and SecureAge](https://www.virustotal.com/gui/file/bdfd3c9f37c22160b883b074ade9c8c233581a83a9c23c1833995513714f1333) | Requested from both vendors |
| Launcher PTO package | [0/66](https://www.virustotal.com/gui/file/ecb691bbb4962b57aa202ebc2d547431d0a57b699714a37373445125041455a8) | |
| Configurable PTO package | [0/66](https://www.virustotal.com/gui/file/d20c8c964811de1239af2b2273a5ef43fef4cc7e3038377f0459010b624d307f) | |

To identify a downloaded DLL, extract it from its archive and run `Get-FileHash -Algorithm SHA256 -LiteralPath .\GroundworkTipperPTO.dll`. Compare the hash to the linked VirusTotal report. Vendor verdicts are pending.

## Preview 38 download

[Download Groundwork PTO 0.10.0](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/download/launcher-preview-38/groundwork-pto.gwsmod) · [Fleet setup](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/download/launcher-preview-38/Groundwork-Mod-Launcher-Fleet-Setup.exe) · [Release notes and outstanding checks](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/tag/launcher-preview-38)

Package SHA-256 `82b6f4011f9cc235832645fcbaf8b9f559b450dd124d435bf95100523123acee`

## Credits

- PTO integration and panel by Ashley and the Groundwork Mod Launcher contributors. [Launcher source history](https://github.com/DA-AshleyJ/groundwork-mod-launcher/graphs/contributors)
- Groundwork Simulator by XYZ STUDIO. [Steam listing](https://store.steampowered.com/app/5306540/Groundwork_Simulator/)
