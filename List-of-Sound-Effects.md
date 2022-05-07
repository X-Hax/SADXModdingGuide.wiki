## List of Sound Banks
SADX PC stores sound effects in DAT soundbanks, which can be edited with SADXSndSharp in SA Tools. Some banks are only available in some levels or by some characters. Here is a quick overview of the sound bank system. There are eight soundbank slots:

- Bank 0 - Common sounds. This always loads `COMMON_BANK00.DAT`.
- Bank 1 - Level sounds. This loads a `_BANK01` soundbank containing sound effect for objects in the current level.
- Bank 2 - General object sounds. This always loads `check_sheet_bank02.DAT`.
- Bank 3 - Character sounds. This loads the `P_...` soundbank for the current character.
- Bank 4 - Enemy sounds. This loads the `_BANK04` soundbank for the current level. Some levels share the same soundbank.
- Bank 5 - Background noises. This loads the `_BANK05` soundbank for the current level. Some levels share the same soundbank.
- Bank 6 - Character voice clips. This loads the `V_...` soundbank for the current character.
- Bank 7 - This slot was used for Chao jingles in the Dreamcast version but is unused in vanilla SADX.
- Bank 8 - This slot was used for DLC sound and music data in the Dreamcast version but is unused in vanilla SADX.

Below you can find the contents of some DAT files.

## COMMON_BANK00
These sounds can be played at any point in the game.

| Bank | ID (hex) | ID (decimal) | Internal Name  | Description                           |
|------|----------|--------------|----------------|---------------------------------------|
| 0    | 0x0      | 0            | SE_DAMAGE      | Losing Rings                          |
| 0    | 0x1      | 1            | SE_CURSOR      | Menu move                             |
| 0    | 0x2      | 2            | SE_DECIDE      | Menu select                           |
| 0    | 0x3      | 3            | SE_PAUSE       | Menu back                             |
| 0    | 0x4      | 4            | SE_COUNT       | Timer countdown (Gamma)               |
| 0    | 0x5      | 5            | SE_COUNTUP     | Score count                           |
| 0    | 0x6      | 6            | SE_NORMBARRIER | Getting Barrier                       |
| 0    | 0x7      | 7            | SE_RING        | Collecting Rings                      |
| 0    | 0x8      | 8            | SE_TIMESTOP    | Time Stop item (unused)               |
| 0    | 0x9      | 9            | SE_SPRING      | Spring                                |
| 0    | 0xA      | 10           | SE_SAVE        | Checkpoint                            |
| 0    | 0xB      | 11           | SE_ITEMBOX     | Item box destroyed                    |
| 0    | 0xC      | 12           | SE_ITEMGET     | Emblem get                            |
| 0    | 0xD      | 13           | SE_SWITCH      | Switch pressed                        |
| 0    | 0xE      | 14           | SE_MOTINOR     | Hint monitor screen on                |
| 0    | 0xF      | 15           | SE_PUSHPULL    | Pushing heavy object                  |
| 0    | 0x10     | 16           | SE_BREAK       | Break (Unused?)                       |
| 0    | 0x11     | 17           | SE_P_JUMP      | Jump                                  |
| 0    | 0x12     | 18           | SE_P_BRAKE     | Skidding                              |
| 0    | 0x13     | 19           | SE_LAND        | Landing (Unused)                      |
| 0    | 0x14     | 20           | SE_THROW       | Throw (Unused)                        |
| 0    | 0x15     | 21           | SE_ZOOMUP      | Menu Enlarge                          |
| 0    | 0x16     | 22           | SE_ZOOMOUT     | Menu Shring                           |
| 0    | 0x17     | 23           | SE_DAMAGE2     | Damaged with Barrier or without Rings |
| 0    | 0x18     | 24           | SE_DUMMY24     | Animal escaping                       |
| 0    | 0x19     | 25           | SE_BOMB        | Enemy destroyed                       |
| 0    | 0x1A     | 26           | SE_BOMB2       | Enemy destroyed 2 (unused)            |
| 0    | 0x1B     | 27           | SE_HITENEMY    | Enemy hit (unused)                    |
| 0    | 0x1C     | 28           | SE_GETMINIMAL  | Collected Chao Animal                 |
| 0    | 0x1D     | 29           | SE_P_JUMP2     | Error (Unused)                        |
| 0    | 0x1E     | 30           | SE_P_BRAKE2    | Empty                                 |
| 0    | 0x1F     | 31           | SE_P_FT1       | Landing 1 (Unused)                    |
| 0    | 0x20     | 32           | SE_P_FT2       | Landing 2 (Unused)                    |
| 0    | 0x21     | 33           | SE_P_FT3       | Landing 3                             |
| 0    | 0x22     | 34           | SE_P_FT4       | Landing 4 (Unused)                    |
| 0    | 0x23     | 35           | SE_P_FT5       | Landing 5 (Unused)                    |
| 0    | 0x24     | 36           | SE_P_FT6       | Landing 6 (Unused)                    |
| 0    | 0x25     | 37           | SE_P_FT7       | Landing 7 (Unused)                    |
| 0    | 0x26     | 38           | SE_P_FT8       | Landing 8 (Unused)                    |

