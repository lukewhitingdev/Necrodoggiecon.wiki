# **Description**
This system initiates a collider on an Entity and checks collision on this Entity.

# Include
```c++
#include "Utility/CollisionManager/CollisionComponent.h"
```

# Initialise Collider
### Description
Initialise the colComponent variable with a custom name used to check against in HasCollided logic<br>
### Example
```c++
colComponent = new CollisionComponent("Character 1");
```
# Should Move
### Description 
A variable that enables collision detection on this entity. If set to **false**, other entities can collide with it but will not be considered to be causing a collision.<br>
If two entities overlap, and neither have shouldMove set to **true**, no collision will be reported.
### Example
```c++
ExampleEntity->shouldMove = true;
```
# Set Position
### Description
Sets the origin point of the bounding volume. This will normally be the origin of the entity itself.
### Example
If the position of the entity will not change put following after initialising colComponent<br>
Else, if the position of the entity will change, put inside custom entities Update() function <br>
```c++
colComponent->SetPosition(GetPosition());
```
# Set Collider
### Description
Sets the type and size of the bounding volume. Has 2 overloads depending on parameters used.
### Example
#### Bounding Circle Overload
```c++
colComponent->SetCollider([float radius]);
```
#### Bounding Box Overload
```c++
colComponent->SetCollider([float width], [float height]);
```
# Get Name
### Description
Returns the name that is set to the collider when it is initialised in the custom entity class
### Example
```c++
colComponent->GetName();
```
### Returns
**String** with the name set on the collider
# Has Collided
### Description
Overload function used in custom entities for custom logic once a collision has occurred
### Example
#### Custom Entity Header
```c++
virtual void HasCollided(CollisionComponent* collidedObject);
```
#### Custom Entity cpp
```c++
void TestCharacter::HasCollided(CollisionComponent* collidedObject)
{
	if (collidedObject.GetName() == "Wall")
		return true;
}
```

***
# Basic Setup With Bounding Box
## Custom Entity Constructor
```c++
colComponent = new CollisionComponent("Example Collider");
colComponent->SetPosition(GetPosition());
```
## main.cpp
```c++
ExampleCharacter* character1 = Engine::CreateEntity<ExampleCharacter>();
character1->colComponent->SetCollider(128.0f, 128.0f);
character1->shouldMove = true;
```
***