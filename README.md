# Groundwork PTO

[Full VirusTotal report](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/VIRUSTOTAL-RESULTS.md)

Windows power take-off controls for the [UK Aggregate Tipper](https://github.com/DA-AshleyJ/groundwork-uk-aggregate-tipper). Raise, hold and lower the bed, control engine revs and display the PTO panel. The default PTO toggle is Numpad 0 or P. Numpad 8 raises, 5 holds and 2 lowers.

[Download the launcher PTO package](https://raw.githubusercontent.com/DA-AshleyJ/groundwork-mod-launcher/main/downloads/groundwork-pto.gwsmod) · [Installation and configuration](https://github.com/DA-AshleyJ/groundwork-mod-launcher/blob/main/docs/INSTALLING-MODS.md#configure-the-pto-panel)

![Full PTO panel in Groundwork Simulator](groundwork-pto-full.png)

## Build from source

Open an x64 Visual Studio Developer Command Prompt and run `src\build.cmd`. This builds the standalone-profile DLL at `src\build\GroundworkTipperPTO.dll`. This source snapshot comes from [launcher commit c10379a](https://github.com/DA-AshleyJ/groundwork-mod-launcher/tree/c10379a5a11de1760c302bacf844fbe5c04f711c/Vehicle%20Mod%20Loader/NativePTO). Matching the historical release DLLs byte for byte has not been established.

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
