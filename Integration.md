# Models
## Scripts
### `HexamapController.cs`
This script orchestrates the map generation process. From your settings, it will generate and render the map. This is the entrypoint of Hexamap 2. If you plan on modifying this asset for your own needs, reading this script will give you a good overview of how everything works together.

### `TileController.cs`
This script it automatically added to every tile by the asset when drawing them. It acts as a bridge between the pure model part of the asset and Unity3D component system.

## Section
`Section` is the top abstract class of `Map`, `Biome`, `Landform` and `Tile`. 

![image](https://github.com/BenHUET/hexamap2-wiki/assets/5278648/f7df57f3-4b65-42f3-a7a7-993379bdb6d9)

* `public ISet<Tile> Tiles` : the list of tiles belonging to this `Section` (red outline in the main demo scene)
* `public IEnumerable<Section> Children` : the list of `Section` belonging to this `Section`
* `public Section Parent` : the parent of this `Section` (null if this is a `Map`)
* `public HashSet<Tile> Borders` : the list of tiles constituting the border of the `Section` (pink outline in the main demo scene)

## Map (inherits `Section`)
* `public MapSettings Settings` : the top level settings object used to generate this map

## Biome (inherits `Section`)
* `public BiomeSettings Settings` : the settings object used to generate this biome

## Landform (inherits `Section`)
* `public LandformSettings Settings` : the settings object used to generate this landform

## Tile (inherits `Section`)
* `public Vector2Int Coordinates` : the coordinates of the tile (not the space coordinates of Unity3D)
* `public Dictionary<CompassPoint, Tile> Neighbours` : the neighbours of the tile. `CompassPoint` is an enum defined as `North, NorthEast, East...`
* `public TileController Controller` : the `MonoBehaviour` of the actual, rendered, Unity3D GameObject of this tile

# Logic

There is 2 demo scenes available showing how to integrate the generated map with your actual game logic (movement and pathfinding demo).