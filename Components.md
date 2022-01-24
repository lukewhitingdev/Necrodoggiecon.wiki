# CSpriteComponent

### Description
Creates a render sprite of a specific texture with functionality for sampling sprite-sheets and texture tiling.

### Include
#include "CSpriteComponent.h"

### Example
```c++
CSpriteComponent* sprite = AddComponent<CSpriteComponent>();
sprite->LoadTexture("Resources\\cursorSS.dds");
sprite->SetRenderRect(XMUINT2(16, 16));
sprite->SetSpriteSize(XMUINT2(64, 64));
sprite->ui = true;
```
## LoadTexture(...)
### Description
Loads the texture from a file. MUST use the .dds file type.

## SetRenderRect(...)
### Description
Used to resize the portion of the texture you want to display on the sprite in pixels.<br>
Use to set the size of a selection of a sprite sheet.

