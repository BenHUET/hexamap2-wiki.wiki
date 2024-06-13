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

Be careful with this type of landform, even more if you target mobile, this can easily increase map generation time.

### Landform Type Random Points
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/e64409ed-68fc-4774-a598-645ae57150e1)

This type of landform will pick random tiles on the map. Enable the `Use Exact Size` checkbox if you need to precisely control how many you want.

## Prefab Type

After generating the map, the asset will render it. This section lets you configure how the asset should pick and use your prefabs.

### Prefab Type Constant
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/456b419e-398c-45af-b5c6-d8114917a000)

The tiles belonging to this landform will be rendered as the prefab specified in the `Constant` field. You can chose to randomize the orientation for every tiles or not using the `Rotation` dropdown.

### Prefab Type Random
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/1c121561-f4c2-4bcb-aba9-6afc6ab82e97)

Using an array of prefabs, Hexamap 2 will pick one a random when drawing the tiles belonging to this landform.

Tip : you can weight your prefab by specifying them multiple times. Example : 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/88f154e7-6d4f-433d-9576-ae5268860977)

In this case, the "01" prefab is specified 3 times, it will (statistically) appear more often than "02" and "03" combined.

### Prefab Type Neighbour Aware
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/8ce1296d-25a2-4abb-ae74-5b4eb67d8be9)

This is similar to the built-in Unity 2D tilemap system that let you specify a sprite for a tile based on its neighbours. 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/b7e6d4a9-d067-4132-b855-30a61a58b360)

In the image above, the specified prefab will be used only if it has a tile of the same type at the North and at the South. The rotation is done automatically by the asset so this prefab will also be used if it is North-West and South-East for example. 

The code "100100" represents the rule. Each digit is the type of a neighbour starting from North and going clockwise. For example in this case :
* 1 - North - Same type
* 0 - North-East - Not this type
* 0 - South-East - Not this type
* 1 - South - Same type
* 0 - South-West - Not this type
* 0 - North-West - Not this type

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/5fb9a04a-a31d-416a-84c1-7fda53ea953c)

Tip 1:
You can specify multiple prefabs, the asset will pick one of them randomly. 
Example : 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/c80fb9f6-f7dd-4555-aec4-d81e7a4d708e)

Enabling the checkbox `None as this` will let the asset considers the absence of a neighbour (border of the map) as if it was a neighbour of the same type. There is a demo available to quickly understand what it does.

The `Guess` button will be greyed out until you specify a prefab anywhere below. Then by clicking it, you can let Hexamap 2 try to guess what prefab goes where. For this to work, all your prefabs for this landform should be in the same directory and their names must contain the rule (like `100100`). If multiple prefabs match a rule, all of them will be added.

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/165c2b79-de06-49c4-8b52-9f9d0718c8eb)

# Post Processing
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/900b85e0-4fc7-4e8c-9287-bdb219b5cecf)

Post processors are small scripts, run after the map has been generated, made to refine the map. All of them are covered by a demo visually showing what they do.

## Post Processing Fill
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/ee4d4989-b3f8-4717-8a4b-194e31bdf7ac)
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/aee99240-f85d-4080-9bf4-4cba193b5feb)

## Post Processing Remove
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/77728f67-06cd-4f38-a45b-0cf5d482efea)
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/242d2c4f-bb0f-43b6-855a-dd4190dddf83)

## Post Processing Merge
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/f6cc0a02-8780-44f1-8afe-3113a6136e4b)
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/4b4bcaf3-1778-42e3-95d8-7c1e45f32d61)

## Post Processing Contiguous Landform
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/eb8dadcb-b1ae-4a31-aa35-73ba1d1bfe35)
![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/c7de9fe1-cf2a-4d35-9139-bda4b60532c8)






