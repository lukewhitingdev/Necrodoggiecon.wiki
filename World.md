

## LoadWorld
### Description
This function handles the file loading, reading in the file Index provided.
Once loaded, will automatically Build the navigation Grid.
### Example
```c++
CWorld::LoadWorld(0);
```



## GetTileByID
### Description
This function returns the Tile by the index provided. This is commonly used by the AI system.
### Example
```c++
CTile* tile = GetTileByID(50);
```


## GetAllWalkableTiles
### Description
Returns all tiles that can be walked on.
### Example
```c++
std::vector<CTile*> walkableList = GetAllWalkableTiles();
```


## GetAllObstacleTiles
### Description
Returns all tiles that can not be walked on.
### Example
```c++
std::vector<CTile*> unWalkableList = GetAllObstacleTiles();
```



## IndexToGrid
### Description
Converts and returns the provided Index to the equivalent Grid Position.
### Example
```c++
Vector3 pos = IndexToGrid(10);
```


## GridToIndex
### Description
Converts and returns the provided Grid Position to the index equivalent.
### Example
```c++
int index = GridToIndex(Vector3(1,2,0));
```


## BuildNavigationGrid
### Description
Rebuilds the current Navigation grid for the AI.
### Example
```c++
BuildNavigationGrid();
```



