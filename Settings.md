# General Settings

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/444bbea3-6485-4d71-a7c5-3fb95a90b383)

# Seeding
Hexamap 2 uses seeds to generate maps, meaning the same settings with the same seed will always result in the same map. You can either enable the `Random Seed` checkbox to generate a different map every time or specify a fixed seed with the `Seed` (int) field.

# Tile Bounds (optional)
To correctly position actual tiles (your prefabs) in space, the asset has to know their sizes. You can leave this field empty if none of your prefabs are bigger than their tile bases. 

Example : on the following image, the base is the largest part of the prefab (the plants do not go beyond the hexagonal base) and would work fine when leaving the `Tile Bounds` field empty.

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/de906bcc-ebb2-42e3-9585-64a4dbec61cc)

In the next image, the bounds of the tile is not defined by the hexagonal base since the rocks are going beyond. 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/916cdc3f-5d6c-40aa-aee7-c6ee039b9459)

In this case, the `Tile Bounds` field must be provided with a prefab representing the tile base like below.

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/aeb0fb32-f794-4df4-983f-cb6faaf996d5)






