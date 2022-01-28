# World

World primarily handles loading in the map and any entities within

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

# World_Editable

World_Editable Inherits from World and handles all world creation functions

## LoadWorld_Edit
### Description
Editor specific Load function. Loads the level and construct editor only resources required for standard operation.
### Example
```c++
CWorld_Editable::LoadWorld_Edit(0);
```

## SetOperationMode
### Description
Sets the current operation mode for the editor.
### Example
```c++
CWorld_Editable::SetOperationMode(EditOperationMode::Additive);
```
## QueueCell
### Description
Queues a cell position onto the editor. Once two cells are queued a operation is performed. 
Will not run if the queue is locked.
### Example
```c++
CWorld_Editable::QueueCell(Vector2(5,2));
```

## ToggleCellQueueLock
### Description
Locks the Queue based on the parameter input.
When the queue is locked, it will not receive any additional Cells on the queue
### Example
```c++
CWorld_Editable::ToggleCellQueueLock(false);
```

## ClearQueue
### Description
Clears the cell queue
### Example
```c++
CWorld_Editable::ClearQueue();
```
## PerformOperation
### Description
Performs an operation on the grid determined by the current operation mode.
Additive: Adds walls
Subtractive: Adds floors
### Example
```c++
CWorld_Editable::PerformOperation(Vector2(0,2), Vector2(5,5));
```

## PerformOperation_ClearSpace
### Description
Performs an operation and clears the entire grid. 
### Example
```c++
CWorld_Editable::PerformOperation_ClearSpace();
```

## SaveWorld
### Description
Stores the current open level to the specified Save slot
### Example
```c++
CWorld_Editable::SaveWorld(0);
```
## EditWorld
### Description
Code based edit function. Used to call level edit operations in code where required.
### Example
```c++
CWorld_Editable::EditWorld(0);
```
## NewWorld
### Description
Creates a blank new world at specified slot and generates operation resources.
### Example
```c++
CWorld_Editable::NewWorld(0);
```
## AdditiveBox
### Description
Creates walls between position A and B on the grid. 
Constructs them in a rectangular shape.
### Example
```c++
AdditiveBox(Vector2(5,5), Vector2(7,7));
```
## AdditiveBox_Scale
### Description
Creates walls that start at Position A and constructs them in a rectangular shape with the scale of B
### Example
```c++
AdditiveBox_Scale(Vector2(5,5), Vector2(7,7));
```


## SubtractiveBox
### Description
Creates Floors between position A and B on the grid. 
Constructs them in a rectangular shape.
### Example
```c++
SubtractiveBox(Vector2(5,5), Vector2(7,7));
```
## SubtractiveBox_Scale
### Description
Creates floors that start at Position A and constructs them in a rectangular shape with the scale of B
### Example
```c++
SubtractiveBox_Scale(Vector2(5,5), Vector2(7,7));
```

## ClearSpace
### Description
Clears the grid and sets all to be walls.
### Example
```c++
ClearSpace();
```
## BoxOperation
### Description
Performs a box operation, setting all tiles inside the box to be the type specified in the parameter
### Example
```c++
BoxOperation(Vector2(2,5), Vector2(5,5), 0);
```

## GenerateTileMap
### Description
Runs the generation algorithm and converts the base Walkable/Unwalkable data into the final tileset.
### Example
```c++
GenerateTileMap()
```

## SetCorner
### Description
Checks if the provided position should be considered a corner and applies the correct corner ID.
### Example
```c++
SetCorner(Vector2(5,5));
```

## IsFloorAdjacent
### Description
Checks whether the position supplied is adjacent to a floor.
### Example
```c++
IsFloorAdjacent(Vector2(5,5));
```
## IsTile
### Description
Checks whether the tile at supplied position is equal to the supplied TileID.
### Example
```c++
IsTile(Vector2(5,5));
```

## IsEdge
### Description
Checks whether the tile at supplied position is the equivalent to an Edge (This includes corners)
### Example
```c++
IsEdge(Vector2(5,5));
```

## FindAdjacents
### Description
Checks whether the tile at supplied position is Adjacent to the supplied ID.
Returns the direction to adjacent Tile.
1 = Positive Direction
-2 = Negative Direction
2 = Both Directions
### Example
```c++
Vector2 Adjacent = FindAdjacents(Vector2(5,5), CellType::Edge);
```
## FindAdjacentEdges
### Description
Works the same as FindAdjacents, but searches for Edge equivalent tiles only(Includes corners)
### Example
```c++
Vector2 Adjacent = FindAdjacentEdges(Vector2(5,5));
```
## FindFloorAdjacentDiagonal
### Description
Finds and returns the direction of a diagonal adjacent. Returns the first result

### Example
```c++
Vector2 Adjacent = FindFloorAdjacentDiagonal(Vector2(5,5));
```
