In Potion Ring Reforged 2.0, you hava possibility to create custom ring with modded effect.
This tutorial explain what to do!

First launch the game for generate configs files.
The mod have 2 configs files :
- potionring-common.toml (With one config for create slots ring (FORGE 1.16.5-1.19.4))
- potionring.txt (For create customs modded rings)

Inside potionring.txt you can look here :

![pr_config_empty](https://github.com/user-attachments/assets/c58df851-4e37-4c24-9f30-14ba2e16179d)

For example I add a Leech Ring with [Lycanites Mobs](https://www.curseforge.com/minecraft/mc-mods/lycanites-mobs) mod, resulting in :

![pr_config_withleech](https://github.com/user-attachments/assets/462f6ec6-4346-4bed-8416-e7810b1cea6b)

The file works like this: modid:effect#colorOfEffect
For the modid:effect in this example is `lycanitesmobs:leech`
And for color I look the [Source of Lycanites Mobs](https://gitlab.com/Lycanite/LycanitesMobs/-/blob/community-minecraft-1.16.5/src/main/java/com/lycanitesmobs/core/Effects.java)

![pr_example_color_effect_leech_lm](https://github.com/user-attachments/assets/175c7786-7638-49b8-8561-10a01ed0c9ec)

I copy `00FF99` and paste it in [HexaColor Website](https://www.mathsisfun.com/hexadecimal-decimal-colors.html) :

![hexaSite](https://github.com/user-attachments/assets/24cbdc7c-e2cb-4ea5-a0a4-5b8ec905d3a3)

I copy `65433` and paste it after `#` -> lycanitesmobs:leech#65433

But this requires an understanding of the code and digging through numerous files, and some mods have no public source.
For this use the command getColorEffect in game like `/potionring getColorEffect lycanitesmobs:leech`, resulting in :

![2025-03-15_14 37 30](https://github.com/user-attachments/assets/79f41b0f-64ed-4c81-8c7e-fead090aaff0)

It's the same result as in the code, click on green selection and when paste it you have the number 65433.
For finalise the creation, create a resource pack and data pack :
- Resource Pack (for Model and Lang Ring)
- Data Pack (for Tags and Recipes)

In resource pack create files :

assets/potionring/lang/en_us.json (For Language Ring) :
```
{
  "item.potionring.ring_of_leech": "Ring of Leech"
}
```

assets/potionring/models/item/ring_of_leech.json (For Model Ring (It's the same in all vanilla ring))
```
{
  "parent": "minecraft:item/generated",
  "textures": {
    "layer0": "potionring:item/gold_ring",
    "layer1": "potionring:item/gem_color",
    "layer2": "potionring:item/gem_light"
  }
}
```

And in data pack :

data/curios/tags/items/ring.json (Required for equip Ring) (IN 1.21+ the correct path is data/curios/tags/item/ring.json)
```
{
	"replace": "false",
	"values": [
	"potionring:ring_of_leech"]
}
```

data/curios/recipes/ring_of_leech.json (Optional, create recipes in datapack or with CraftTweaker)
```
{
  "type": "minecraft:crafting_shaped",
  "group": "rings",
  "pattern": [
    " # ",
    "#R#",
    " # "
  ],
  "key": {
    "#": {
      "item": "lycanitesmobs:cooked_chupacabra_meat"
    },
    "R": {
      "item": "potionring:potion_ring"
    }
  },
  "result": {
    "item": "potionring:ring_of_leech"
  }
}
```

This 2 examples in this :

[resourcepack_prexample.zip](https://github.com/user-attachments/files/19263033/resourcepack_prexample.zip)

[datapack_prexample.zip](https://github.com/user-attachments/files/19263034/datapack_prexample.zip)

Finally testing Ring in game : 

![2025-03-15_14 01 18](https://github.com/user-attachments/assets/cdb77205-8550-4e30-9281-3b756f697dd4)

![2025-03-15_14 01 11](https://github.com/user-attachments/assets/836e95ab-f048-4742-ae16-46630106963b)

![2025-03-15_14 01 28](https://github.com/user-attachments/assets/79f10494-017c-48f6-89d6-e53003a2de96)

It works !

For Modpack maker I recommend Paxi ([Forge](https://www.curseforge.com/minecraft/mc-mods/paxi) / [Fabric](https://www.curseforge.com/minecraft/mc-mods/paxi-fabric) / [NeoForge](https://www.curseforge.com/minecraft/mc-mods/paxi-neoforge)) for automatic adds