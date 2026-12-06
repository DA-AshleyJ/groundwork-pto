# Groundwork PTO

On Steam 0.1.4.10, install the [encrypted PTO package](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/download/launcher-preview-6/groundwork-pto.gwsmod) using [Launcher Preview 6 or newer](https://github.com/DA-AshleyJ/groundwork-mod-launcher/releases/latest), which includes the release key. The launcher selects its 0.1.4.10 PTO runtime and exposes supported controls through Equipment.

[Full VirusTotal report](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/VIRUSTOTAL-RESULTS.md)

The legacy standalone controls for the [UK Aggregate Tipper](https://github.com/DA-AshleyJ/groundwork-uk-aggregate-tipper) use Numpad 0 or P for PTO, Numpad 8 to raise, 5 to hold and 2 to lower.

[Download the launcher PTO package](https://raw.githubusercontent.com/DA-AshleyJ/groundwork-mod-launcher/main/downloads/groundwork-pto.gwsmod) · [Installation and configuration](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/INSTALLING-MODS.md#configure-the-pto-panel)

![Full PTO panel in Groundwork Simulator](groundwork-pto-full.png)

## Build from source

For Steam 0.1.4.10, open an x64 Visual Studio Developer Command Prompt and run the following from the repository root. The resulting `GroundworkPTO.dll` is the shared module for the launcher runtime. [Preview 5 launcher source](https://github.com/DA-AshleyJ/groundwork-mod-launcher/tree/a0e89a6f36a5114e307295b15a7df6405b7e081e/Vehicle%20Mod%20Loader/NativePTO)

```powershell
New-Item -ItemType Directory -Path .\build -Force
.\src\steam-0.1.4.10\build_groundwork_pto.cmd .\build - 0.1.4.10
```

For the legacy standalone profile, run `src\build.cmd`. It builds `src\build\GroundworkTipperPTO.dll` from the [historical launcher source](https://github.com/DA-AshleyJ/groundwork-mod-launcher/tree/c10379a5a11de1760c302bacf844fbe5c04f711c/Vehicle%20Mod%20Loader/NativePTO).

The [input code](src/tipper_pto.c#L361) registers a Windows message hook on the game's input thread to handle PTO key bindings and panel updates. [Default configuration](src/Tipper%20PTO.ini)

## Scan results

Snapshot from 1 December 2026. Both launcher PTO packages contain the same DLL, verified by hashing their archive members. Review the DLL results alongside the package reports.

| Scanned file | VirusTotal result | Vendor review |
| --- | --- | --- |
| DLL in both launcher PTO packages | [1/68, Cynet](https://www.virustotal.com/gui/file/7e20baa5224cb1f79eed40df212e50ff328e4f5ec86f92f9f1e5b3570567e219) | Requested from Cynet |
| DLL in UK Aggregate Tipper v2 standalone ZIP | [2/68, Cynet and SecureAge](https://www.virustotal.com/gui/file/bdfd3c9f37c22160b883b074ade9c8c233581a83a9c23c1833995513714f1333) | Requested from both vendors |
| Launcher PTO package | [0/66](https://www.virustotal.com/gui/file/ecb691bbb4962b57aa202ebc2d547431d0a57b699714a37373445125041455a8) | |
| Configurable PTO package | [0/66](https://www.virustotal.com/gui/file/d20c8c964811de1239af2b2273a5ef43fef4cc7e3038377f0459010b624d307f) | |

To identify a downloaded DLL, extract it from its archive and run `Get-FileHash -Algorithm SHA256 -LiteralPath .\GroundworkTipperPTO.dll`. Compare the hash to the linked VirusTotal report. Vendor verdicts are pending.

## Credits

- PTO integration and panel by Ashley and the Groundwork Mod Launcher contributors. [Launcher source history](https://github.com/DA-AshleyJ/groundwork-mod-launcher/graphs/contributors)
- Groundwork Simulator by XYZ STUDIO. [Steam listing](https://store.steampowered.com/app/5306540/Groundwork_Simulator/)
