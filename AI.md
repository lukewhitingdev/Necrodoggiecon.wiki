# Description
Artificial Intelligence.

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