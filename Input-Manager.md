# Input Manager

## Description
This system allows for the use of all keyboard and mouse inputs. When you want to access a key you need to first uses the namespace this allows for you access the class which then can get any key. Once the key is called it is converted into async code in order to use the Keystates.

Below is a example of using the system in order to move the player to the right
### Example
	if (Inputs::InputManager::IsKeyPressed(Inputs::InputManager::D))
		dynamic_cast<IInputable*>(GetCharacter())->PressedHorizontal(1, deltaTime);



# Keys 

## Description
This stores every keyboard input in a enum

### Example
		enum Keys
		{
			A = 0,
			B,
			C,
			D,
			E,
			F,....

     Inputs::InputManager::A

# Mouse

## Description
This stores every mouse input in a enum

### Example
		enum Mouse
		{
			LButton,
			RButton,
			MButton,
			MCOUNT
		};

     Inputs::InputManager::RButton


# Keycodes

## Description
This sets each of the keyboard inputs to its async key in a switch statement 

### Example
            switch (key)
		{
		default:
			Async = 0;
			break;
		case Keys::A:
			Async = 0x41;
			break;
		case Keys::B:
			Async = 0x42;
			break;

      if (GetAsyncKeyState(keyCodes(key)) < 0)

# SetMouse

## Description
This sets each of the mouse inputs to its async key in a switch statement 

### Example
            switch (mouse)
		{
		case Mouse::LButton:
			Async = 0x01;
			break;
		case Mouse::RButton:
			Async = 0x02;
			break;
		case Mouse::MButton:
			Async = 0x04;
			break;
		}

      (GetAsyncKeyState(SetMouse(mouse)) & 0x8000)

# IsKeyPressed

## Description

### Example


# IsKeyPressedDown

## Description

### Example


# IsKeyReleased

## Description

### Example


# IsMouseButtonPressed

## Description

### Example