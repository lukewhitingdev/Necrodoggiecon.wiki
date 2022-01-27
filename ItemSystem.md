# ItemDatabase
## Description
Class that stores all created ItemData.

## Functions

### GetItemFromID
#### Description
Returns the item with the passed in ID.
#### Example
```c++
Class::Constructor()
{
      itemData = ItemDatabase::GetItemFromID(id);
}
```

### CreateEquippedItemFromID
#### Description
Creates a new EquippedItem from the given ID and returns it.
#### Example
```c++
CEntity::CEntity()
{
     equippedItem = ItemDatabase::CreateEquippedItemFromID(id, this)
}
```

### CreateDroppedItemFromID
#### Description
Creates a new DroppedItem from the given ID and returns it.
#### Example
```c++
Class::Constructor()
{
     droppedItem= ItemDatabase::CreateDroppedItemFromID(id)
}
```

### AddToMap
#### Description
Adds new ItemData to the database. Should not need to be called as the data should be added when the ItemData is created.

# ItemData
## Description
Struct that stores data relevant to specific items. Also contains function that defines how to create an Item from this data.
## Functions

### CreateItem
#### Description
Returns an equipped item created from the ItemData.
#### Example
```c++
CEquippedItem* ItemDatabase::CreateEquippedItemFromID(int id, CEntity* owner)
{
        ItemData* data = GetItemFromID(id);

	if (data == nullptr)
		return nullptr;

	CEquippedItem* item = data->CreateItem();
	item->Initialise(id, owner);
	return item;
}
```

# CEquippedItem
## Description
Base class for equipped items. 
## Functions

### GetSpriteComponent
#### Description
Returns the objects CSpriteComponent.

### GetItemID
#### Description
Returns the objects itemID.

### GetOwner
#### Description
Returns the objects owner.

### GetItemData
#### Description
Returns the objects ItemData.

### Initialise
#### Description
Virtual function used to initialise data on the equipped item. Automatically called when creating an item using the ItemDatabase.
#### Example
```c++
void CEquippedItem::Initialise(int id, CEntity* newOwner)
{
     owner = newOwner;
     //Other things
}
```

### Equip
#### Description
Virtual function used to add custom functionality when an item is equipped
#### Example
```c++
void CEquippedItem::Equip()
{
     //Do Things
}
```

### Unequip
#### Description
Virtual function used to add custom functionality when an item is unequipped
#### Example
```c++
void CEquippedItem::Unequip()
{
     //Do Things
}
```

### Drop
#### Description
Function that is called when dropping an item. Can be overriden to add custom functionality.
#### Example
```c++
void testController::HandleInput(float deltaTime)
{
     if (Inputs::InputManager::IsKeyPressedDown(Inputs::InputManager::G))
          equippedItem->Drop();
}
```

# CDroppedItem
## Description
Base class for dropped items.
## Functions

### OnEquip
#### Description
Creates an equipped item from this items data and assigns the passed in entity as the equipped items owner.
#### Example
```c++
void testCharacter::PressedInteract()
{
	if (droppedItem == nullptr) return;

	equippedItem = droppedItem->OnEquip(this);
	Engine::DestroyEntity(droppedItem);
	droppedItem = nullptr;
}
```

### GetID
#### Description
Returns the objects itemID

### Initialise
#### Description
Virtual function used to initialise data on the dropped item. Automatically called when creating an item using the ItemDatabase.
#### Example
```c++
void CDroppedItem::Initialise(int id)
{
	itemID = id;
}
```