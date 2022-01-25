# Engine
## Description
Top level engine class that has basic functions for interface with the game.

## Entities

### Create Entity
#### Description
Creates a entity to be updated in the engine. Can be created with any class that inherits from the CEntity base class.
#### Example
```c++
MyEntityClass* entity = Engine::CreateEntity<MyEntityClass>();
```

### Destroy Entity
#### Description
Destroys an entity that is present in the engine.
#### Example
```c++
Engine::DestroyEntity(entity);
```

# CEntity
### Description
Entities exist within the world as they have a world position. They can also be occupied by CComponents which can have varied functionality depending on the component.

### Basic Instantiation
```c++
#pragma once
#include "CEntity.h"

class MyEntityClass : public CEntity
{
public:
	MyEntityClass();
	virtual void Update(float deltaTime) override;
	virtual ~MyEntityClass();
};
```

When you create a new class that inherits from CEntity, you MUST override the Update function.<br>
This is because the CEntity Update is pure virtual.

To give a entity custom functionality code can be written in the update() virtual function of the child class. <br>
For Example to make a entity draw a sprite:
### Example Custom Behaviour
```c++
MyEntityClass::MyEntityClass()
{
	sprite = AddComponent<CSpriteComponent>();
	sprite->LoadTexture(L"Resources\\landscape.dds");
	sprite->SetRenderRect(XMUINT2(sprite->GetRenderRect().x * 2, sprite->GetRenderRect().y * 2));
	sprite->spriteSize = XMUINT2(sprite->spriteSize.x * 2, sprite->spriteSize.y * 2);
}
```
```c++
void MyEntityClass::Update(float deltaTime)
{
    rotation += ((2 * rotDir) - 1) * deltaTime;
}
```

# CComponents
### Description
Components can occupy CEntities to give them extra functionality.

Example Components Include:
* Sprite Component
* Audio Component
* Collision Component
* Camera Component

### Basic Instantiation
```c++
#pragma once
#include "CComponent.h"

class MyComponentClass : public CComponent
{
public:
	MyComponentClass();
	virtual void Update(float deltaTime) override;
	virtual void Draw(ID3D11DeviceContext* context, const XMFLOAT4X4& parentMat, ConstantBuffer cb, ID3D11Buffer* constantBuffer) override;
	virtual ~MyComponentClass();
};
```

When you create a new class that inherits from CComponent, you MUST override the Update AND Draw functions.<br>
This is because the CEntity Update and Draw are both pure virtual.

By default, shouldDraw variable is set to FALSE and a new component will not draw.<br>
Set shouldDraw to TRUE to enable Draw function.

### Example Custom Behaviour
```c++
// (Inside base class)
virtual void Draw(struct ID3D11DeviceContext* context, const XMFLOAT4X4& parentMat, ConstantBuffer cb, ID3D11Buffer* constantBuffer) override;

// (Inside child class)
void CSpriteComponent::Draw(ID3D11DeviceContext* context, const XMFLOAT4X4& parentMat, ConstantBuffer cb, ID3D11Buffer* constantBuffer)
{
	if (texture == nullptr || !texture->loaded)	//change to texture valid check
	{
		Debug::LogError("Texture not loaded for CSpriteComponent.");
		return;
	}

	XMFLOAT4X4 compWorld = GetTransform();
	XMMATRIX mGO2 = XMLoadFloat4x4(&compWorld) * XMLoadFloat4x4(&parentMat);

	cb.mWorld = XMMatrixTranspose(mGO2);
	cb.vOutputColor = XMFLOAT4(1, 0, 1, 1);

	if (ui)
	{
		cb.mView = XMMatrixIdentity();
		cb.mProjection = XMMatrixTranspose(Engine::projMatrixUI);
	}

	Engine::deviceContext->UpdateSubresource(constantBuffer, 0, nullptr, &cb, 0, 0);

	// Set vertex buffer
	UINT stride = sizeof(SimpleVertex);
	UINT offset = 0;
	Engine::deviceContext->IASetVertexBuffers(0, 1, &mesh->vertexBuffer, &stride, &offset);

	// Set index buffer
	Engine::deviceContext->IASetIndexBuffer(mesh->indexBuffer, DXGI_FORMAT_R16_UINT, 0);

	Engine::deviceContext->PSSetConstantBuffers(1, 1, &material->materialConstantBuffer);

	context->PSSetShaderResources(0, 1, &texture->textureResourceView);
	context->PSSetSamplers(0, 1, &texture->samplerLinear);
	
	context->DrawIndexed(6, 0, 0);
}
```

## AddComponent
### Description
Adds a component of type specified to an entity.<br>
This should be called inside the constructor of the parent entity.

### Examples
```c++
MyEntityClass::MyEntityClass()
{
	sprite = AddComponent<CSpriteComponent>();
}
```
Or
```c++
CEntity* entity = Engine::CreateEntity<CEntity>();
entity->AddComponent<CComponent>();
```

## RemoveComponent
### Description
Removes a component from an entity.

### Examples
```c++
MyEntityClass::MyEntityClass()
{
	sprite = AddComponent<CSpriteComponent>();
        RemoveComponent(sprite);
}
```
Or
```c++
CEntity* entity = Engine::CreateEntity<CEntity>();
CComponent* component = entity->AddComponent<CComponent>();
entity->RemoveComponent(component);
```

## UI Functionality
### Description
All components come with functionality for being projected in screen space instead of world space.<br>
To enable screen space projection, set "ui" variable to true;

### Example
```c++
text2 = AddComponent<CTextRenderComponent>();
text2->SetPosition(-625, -326, 0);
text2->SetAnchor(XMFLOAT2(0, 1));
text2->ui = true;
```

## SetAnchor (UI ONLY)
### Description
Sets the region of the screen a UI element will be "anchored" to.<br>
{0,0} - top left, {1,1} - bottom right.<br>
Used for making UI elements stick to the edge of the screen when the window is resized.

### Example
```c++
text2->SetAnchor(XMFLOAT2(0, 1));
```