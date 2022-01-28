#CTile
Inherits from CEntity

## ChangeTileID
### Description
Changes the tile's ID and updates the corresponding values (Walkable State, Sprite)
### Example
```c++
CTile* Tile->ChangeTileID(CellID::W_NW);
CTile* Tile->ChangeTileID(5);
```

## GetTileID
### Description
returns the tile ID
### Example
```c++
int ID = GetTileID();
```

## GetConnectedTiles
### Description
Returns a vector of integers that contains the ID's of all adjacent Tiles
### Example
```c++
std::vector<int> IDList = GetConnectedTiles();
```
## AddConnectedTile
### Description
Adds a tile ID to the connected tile list
### Example
```c++
AddConnectedTile(5);
```

## AddConnectedTile
### Description
Adds a tile ID to the connected tile list
### Example
```c++
AddConnectedTile(5);
```

## SetRenderData
### Description
Sets the render data. X/Y paramters refer to the position on the sprite sheet
### Example
```c++
SetRenderData(1,1);
```
