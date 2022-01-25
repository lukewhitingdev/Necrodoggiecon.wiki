# Input Manager

## Description
This system allows for the use of all keyboard and mouse inputs. When you want to access a key you need to first uses the namespace this allows for you access the class which then can get any key. Once the key is called it is converted into async code in order to use the Keystates.

Below is a example of using the system in order to move the player to the right
### Example
	if (Inputs::InputManager::IsKeyPressed(Inputs::InputManager::D))
		dynamic_cast<IInputable*>(GetCharacter())->PressedHorizontal(1, deltaTime);