Custom flags
----

| Flag name | Description | Values | Used? | Hotkey |
|---|---|---|---|---|
| GADVMode | ADV Mode toggle. | 0 = NVL mode <br> 1 = ADV mode (default) | All&nbsp;chapters | `(` |
| GLinemodeSp | Used for forcing screen breaks in ADV mode. | Line_WaitForInput for NVL <br> Line_Normal for ADV | All&nbsp;chapters | |
| GCensor | If enabled the game should use PS3-specific changes. | 0 = 100% original content <br> 1 = original content with non-censoring changes from PS3 (default) <br> 2 = use PS3 updated content but don't remove content that was simply cut out on PS3 <br> 3 = 100% PS3 matching | No | `C` |
| GCensorMaxNum | Max value for GCensor flag | 3 | |
| GEffectExtend | Toggle special effects like [onikakushi#88](https://github.com/07th-mod/onikakushi/issues/88). | 0 = No special effects <br> 1 = Special effects enabled (default) | No | `E` |
| GEffectExtendMaxNum | Max value for GEffectExtend flag | 1 | |
| GAltBGM | Toggle BGMAlt directory usage. | 0 = Use BGM directory (default) <br> 1 = Use BGMAlt directory with BGM as fallback | No | `1` |
| GAltSE | Toggle SEAlt directory usage. | 0 = Use SE directory (default) <br> 1 = Use SEAlt directory with BGM as fallback | No | `3` |
| GAltVoice | Toggle VoiceAlt directory usage. | 0 = Use Voice directory (default) <br> 1 = Use VoiceAlt directory with BGM as fallback | No | `5` |