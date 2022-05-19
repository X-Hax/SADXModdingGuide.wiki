## List of Sound Banks
SADX PC stores sound effects in DAT soundbanks, which can be edited with SADXSndSharp in SA Tools. Some banks are only available in some levels or when playing with a specific character. Here is a quick overview of the sound bank system. There are eight soundbank slots:

- Bank 0 - Common sounds. This always loads `COMMON_BANK00.DAT`.
- Bank 1 - Level sounds. This loads a `_BANK01` soundbank containing sound effect for objects in the current level.
- Bank 2 - General object sounds. This always loads `check_sheet_bank02.DAT`.
- Bank 3 - Character sounds. This loads the `P_...` soundbank for the current character.
- Bank 4 - Enemy sounds. This loads the `_BANK04` soundbank for the current level. Some levels share the same soundbank. A lot of levels use the "common" enemy soundbank `ENEMY_SET_BANK04`.
- Bank 5 - Background noises. This loads the `_BANK05` soundbank for the current level. Some levels share the same soundbank.
- Bank 6 - Character voice clips and cutscene sounds. This loads the `V_...` soundbank for the current character and/or the `E_...` soundbank for the current cutscene.
- Bank 7 - This slot was used for Chao jingles in the Dreamcast version but is unused in vanilla SADX.
- Bank 8 - This slot was used for DLC sound and music data in the Dreamcast version but is unused in vanilla SADX.

Below you can find the contents of some DAT files. Empty soundbank slots are crossed out.

## COMMON_BANK00
These sounds can be played at any point in the game. They are loaded into Bank 0.

| Filename  | ID | ID (hex) | Internal Name  | Description                           |
|-----------|----|----------|----------------|---------------------------------------|
| B00_00_00 | 0  | 0x0      | SE_DAMAGE      | Ring loss                             |
| B00_00_01 | 1  | 0x1      | SE_CURSOR      | Menu move                             |
| B00_00_02 | 2  | 0x2      | SE_DECIDE      | Menu select                           |
| B00_00_03 | 3  | 0x3      | SE_PAUSE       | Menu back                             |
| B00_00_04 | 4  | 0x4      | SE_COUNT       | Timer countdown (Gamma)               |
| B00_00_05 | 5  | 0x5      | SE_COUNTUP     | Score count                           |
| B00_00_06 | 6  | 0x6      | SE_NORMBARRIER | Getting Barrier                       |
| B00_00_07 | 7  | 0x7      | SE_RING        | Collecting Rings                      |
| B00_00_08 | 8  | 0x8      | SE_TIMESTOP    | Time Stop item (unused)               |
| B00_00_09 | 9  | 0x9      | SE_SPRING      | Spring                                |
| B00_00_10 | 10 | 0xA      | SE_SAVE        | Checkpoint                            |
| B00_00_11 | 11 | 0xB      | SE_ITEMBOX     | Item box destroyed                    |
| B00_00_12 | 12 | 0xC      | SE_ITEMGET     | Emblem get                            |
| B00_00_13 | 13 | 0xD      | SE_SWITCH      | Switch pressed                        |
| B00_00_14 | 14 | 0xE      | SE_MOTINOR     | Hint monitor screen on                |
| B00_00_15 | 15 | 0xF      | SE_PUSHPULL    | Pushing heavy object                  |
| B00_00_16 | 16 | 0x10     | SE_BREAK       | Break (Unused?)                       |
| B00_00_17 | 17 | 0x11     | SE_P_JUMP      | Jump                                  |
| B00_00_18 | 18 | 0x12     | SE_P_BRAKE     | Skidding                              |
| B00_00_19 | 19 | 0x13     | SE_LAND        | Landing (Unused)                      |
| B00_00_20 | 20 | 0x14     | SE_THROW       | Throw (Unused)                        |
| B00_00_21 | 21 | 0x15     | SE_ZOOMUP      | Menu Enlarge                          |
| B00_00_22 | 22 | 0x16     | SE_ZOOMOUT     | Menu Shrink                           |
| B00_00_23 | 23 | 0x17     | SE_DAMAGE2     | Damaged with Barrier or without Rings |
| B00_00_24 | 24 | 0x18     | SE_DUMMY24     | Animal escaping                       |
| B00_00_25 | 25 | 0x19     | SE_BOMB        | Enemy destroyed                       |
| B00_00_26 | 26 | 0x1A     | SE_BOMB2       | Enemy destroyed 2 (unused)            |
| B00_00_27 | 27 | 0x1B     | SE_HITENEMY    | Enemy hit (unused)                    |
| B00_00_28 | 28 | 0x1C     | SE_GETMINIMAL  | Collected Chao Animal                 |
| B00_00_29 | 29 | 0x1D     | SE_P_JUMP2     | Error (Unused)                        |
| ~~B00_00_30~~ | 30 | 0x1E     | SE_P_BRAKE2    | Empty slot, file missing            |
| B00_00_31 | 31 | 0x1F     | SE_P_FT1       | Landing 1 (Unused)                    |
| B00_00_32 | 32 | 0x20     | SE_P_FT2       | Landing 2 (Unused)                    |
| B00_00_33 | 33 | 0x21     | SE_P_FT3       | Landing 3                             |
| B00_00_34 | 34 | 0x22     | SE_P_FT4       | Landing 4 (Unused)                    |
| B00_00_35 | 35 | 0x23     | SE_P_FT5       | Landing 5 (Unused)                    |
| B00_00_36 | 36 | 0x24     | SE_P_FT6       | Landing 6 (Unused)                    |
| B00_00_37 | 37 | 0x25     | SE_P_FT7       | Landing 7 (Unused)                    |
| B00_00_38 | 38 | 0x26     | SE_P_FT8       | Landing 8 (Unused)                    |

## check_sheet_bank02
These sounds can be played at any point in the game. They are loaded into Bank 2.

| Filename  | ID  | ID (hex) | Internal Name  | Description                      |
|-----------|-----|----------|----------------|----------------------------------|
| B02_00_00 | 738 | 0x2E2    | SE_C_DASHER    | Dash panel                       |
| B02_00_01 | 739 | 0x2E3    | SE_C_IRONSPIN  | Swinging spike ball              |
| B02_00_02 | 740 | 0x2E4    | SE_C_IRONFALL  | Falling spike ball               |
| B02_00_03 | 741 | 0x2E5    | SE_C_LEAF      | Rustling bush                    |
| B02_00_04 | 742 | 0x2E6    | SE_C_DUMMY04   | Unused?                          |
| B02_00_05 | 743 | 0x2E7    | SE_C_GETEME    | 1-up                             |
| B02_00_06 | 744 | 0x2E8    | SE_C_RBASE     | Rocket ready to launch           |
| B02_00_07 | 745 | 0x2E9    | SE_C_RLAUNCH   | Rocket launching                 |
| ~~B02_00_08~~ | 746 | 0x2EA    | SE_C_RFLY      | Rocket flying (unused)           |
| B02_00_09 | 747 | 0x2EB    | SE_C_RBOMB     | Electric spark noise (unused?)   |
| B02_00_10 | 748 | 0x2EC    | SE_C_BURN      | Unused                           |
| B02_00_11 | 749 | 0x2ED    | SE_C_ESHOCK    | Unused                           |
| B02_00_12 | 750 | 0x2EE    | SE_C_TSUBURE   | Unused                           |
| ~~B02_00_13~~ | 751 | 0x2EF    | SE_C_FALL      | Unused                           |
| B02_00_14 | 752 | 0x2F0    | SE_C_DUMMY14   | Balloon? Unused                  |
| B02_00_15 | 753 | 0x2F1    | SE_C_BUBBLE    | Bubble (unused)                  |
| B02_00_16 | 754 | 0x2F2    | SE_C_BUBBLEEAT | Sonic gets bubble (unused)       |
| B02_00_17 | 755 | 0x2F3    | SE_C_GIVEo2    | Sonic gets oxygen (unused)       |
| B02_00_18 | 756 | 0x2F4    | SE_C_INWATER   | Water splash                     |
| B02_00_19 | 757 | 0x2F5    | SE_C_WATER     | Walking in water (unused)        |
| B02_00_20 | 758 | 0x2F6    | SE_C_OUTWATER  | Jumping out of water (unused)    |
| B02_00_21 | 759 | 0x2F7    | SE_C_WATERENV  | Underwater sound effect (unused) |
| B02_00_22 | 760 | 0x2F8    | SE_C_TIKAL     | Tikal warp sound                 |
| _B02_00_15 | ? | ?    | ?   | This file is in the DAT archive but the game can't play it                 |

## "Enemy" sounbanks

The loaded "Enemy" soundbank depends on the level you're in. Most levels load `ENEMY_SET_BANK04`. Other possible banks are `SKY_DECK_BANK04`, `FINAL_EGG_BANK04`, `MOBILE3_BANK04` (Egg Viper) and `ICE_CAP_BANK04`. `MOBILE3_BANK04` is an exact copy of `SKY_DECK_BANK04` except a minor difference in one sound file size. The first 14 sounds are the same in all banks.

| Filename  | ID  | ID (hex) | Internal Name  | FINAL_EGG                     | ENEMY_SET               | SKY_DECK                       | ICE_CAP                |
|-----------|-----|----------|----------------|--------------------------------------|-------------------------------|---------------------------------------|-------------------------------|
| B04_00_00 | 858 | 0x35A    | SE_UNI_FIRE    | Unidus background noise              | ←                             | ←                                     | ←                             |
| B04_00_01 | 859 | 0x35B    | SE_SPI_HYUN    | Spinner flapping noise               | ←                             | ←                                     | ←                             |
| B04_00_02 | 860 | 0x35C    | SE_SPI_ELE     | Spinner electric noise               | ←                             | ←                                     | ←                             |
| B04_00_03 | 861 | 0x35D    | SE_LEO_APPR    | Leon approaching (unused)            | ←                             | ←                                     | ←                             |
| B04_00_04 | 862 | 0x35E    | SE_LEO_BERO    | Leon tongue (unused)                 | ←                             | ←                                     | ←                             |
| B04_00_05 | 863 | 0x35F    | SE_PIY_PIYO    | Flicky chirping (unused)             | ←                             | ←                                     | ←                             |
| B04_00_06 | 864 | 0x360    | SE_PIY_APPR    | Flicky breaking out (unused)         | ←                             | ←                                     | ←                             |
| B04_00_07 | 865 | 0x361    | SE_MON_LAUG    | Kiki laughing                        | ←                             | ←                                     | ←                             |
| B04_00_08 | 866 | 0x362    | SE_MON_BOMB    | Kiki throwing bombs                  | ←                             | ←                                     | ←                             |
| B04_00_09 | 867 | 0x363    | SE_SAI_MOVE    | Rhinotank moving                     | ←                             | ←                                     | ←                             |
| B04_00_10 | 868 | 0x364    | SE_SAI_DASH    | Rhinotank ram attack                 | ←                             | ←                                     | ←                             |
| B04_00_11 | 869 | 0x365    | SE_AME_MOVE    | Sweep noise (unused)                 | ←                             | ←                                     | ←                             |
| B04_00_12 | 870 | 0x366    | SE_SNA_FIRE    | Boa-Boa fire                         | ←                             | ←                                     | ←                             |
| B04_00_13 | 871 | 0x367    | SE_SNA_WFIRE   | Boa-Boa fire (unused)                | ←                             | ←                                     | ←                             |
| ~~B04_00_14~~ | 872 | 0x368    | SE_ENE_DUMMY00 | Empty                                | Empty                         | Empty                                 | Empty                         |
| B04_00_15 | 873 | 0x369    | SE_EK_SLEEP    | Egg Keeper idle                      | Ocean waves                   | Elevator (unused) | Snowman capsule explosion     |
| B04_00_16 | 874 | 0x36A    | SE_EK_AWAKEN   | Egg Keeper alerted (empty slot in DX)   | Unknown (Unused)              | Landing/Takeoff (Unused)              | Snowman idle               |
| B04_00_17 | 875 | 0x36B    | SE_EK_CAPTURE  | Egg Keeper rushing towards character | Car engine (Unused)     | Damage (Unused)                       | Snowman blowing freezing wind |
| B04_00_18 | 876 | 0x36C    | SE_EK_BEAM     | Egg Keeper capture beam              | Water stomping (Unused) | Explosion (Unused)                    | Snowman step                  |
| B04_00_19 | 877 | 0x36D    | SE_EK_DASH     | Egg Keeper dashing                   | Empty                         | Big explosion                         | Snowman noise                 |
| B04_00_20 | 878 | 0x36E    | SE_EK_DOCKIN   | Egg Keeper docking? (unused)         | Empty                         | Empty                                 | Snowman noise (unused)        |
| B04_00_21 | 879 | 0x36F    | SE_ENE_DUMMY01 | Empty                                | Empty                         | Empty                                 | Empty                         |
| B04_00_22 | 880 | 0x370    | SE_ENE_DUMMY02 | Empty                                | Empty                         | Empty                                 | Empty                         |
| B04_00_23 | 881 | 0x371    | SE_ENE_DUMMY03 | Empty                                | Empty                         | Empty                                 | Empty                         |
| B04_00_24 | 882 | 0x372    | SE_SPI_HYUN_Q2 | Spinner flapping noise (Unused?)     | ←                             | ←                                     | ←                             |


Due to an oversignt, the Egg Keepers in Hot Shelter play the sound of the ocean because the level loads the `ENEMY_SET` soundbank while the Egg Keepers require the Final Egg soundbank to be loaded.


## Player effect soundbanks

These soundbanks load into slot 3. The exact soundbank depends on the character you have selected. Sonic and Tails' sounds are merged into one soundbank. The Sonic/Tails soundbank has a Metal Sonic version with additional sounds.

### P_SONICTAILS_BANK03 / P_METALTAILS_BANK03

| Filename  | ID  | ID (hex) | Internal Name  | Description                               |
|-----------|-----|----------|----------------|-------------------------------------------|
| B03_00_00 | 762 | 0x2FA    | SE_HORMJUMP    | Homing attack (different for Metal Sonic) |
| B03_00_01 | 763 | 0x2FB    | SE_LDASHHOLD   | Light Speed Dash charge                   |
| B03_00_02 | 764 | 0x2FC    | SE_LDASH       | Light Speed Dash launch                   |
| B03_00_03 | 765 | 0x2FD    | SE_LATTACK     | Light Speed Dash attack                   |
| B03_00_04 | 766 | 0x2FE    | SE_SONICBOOM   | Light Speed Dash aura (unused)            |
| B03_00_05 | 767 | 0x2FF    | SE_SPINCHARGE  | Spindash charge                           |
| B03_00_06 | 768 | 0x300    | SE_SPINDASH    | Spindash release                          |
| B03_00_07 | 769 | 0x301    | SE_RELEASE     | Explosion (unused)                        |
| B03_00_08 | 770 | 0x302    | SE_MILESFLY    | Tails' flying (unused)                    |
| B03_00_09 | 771 | 0x303    | SE_M_ACCGATE   | Green ring (Tails)                        |
| B03_00_10 | 772 | 0x304    | SE_M_LIMIT     | Time limit (Tails, unused)                |
| B03_00_11 | 773 | 0x305    | SE_M_ATTACK    | Tail Whip attack                          |
| B03_00_12 | 774 | 0x306    | SE_M_MULTI     | Unknown (Unused)                          |
| B03_00_13 | 775 | 0x307    | SE_S_WHISTLE   | Sonic whistle / Metail Sonic whistle      |
| B03_00_14 | 776 | 0x308    | SE_M_WHISTLE   | Tails' whistle / Metal Sonic noise        |
| B03_00_15 | 775 | 0x307    | SE_METAL_JUMP  | Metal Sonic jump                          |
| B03_00_16 | 776 | 0x308    | SE_METAL_BRAKE | Metal Sonic brake                         |
| B03_00_17 | 777 | 0x309    | SE_METAL_HOVER | Metal Sonic hover                         |
| B03_00_18 | 778 | 0x30A    | SE_METAL_LAND  | Metal Sonic landing                       |

### P_KNUCKLES_BANK03

| Filename  | ID  | ID (hex) | Internal Name | Description                   |
|-----------|-----|----------|---------------|-------------------------------|
| B03_00_00 | 780 | 0x30C    | SE_K_GLIDE    | Gliding                       |
| B03_00_01 | 781 | 0x30D    | SE_K_PUNCH1   | Punch 1                       |
| B03_00_02 | 782 | 0x30E    | SE_K_PUNCH2   | Double punch                  |
| B03_00_03 | 783 | 0x30F    | SE_K_PUNCH3   | Final punch/slide             |
| B03_00_04 | 784 | 0x310    | SE_K_KICK     | Maximum Heat Attack release   |
| B03_00_05 | 785 | 0x311    | SE_K_DIG      | Digging                       |
| B03_00_06 | 786 | 0x312    | SE_K_SPRING   | Unused?                       |
| B03_00_07 | 787 | 0x313    | SE_K_EME      | Emerald shard found           |
| B03_00_08 | 788 | 0x314    | SE_K_RADAR    | Emerald Radar beep            |
| B03_00_09 | 789 | 0x315    | SE_K_CLIMB    | Climbing                      |
| B03_00_10 | 790 | 0x316    | SE_K_TICAL    | Tikal hint flying             |
| B03_00_11 | 791 | 0x317    | SE_K_GLIDEON  | Gliding start                 |
| B03_00_12 | 792 | 0x318    | SE_K_CHARGE   | Maximum Heat Attack charge    |
| B03_00_13 | 793 | 0x319    | SE_K_RELEASE  | Maximum Heat Attack cancelled |
| B03_00_14 | 794 | 0x31A    | SE_K_WHISTLE  | Whistle                       |


### P_AMY_BANK03

| Filename  | ID  | ID (hex) | Internal Name   | Description                   |
|-----------|-----|----------|-----------------|-------------------------------|
| B03_00_00 | 796 | 0x31C    | SE_A_GETHAMMER  | Hammer hit                    |
| B03_00_01 | 797 | 0x31D    | SE_A_LONGHAMMER | Long Hammer hit               |
| B03_00_02 | 798 | 0x31E    | SE_A_ROTHAMMER  | Spinning attack start         |
| B03_00_03 | 799 | 0x31F    | SE_A_ALERT      | Alert (unused?)               |
| B03_00_04 | 800 | 0x320    | SE_A_IO_CAN     | Using a Barrel to hide        |
| B03_00_05 | 801 | 0x321    | SE_A_MOVE_CAN   | Barrel moving (unused?)       |
| B03_00_06 | 802 | 0x322    | SE_AZ_TELOP     | Boss name tick                |
| B03_00_07 | 803 | 0x323    | SE_AZ_GOLI      | Zero's chest thump            |
| B03_00_08 | 804 | 0x324    | SE_AZ_MARK      | Zero alert                    |
| B03_00_09 | 805 | 0x325    | SE_AZ_ARMSHOOT  | Zero's arm attack             |
| B03_00_10 | 806 | 0x326    | SE_AZ_DOSU1     | Zero dropping down            |
| B03_00_11 | 807 | 0x327    | SE_AZ_DOSU2     | Zero retracting arms (boss)   |
| B03_00_12 | 808 | 0x328    | SE_AZ_DAMAGE1   | Zero hit                      |
| B03_00_13 | 809 | 0x329    | SE_AZ_DAMAGE2   | Zero hit 2 (boss only)        |
| B03_00_14 | 810 | 0x32A    | SE_AZ_CHARGE    | Zero electrocuted             |
| B03_00_15 | 811 | 0x32B    | SE_AZ_DAMAGE    | Zero head opening (boss)      |
| B03_00_16 | 812 | 0x32C    | SE_AZ_ENEDEST   | Zero destroyed (boss)         |
| B03_00_17 | 813 | 0x32D    | SE_AZ_ARM       | Zero boss attack electricity  |
| B03_00_18 | 814 | 0x32E    | SE_AZ_EMEROT    | Zero boss attack rotation     |
| B03_00_19 | 815 | 0x32F    | SE_AZ_JUMP      | Zero jumping                  |
| B03_00_20 | 816 | 0x330    | SE_AZ_MOVE      | Zero rotating body            |
| B03_00_21 | 817 | 0x331    | SE_AZ_LASER     | Zero scanning                 |
| B03_00_22 | 818 | 0x332    | SE_AZ_LOCKON    | Zero lock-on                  |
| B03_00_23 | 819 | 0x333    | SE_AZ_STANDUP   | Zero standing up after damage |
| B03_00_24 | 820 | 0x334    | SE_A_WHISTLE    | Whistle                       |


### P_E102_BANK03

| Filename  | ID  | ID (hex) | Internal Name | Description                                        |
|-----------|-----|----------|---------------|----------------------------------------------------|
| B03_00_00 | 822 | 0x336    | SE_E_TALK     | Unused                                             |
| B03_00_01 | 823 | 0x337    | SE_E_LIMIT    | Unused                                             |
| B03_00_02 | 824 | 0x338    | SE_E_LIMIT2   | Unused                                             |
| B03_00_03 | 825 | 0x339    | SE_E_LIMIT3   | Unused                                             |
| B03_00_04 | 826 | 0x33A    | SE_E_LIMIT4   | Unused                                             |
| B03_00_05 | 827 | 0x33B    | SE_E_WALK     | Walking                                            |
| B03_00_06 | 828 | 0x33C    | SE_E_JUMP     | Jumping                                            |
| B03_00_07 | 829 | 0x33D    | SE_E_BRAKE    | Brake                                              |
| B03_00_08 | 830 | 0x33E    | SE_E_LAND     | Landing                                            |
| B03_00_09 | 831 | 0x33F    | SE_E_RDUSH    | Unknown (Unused?)                                  |
| B03_00_10 | 832 | 0x340    | SE_E_RDUSH2   | E Sonic rdush2                                     |
| B03_00_11 | 833 | 0x341    | SE_E_HOVER    | E Sonic hover                                      |
| B03_00_12 | 834 | 0x342    | SE_E_BOOSTER  | Jet Booster                                        |
| B03_00_13 | 835 | 0x343    | SE_E_BEAM     | Laser beam                                         |
| B03_00_14 | 836 | 0x344    | SE_E_SHOT     | Firing                                             |
| B03_00_15 | 837 | 0x345    | SE_E_3SHOT    | Firing with upgrade                                |
| B03_00_16 | 838 | 0x346    | SE_E_SPREAD   | Explosion                                          |
| B03_00_17 | 839 | 0x347    | SE_E_LOCKON   | Lock-on                                            |
| B03_00_18 | ?   | ?        | ?             | Exists in the soundbank but the game can't play it |


### P_BIG_BANK03

| Filename  | ID                                                 | ID (hex) | Internal Name | Description                      |
|-----------|----------------------------------------------------|----------|---------------|----------------------------------|
| B03_00_00 | 841                                                | 0x349    | SE_B_LAND     | Landing (unused?)                |
| B03_00_01 | 842                                                | 0x34A    | SE_B_SWING    | Casting                          |
| B03_00_02 | 843                                                | 0x34B    | SE_B_CAST_OK  | Cast successful                  |
| B03_00_03 | 844                                                | 0x34C    | SE_B_CAST_X   | Cast failed                      |
| B03_00_04 | 845                                                | 0x34D    | SE_B_REEL     | Reel                             |
| B03_00_05 | 846                                                | 0x34E    | SE_B_FISH     | Fish trying to escape            |
| B03_00_06 | 847                                                | 0x34F    | SE_B_INWATER  | Falling into the water (unused?) |
| B03_00_07 | 848                                                | 0x350    | SE_B_PUCHI    | Unknown (unused?)                |
| B03_00_08 | 849                                                | 0x351    | SE_B_LIFESAVE | Unknown (unused?)                |
| B03_00_09 | 850                                                | 0x352    | SE_B_ONWATER  | Unknown (unused?)                |
| B03_00_10 | 851                                                | 0x353    | SE_B_FBOUND   | Froggy swimming (unused?)        |
| B03_00_11 | 852                                                | 0x354    | SE_B_FJUMP    | Froggy jump (unused?)            |
| B03_00_12 | 853                                                | 0x355    | SE_B_FGERO    | Froggy croak                     |
| B03_00_13 | 854                                                | 0x356    | SE_B_BOTTOM   | Unused?                          |
| B03_00_14 | 855                                                | 0x357    | SE_B_CAUTION  | Lure tension                     |
| B03_00_15 | 856                                                | 0x358    | SE_B_WHISTLE  | Whistle                          |
| B03_00_24 |                                                    |          |               |Exists in the soundbank but the game can't play it|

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

