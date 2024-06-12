# General Settings
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/444bbea3-6485-4d71-a7c5-3fb95a90b383)

## Seeding
Hexamap 2 uses seeds to generate maps, meaning the same settings with the same seed will always result in the same map. You can either enable the `Random Seed` checkbox to generate a different map every time or specify a fixed seed with the `Seed` (int) field.

## Tile Bounds (optional)
To correctly position actual tiles (your prefabs) in space, the asset has to know their sizes. You can leave this field empty if none of your prefabs are bigger than their tile bases. 

Example : on the following image, the base is the largest part of the prefab (the plants do not go beyond the hexagonal base) and would work fine when leaving the `Tile Bounds` field empty.

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/de906bcc-ebb2-42e3-9585-64a4dbec61cc)

In the next image, the bounds of the tile is not defined by the hexagonal base since the rocks are going beyond. 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/916cdc3f-5d6c-40aa-aee7-c6ee039b9459)

In this case, the `Tile Bounds` field must be provided with a prefab representing the tile base like below.

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/aeb0fb32-f794-4df4-983f-cb6faaf996d5)

## Tile Padding
The padding in between prefabs in space. From `0` to 1, `0` meaning no padding and `1` meaning the size of a tile. See the following example where on the left padding is `0` and on the right, padding is `0.2` : 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/c1012234-d08d-4a93-a4ec-e88878ea38aa)

## Map Shape
Let the asset pick a random map shape every time a new map is generated or specified a fixed one yourself from :
* Circle (not great for small maps as drawing circles with hexagons is tricky)
* Hexagonal
* Square
* Random (might contains holes)

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/b84df01b-4187-4c9b-a909-753ed2889c78)

# Noise Settings
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/910a8603-2197-439b-9c84-5b5a20af257d)

Noises are useful to generate convincing landforms like forest, mountains or lakes. In this section of the settings, you can configure these noises that you will be able to provide later when creating landforms. 

Supported noise types :
* Value (+ fractal)
* Perlin (+ fractal)
* Simplex (+ fractal)
* Cellular
* White noise
* Cubic (+ fractal)

Enable the `Show Preview` checkbox to preview the resulting noise. This preview is only to give you a quick reference, it won't exactly be the same noise once the map is generated.

# Biomes
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/7f565578-093f-4486-b710-1d086a46f60a)

The `Min. tile count` let you specify the minimum number of tiles you want for a biome. The generated biome will probably be a bit bigger as Hexamap 2 has to make it fit into the map shape.

# Landforms
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/2560850c-6f90-4747-bc8d-db38c4f2e436)

This section let you configure the landforms of a biome. Note that landforms are generated sequentially from top to bottom and will override each other. For example, if your last landform is of type "Uniform", this is the only thing you will get as a result. 

Order is also important for some type of landforms like "Pathfinder". In this case, this landform will be generated **before** the bushes one and so you can't select it.

Please check the main demo scene to get an example of the landforms' order.

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/e60c373e-61d5-4fa7-9f4e-e25b63ecadbe)

## Landform Name
This field is useful for you to make it easier to navigate but the name will also be used elsewhere in the inspector so I recommend you give each landforms a distinctive name.

## Landform Type
### Landform Type Uniform
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/604edb18-c3b1-4acf-88f7-405d45db07be)

This type of landform will fill the whole map.

### Landform Type Noise
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/4f2a0a10-3e91-4452-9f6c-2ec23dfc0a6c)

Generate a landform based on a noise group. 

Tip : you can reuse noise groups to "stack" landforms. For example if you want to have high peaks surrounded by mountains, you can generate something like : 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/233b0759-e215-4226-83ad-82ddd884c869)

Both landforms are using the same noise group, the mountains are slightly bigger than the peaks and peaks, as it is generated later, will override some of the mountains.

### Landform Type Pathfinder
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/44282e3c-fd80-4b5e-b5c9-0c62be3d0b8c)

This landform uses the A* algorithm to connect landforms together. Useful for rivers or roads for example. Enabling the `Connect Everything` checkbox ensures every landforms you are trying to connect are connected (unless obstacles).

The `Random weight` field let you input a value between `0` and `20` basically letting you decide the "efficiency" of the A* algorithm. At `0`, A* will give you the shortest path (good for roads) and at `20` the path will be far less straight but look more natural (good for rivers).

### Landform Type Random Points
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/e64409ed-68fc-4774-a598-645ae57150e1)

This type of landform will pick random tiles on the map. Enable the `Use Exact Size` checkbox if you need to precisely control how many you want.

## Prefab Type





