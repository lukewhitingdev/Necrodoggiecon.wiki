# Description
Base AI Character

# AIController

## SetRotationSpeed
### Description
Sets the rotation speed of the AI when it is searching for the player. Default is 0.01f.
### Example
```c++
SetRotationSpeed(0.05f);
```

## SetSearchTime
### Description
Sets the time is takes for the AI to search for the player when it loses sight of the player. Default is 5.0f.
### Example
```c++
SetSearchTime(10.0f);
```

## SetHealth
### Description
Sets the health for the AI in terms of hits to die. Default is 2.0f.
### Example
```c++
SetHealth(3.0f);
```

## SetSpeed
### Description
Sets the maximum movement speed for the AI. Default is 100.0f.
### Example
```c++
SetSpeed(150.0f);
```

## SetMass
### Description
Sets the mass for the AI that is used in calculating the movement so a larger mass will slow down the enemy movement and create a larger turning circle. Default is 10.0f.
### Example
```c++
SetMass(15.0f);
```

## SetRange
### Description
Sets the range for the AI to see/hear the player. Default is 400.0f.
### Example
```c++
SetRange(450.0f);
```

## SetViewAngle
### Description
Sets the viewing angle for the AI to see the player. e.g. 45.0f is a 45 degree angle from each side of the heading direction. Default is 45.0f.
### Example
```c++
SetViewAngle(90.0f);
```

## SetWidth
### Description
Sets the width in pixels for the bounding box when checking for collisions. Default is 128.0f.
### Example
```c++
SetWidth(64.0f);
```

## SetHeight
### Description
Sets the height in pixels for the bounding box when checking for collisions. Default is 128.0f.
### Example
```c++
SetHeight(64.0f);
```

## Movement(float deltaTime)
### Description
Calculate the movement for the AI using acceleration, force, mass and velocity.
### Example
```c++
Movement(deltaTime);
```

## CollisionAvoidance
### Description
Finds the closest obstacle and calculates the vector to avoid it.
### Example
```c++
CollisionAvoidance();
```

## CanSee(float posOfObject)
### Description
Determines whether the passed in position is in view and returns true/false.
### Example
```c++
CanSee(player->GetPosition());
```

## SetPatrolNodes(std::vector<PatrolNode*> nodes, std::vector<CTile*> waypoints)
### Description
Initialize the patrol nodes and waypoints using the vectors passed in.
### Example
```c++
SetPatrolNodes(patrolPoints, tiles);
```

## FindClosestPatrolNode()
### Description
Finds the closest patrol node to the AI.
### Example
```c++
currentPatrolNode = FindClosestPatrolNode();
```

## StateMachine(float deltaTime)
### Description
Calls the relevant function based on the current state of the AI.
### Example
```c++
StateMachine(deltaTime);
```

## Patrolling()
### Description
Moves the direction of the character towards the next point in the path to the current patrol point.
### Example
```c++
Patrolling();
```

## SearchForPlayer()
### Description
Spin on the spot trying to find the player.
### Example
```c++
SearchForPlayer();
```

## ChasePlayer(testCharacter* player)
### Description
Seek towards the player and if it gets close then clart it. To be overriden by the melee and ranged AIs in the future.
### Example
```c++
ChasePlayer(playerToChase);
```

## AttackPlayer(testCharacter* player)
### Description
Destroys the player off the face of this virtual plane and then go back to pathfinding.
### Example
```c++
AttackPlayer(player);
```

## Seek(Vector3 TargetPos)
### Description
Returns the velocity change needed to reach the target position.
### Example
```c++
Seek(player->GetPosition());
```

## SetPath(WaypointNode* goalWaypoint)
### Description
Sets the path between the closest waypoint to the AI and the closest waypoint to the waypoint node passed in.
### Example
```c++
SetPath(currentPatrolNode->closestWaypoint);
```

## CalculatePath(WaypointNode* start, WaypointNode* goal)
### Description
A* algorithm to find the list of waypoints to get from the start node to the target node.
### Example
```c++
CalculatePath(closestWaypoint, goalWaypoint);
```

## CalculateCost(WaypointNode * from, WaypointNode* to)
### Description
Calculate the manhatten distance between two points. Returns a float value.
### Example
```c++
current->gCost = CalculateCost(current, start);
```

## ResetNodes()
### Description
Reset the nodes g and h cost to be a large number.
### Example
```c++
ResetNodes();
```

## DeleteNodes()
### Description
Clear all the nodes.
### Example
```c++
DeleteNodes();
```