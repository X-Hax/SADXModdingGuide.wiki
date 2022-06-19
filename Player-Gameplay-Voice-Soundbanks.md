## Player gameplay voice soundbanks
These sounds are loaded into Bank 6. Most of them are short phrases like "Wow!" or grunts. Sometimes they can be loaded together with cutscene sounds (`E_....` ) into the same bank. The voice soundbanks have English an Japanese versions, such as `V_E102_E_BANK06` (Gamma, English) and `V_E102_J_BANK06` (Gamma, Japanese). Gameplay voices for Sonic and Tails are stored in a single DAT file. These voices and grunts can be used both during gameplay and in cutscenes as sound effects. 

* The voices described above are technically sound effects. Longer phrases and story-related dialog (which are more commonly referred to as "voices") are stored as WMA or ADX files in `voice_us` and `voice_jp` folders. They are played by the same sound system that plays music, which is different from the one used to play sound effects.

### V_SONICTAILS_E_BANK06
| Filename  | ID   | ID (hex) | Internal Name  | Description                                   |
|-----------|------|----------|----------------|-----------------------------------------------|
| B06_00_00 | 1222 | 0x4C6    | SE_SV_WALLHIT  | Sonic: Wall hit                               |
| B06_00_01 | 1223 | 0x4C7    | SE_SV_YABA     | Sonic: Wow! (Sky Deck platform destroyed)     |
| B06_00_02 | 1224 | 0x4C8    | SE_SV_WAIT     | Sonic: Pick up                                |
| B06_00_03 | 1225 | 0x4C9    | SE_SV_THROW    | Sonic: Throw                                  |
| B06_00_04 | 1226 | 0x4CA    | SE_SV_PUSH     | Sonic: Push                                   |
| B06_00_05 | 1227 | 0x4CB    | SE_SV_CHARGED  | Sonic: Ready? (Light Speed Dash)              |
| B06_00_06 | 1228 | 0x4CC    | SE_SV_LDASH    | Sonic: Go! (Light Speed Dash)                 |
| B06_00_07 | 1229 | 0x4CD    | SE_SV_ITEMGET0 | Sonic: Yes! (Sky Deck cannon destroyed, crane grab) |
| B06_00_08 | 1230 | 0x4CE    | SE_SV_ITEMGET1 | Sonic: Here we go! (Unused)                   |
| B06_00_09 | 1231 | 0x4CF    | SE_SV_LADDER   | Sonic: Ladder climbing                        |
| B06_00_10 | 1232 | 0x4D0    | SE_SV_OH       | Sonic: Whoah! (Ice Cap avalanche)             |
| B06_00_11 | 1233 | 0x4D1    | SE_SV_DAMAGE   | Sonic: Hit                                    |
| B06_00_12 | 1234 | 0x4D2    | SE_SV_FDAMAGE  | Sonic: Eh! (unused)                           |
| B06_00_13 | 1235 | 0x4D3    | SE_SV_EDAMAGE  | Sonic: Uaaaaagh! (unused)                     |
| B06_00_14 | 1236 | 0x4D4    | SE_SV_JUMP1    | Sonic: Jump (unused)                          |
| B06_00_15 | 1237 | 0x4D5    | SE_SV_JUMP2    | Sonic: Jump (unused)                          |
| B06_00_16 | 1238 | 0x4D6    | SE_MV_WALLHIT  | Tails: Ugh! (unused?)                         |
| B06_00_17 | 1239 | 0x4D7    | SE_MV_YABA     | Tails: Wall hit, Sky Deck platform collapsing |
| B06_00_18 | 1240 | 0x4D8    | SE_MV_WAIT     | Tails: Pick up                                |
| B06_00_19 | 1241 | 0x4D9    | SE_MV_THROW    | Tails: Throw                                  |
| B06_00_20 | 1242 | 0x4DA    | SE_MV_PUSH     | Tails: Push                                   |
| B06_00_21 | 1243 | 0x4DB    | SE_MV_ATTACK1  | Tails: Flying start                           |
| B06_00_22 | 1244 | 0x4DC    | SE_MV_ATTACK2  | Tails: Flying (unused)                        |
| B06_00_23 | 1245 | 0x4DD    | SE_MV_ATTACK3  | Tails: Flying (unused)                        |
| B06_00_24 | 1246 | 0x4DE    | SE_MV_ITEMGET0 | Tails: Alright! (Sky Deck crane grab)         |
| B06_00_25 | 1247 | 0x4DF    | SE_MV_ITEMGET1 | Tails: Cool! (unused)                         |
| B06_00_26 | 1248 | 0x4E0    | SE_MV_LADDER   | Tails: Ladde climbing                         |
| B06_00_27 | 1249 | 0x4E1    | SE_MV_DAMAGE   | Tails: Ouch! (hit)                           |
| B06_00_28 | 1250 | 0x4E2    | SE_MV_FDAMAGE  | Tails: Oof! (unused)                          |
| B06_00_29 | 1251 | 0x4E3    | SE_MV_EDAMAGE  | Tails: Uuuuh! (unused)                        |
| B06_00_30 | 1252 | 0x4E4    | SE_MV_JUMP1    | Tails: Yah! (unused)                          |
| B06_00_31 | 1253 | 0x4E5    | SE_MV_JUMP2    | Tails: Eep! (unused)                          |