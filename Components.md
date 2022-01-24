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

