# Engine
## Description
Top level engine class that has basic functions for interface with the game.

## Entities

### Create Entity
#### Description
Creates a entity to be updated in the engine. Can be created with any class that inherits from the CEntity base class.
#### Example
```c++
EntityClass* entity = Engine::CreateEntity<EntityClass>();
```

### Destroy Entity
#### Description
Destroys an entity that is present in the engine.
#### Example
```c++
Engine::DestroyEntity(entity);
```

<br> <br>
# CEntity
### Description
Entities exist within the world as they have a world position. They can also be occupied by CComponents which can have varied functionality depending on the component.

### Example Instanciation
```c++
class GameEntity : public CEntity {}
```

To give a entity custom functionality code can be written in the update() virtual function of the child class. <br>
For Example to make a entity draw a sprite:
### Example Custom Behaviour
```c++
GameEntity::TestClass()
{
	sprite = AddComponent<CSpriteComponent>();
	sprite->LoadTexture(L"Resources\\landscape.dds");
	sprite->SetRenderRect(XMUINT2(sprite->GetRenderRect().x * 2, sprite->GetRenderRect().y * 2));
	sprite->spriteSize = XMUINT2(sprite->spriteSize.x * 2, sprite->spriteSize.y * 2);
}
```
```c++
void GameEntity::Update(float deltaTime)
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

### Example Instanciation
```c++
class CSpriteComponent : public CComponent {}
```

### Example Custom Behaviour
```c++

// (Inside base class)
virtual void Draw(struct ID3D11DeviceContext* context) = 0;

// (Inside child class)
void CSpriteComponent::Draw(ID3D11DeviceContext* context)
{
	// Set vertex buffer
	UINT stride = sizeof(SimpleVertex);
	UINT offset = 0;
	Engine::deviceContext->IASetVertexBuffers(0, 1, &mesh->vertexBuffer, &stride, &offset);

	// Set index buffer
	Engine::deviceContext->IASetIndexBuffer(mesh->indexBuffer, DXGI_FORMAT_R16_UINT, 0);

	// Set primitive topology
	Engine::deviceContext->IASetPrimitiveTopology(D3D11_PRIMITIVE_TOPOLOGY_TRIANGLELIST);
	Engine::deviceContext->PSSetConstantBuffers(1, 1, &texture->materialConstantBuffer);
	context->PSSetShaderResources(0, 1, &texture->textureResourceView);
	context->PSSetSamplers(0, 1, &texture->samplerLinear);
	context->DrawIndexed(6, 0, 0);
}
```

## AddComponent
### Description
Adds a component of type specified to an entity.

### Examples
```c++
CEntity* entity = Engine::CreateEntity();
entity->AddComponent<CComponent>();
```

## RemoveComponent
### Description
Removes a component from an entity.

### Examples
```c++
CEntity* entity = Engine::CreateEntity();
CComponent* component = entity->AddComponent<CComponent>();
entity->RemoveComponent(component);
```