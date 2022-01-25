# CSpriteComponent

## Description
Creates a render sprite of a specific texture with functionality for sampling sprite-sheets and texture tiling.<br>
Contains a mesh, texture and material for rendering.

## Include
#include "CSpriteComponent.h"

## Example
```c++
CSpriteComponent* sprite = AddComponent<CSpriteComponent>();
sprite->LoadTexture("Resources\\cursorSS.dds");
sprite->SetRenderRect(XMUINT2(16, 16));
sprite->SetSpriteSize(XMUINT2(64, 64));
sprite->ui = true;
```

## LoadTexture
### Description
Loads the texture from a file. MUST use the .dds file type.

### Example
```c++
sprite->LoadTexture("Resources\\cursorSS.dds");
```

## LoadTextureWIC
### Description
Loads the texture from a file. MUST use BMP, JPEG, PNG, TIFF, GIF, or HD Photo file types

### Example
```c++
sprite->LoadTextureWIC("Resources\\guy.png");
```

## SetRenderRect
### Description
Used to resize the portion of the texture you want to display on the sprite in pixels.<br>
Use to set the size of a selection of a sprite sheet.

### Example
```c++
sprite->SetRenderRect(XMUINT2(16, 16));
```

## SetTextureOffset
### Description
The offset in pixels of where the sprite should start rendering in the texture.<br>
Use this for selecting a section of a sprite sheet.<br>
By default set to 0,0.

### Example
```c++
sprite->SetTextureOffset(XMFLOAT2(16, 32));
```

## SetSpriteSize
### Description
The size of the ingame sprite in pixels.<br>
Set automatically on texture load.

### Example
```c++
sprite->SetSpriteSize(XMUINT2(64, 64));
```

## SetTint
### Description
Tints the sprite away from it's original color.<br>
Positive values adds color to the image.<br>
Negative values subtract color from the sprite.

### Example
```c++
sprite->SetTint(XMFLOAT4(1, 0, 1, 1));
```

# CTextRenderComponent

## Description
Loads a sprite-sheet for the font and uses a vector of sprites to sample and display given text.

## Include
#include "CTextRenderComponent.h"

## Example
```c++
CTextRenderComponent* text = AddComponent<CTextRenderComponent>();
text->justification = TextJustification::Center;
text->SetPosition(0, -48, 0);
text->ui = true;
text->SetText("Text");
```

## SetFont
### Description
Loads the font sprite-sheet from the filepath.

### Example
```c++
text->LoadTexture("Resources\\font.dds");
```

## SetText
### Description
Sets the text to be displayed.

### Example
```c++
text->SetText("This is text.");
```

## SetReserveCount
### Description
Sets the minimum amount of sprites (characters) to be loaded in memory at any time.<br>
Lower values will use less memory but will require extra sprites to be created if number of characters to display exceeds the reserve.

### Example
```c++
text->SetReserveCount(24);
```

## SetJustification
### Description
Sets how the text will justified to the center of the component.<br>
Just look at justification in MS Word.

### Example
```c++
text->SetJustification(TextJustification::Center);
```

## SetCharacterSize
### Description
Sets how big in pixels the characters are from the sprite sheet.<br>
Simular to SetRenderRect of CSpriteComponent.

### Example
```c++
text->SetCharacterSize(XMUINT2(7, 7));
```

## SetCharacterDrawSize
### Description
Set the size of a character when drawn in pixels.

### Example
```c++
text->SetCharacterDrawSize(XMUINT2(14, 14));
```

## SetSpriteSheetColumnsCount
### Description
Set how many columns are in the font sprite sheet.<br>
If 16 characters across, put 16.

### Example
```c++
text->SetSpriteSheetColumnsCount(16);
```

# CAudioEmitterComponent

## Description
Emits a sound from the entities position.

## Include
#include "CAudioEmitterComponent.h"

## Example
```c++
CAudioEmitterComponent* audioEmitter = AddComponent<CAudioEmitterComponent>();
audioEmitter->Load("Path/To/Audio");	// Load audio.	
audioEmitter->SetRange(1000);		// Set range that the sound can be heard from.
audioEmitter->Play();			// Play the loaded audio.
audioEmitter->Stop();			// Stop the loaded audio if playing.
```

## Load
### Description
Loads the specified audio. <br>
**Supported file types**: .flac, .mp3, .wav, .ogg, .raw, .mp4.
### Example
```c++
audioEmitter->Load("Path/To/Audio");
```

## Set Range
### Description
Sets the range that the audio can be heard from.
### Example
```c++
audioEmitter->SetRange(1000);
```

## Play
### Description
Plays a loaded audio. Requires a audio to be loaded previously.
### Example
```c++
audioEmitter->Play();
```

## Stop
### Description
Stops a loaded audio. Requires a audio to be playing previously.
### Example
```c++
audioEmitter->Stop();
```