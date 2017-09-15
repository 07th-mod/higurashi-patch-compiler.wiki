Custom flags
----

| Flag name | Description | Values | Used? | Hotkey |
|---|---|---|---|---|
| GADVMode | ADV Mode toggle. | 0 = NVL mode <br> 1 = ADV mode (default) | All&nbsp;chapters | `F1` |
| GLinemodeSp | Used for forcing screen breaks in ADV mode. | Line_WaitForInput for NVL <br> Line_Normal for ADV | All&nbsp;chapters | |
| GCensor | If enabled the game should use PS3-specific changes. | 0 = 100% original content <br> 1 = original content with non-censoring changes from PS3 (default) <br> 2 = use PS3 updated content but don't remove content that was simply cut out on PS3 <br> 3 = 100% PS3 matching | No | `F2` |
| GCensorMaxNum | Max value for GCensor flag | 3 | |
| GEffectExtend | Toggle special effects like [onikakushi#88](https://github.com/07th-mod/onikakushi/issues/88). | 0 = No special effects <br> 1 = Special effects enabled (default) | No | `F3` |
| GEffectExtendMaxNum | Max value for GEffectExtend flag | 1 | |
| GAltBGM | Toggle BGMAlt directory usage. | 0 = Use BGM directory (default) <br> 1 = Use BGMAlt directory with BGM as fallback | No | `1` |
| GAltSE | Toggle SEAlt directory usage. | 0 = Use SE directory (default) <br> 1 = Use SEAlt directory with BGM as fallback | No | `3` |
| GAltVoice | Toggle VoiceAlt directory usage. | 0 = Use Voice directory (default) <br> 1 = Use VoiceAlt directory with BGM as fallback | No | `5` |
| GAltBGMflow | Alternative BGM flow (should be used in the scripts to check which flow is active) | undetermined, probably values like "original" / "PS3" / "anime OST" | No | `2` |
| GAltBGMflowMaxNum | Max value for GAltBGMflow flag |  | No|
| GAltSEflow | Alternative SE flow (should be used in the scripts to check which flow is active) | undetermined | No | `4` |
| GAltSEflowMaxNum | Max value for GAltSEflow flag |  | No |
| GAltVoicePriority | Priority of voice directories if GAltVoice is active. | 0 = Voice used primary, VoiceAlt as fallback <br> 1 = VoiceAlt used primary, Voice as fallback | No | `6` |
| GFlagForTest1 <br> GFlagForTest2 <br> GFlagForTest3 | These flags can be used for testing new features. Should not be used in stable releases. | | No


Other hotkeys
----

- `F5` = Quick Save
- `F7` = Quick Load
- `F10` = Flag Monitor
- `M` = Increase Voice Volume
- `N` = Decrease Voice Volume
- `Left Shift + M` = Volume 100
- `Left Shift + N` = Volume 0

Commands
----

- `ModEnableNVLModeInADVMode();` = Force NVL mode from here even if ADV mode is active.
- `ModDisableNVLModeInADVMode();` = Use NVL/ADV flag normally.