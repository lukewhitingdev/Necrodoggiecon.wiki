
All functions are identical in usage between:
* Vector2
* Vector2I
* Vector3
* Vector3I

I variants (e.g. Vector3I) Are integer type vectors.

Only difference between Vector2s and Vector3s are the amount of components.
Vector2 consists of X/Y
Vector3 consists of X/Y/Z 


# Vector3

## Magnitude
### Description
Gets the magnitude of the Vector
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
float Mag = Pos.Magnitude();
```

## Dot
### Description
Gets the Dot of the vector
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
float Dot= Pos.Dot();
```

## DistanceTo
### Description
Gets the distance to the supplied vector
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
float Dot= Pos.DistanceTo(Vector(7,7,7));
```

## Normalize
### Description
Normalizes the Vector
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
float Norm = Pos.Normalize();
```

## Determinant
### Description
Gets the Determinant
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
float Det = Pos.Determinant();
```
## Lerp
### Description
Gets the Determinant
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
Vector3 Lerp = Pos.Lerp(Pos, Vector3(4,4,4), 0.0f);
```

## Truncate
### Description
Truncates the vector
### Example
```c++
Vector3 Pos = Vector3(5,5,5);
Pos.Truncate()
```
