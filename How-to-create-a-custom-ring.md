In Potion Ring Reforged 2.0, you hava possibility to create custom ring with modded effect.
This tutorial explain what to do!

First launch the game for generate configs files.
The mod have 2 configs files :
- potionring-common.toml (With one config for create slots ring)
- potionring.txt (For create customs modded rings)

Inside potionring.txt you can look here :

![pr_config_empty](https://github.com/user-attachments/assets/c58df851-4e37-4c24-9f30-14ba2e16179d)

For example I add a Leech Ring with Lycanites Mobs mod, resulting in :

![pr_config_withleech](https://github.com/user-attachments/assets/462f6ec6-4346-4bed-8416-e7810b1cea6b)

The file works like this: modid:effect#colorOfEffect
For the modid:effect in this example is `lycanitesmobs:leech`
And for color I look the [Source of Lycanites Mobs](https://gitlab.com/Lycanite/LycanitesMobs/-/blob/community-minecraft-1.16.5/src/main/java/com/lycanitesmobs/core/Effects.java)