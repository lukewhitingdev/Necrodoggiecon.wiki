
```c++
SetRotationSpeed(0.05f);
```
## LoadWorld

| Function Name| Parameters  | Parameter Usage| Example |
| :---         |    :----:   |          ---: |   ---: |
| void LoadWorld | int | Determines which level to load from file.|
```c++ 
CWorld::LoadWorld(0);``` 
|

This function handles the file loading, reading in the file Index provided.
Once loaded, will automatically Build the navigation Grid.

## GetTileByID

| Function Name| Parameters  | Parameter Usage|
| :---         |    :----:   |          ---: |
| CTile* GetTileByID| int | Determines which tile to retrieve from the grid. This is in array index format|

This function returns the Tile by the index provided. This is commonly used by the AI system.

## GetAllWalkableTiles

| Function Name| Parameters  | Parameter Usage|
| :---         |    :----:   |          ---: |
| std::vector<CTile*> GetAllWalkableTiles| None | None |

Returns all tiles that can be walked on.

## GetAllObstacleTiles

| Function Name| Parameters  | Parameter Usage|
| :---         |    :----:   |          ---: |
| std::vector<CTile*> GetAllWalkableTiles| None | None |

Returns all tiles that can not be walked on.

##IndexToGrid

| Function Name| Parameters  | Parameter Usage|
| :---         |    :----:   |          ---: |
| Vector3 IndexToGrid| int| Index determines position in grid array |

Converts and returns the provided Index to the equivalent Grid Position.

##IndexToGrid

| Function Name| Parameters  | Parameter Usage|
| :---         |    :----:   |          ---: |
| int IndexToGrid| Vector3| Position determines location in grid space |

Converts and returns the provided Grid Position to the index equivalent.

##BuildNavigationGrid

| Function Name| Parameters  | Parameter Usage|
| :---         |    :----:   |          ---: |
| void BuildNavigationGrid| None |  None|

Rebuilds the current Navigation grid for the AI.





