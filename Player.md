# CCharacter
## Description
Base class used for player characters, can also be utilised for other character types too.

## Functions

### OnTakeDamage
#### Description
Function that is called when damage is being applied to the character. Can be overriden to add custom functionality.
#### Example
```c++
void OnTakeDamage(float damageAmount, CEntity* damageCauser)
{
      health--;
}
```

### AddVerticalMovement
#### Description
Function that will move the character vertically.
#### Example
```c++
void Update(float deltaTime)
{
      AddVerticalMovement(1, speed, deltaTime); //Moves character up
}
```
### AddHorizontalMovement
#### Description
Function that will move the character horizontally.
#### Example
```c++
void Update(float deltaTime)
{
      AddHorizontalMovement(1, speed, deltaTime); //Moves character right
}
```

# CPlayerController
## Description
Optional class used to pass input to a character. Makes swapping the controlled character at runtime easier.

## Functions
### GetCharacter
#### Description
Will return the currently possessed character;
#### Example
```c++
void Update(float deltaTime)
{
      GetCharacter()->Foo();
}
```
### HandleInput
#### Description
Virtual function used to handle input
#### Example
```c++
void HandleInput(float deltaTime)
{
      if (Inputs::InputManager::IsKeyPressed(Inputs::InputManager::D))
		GetCharacter()->Foo();
}
```
### Possess
#### Description
Makes the controller possess a new character
#### Example
```c++
if (Inputs::InputManager::IsKeyPressed(Inputs::InputManager::E))
		Possess(newCharacter);
```
### Unpossess
#### Description
Makes the controller unpossess the current character
#### Example
```c++
if (Inputs::InputManager::IsKeyPressed(Inputs::InputManager::E))
	Unpossess();
```
### OnPossess
#### Description
Overridable function called when the controller possesses a new character.
#### Example
```c++
void OnPossess()
{
     //Do Custom Things
}
```
### OnUnpossess
#### Description
Overridable function called when the controller unpossesses a character
#### Example
```c++
void OnUnp### # ossess()
{
     //Do Custom Things
}
```
