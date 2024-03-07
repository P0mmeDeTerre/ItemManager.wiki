Welcome to the ItemManager wiki!

# Setup component

## Add ItemManager component

Click on the "Add" button and search for `ItemManager`. Then click on it to add the component to your actor.

![AddComponent](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/66f9310d-c247-4f8c-bff9-230b4e70a74c)

---

## Settings

You can change few settings on the component,
Click on the `ItemManager` component in your actor Components window and look at the "Item Manager" section in the "Details" window.

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/2586ed86-e39e-4a6e-9d2e-7e75c8bb247a)

### Loop Switching 
* If enabled, the items will indefinitely pass through all items.

### Add Empty Item By Default
* If enabled, an empty item will be add and the `ItemManager` will be able to switch on this item.

### Allows Duplicates
* If enabled, the `ItemManager` will allows to collect same item multiple times.

### Item Limit
* Set the max number of item. If set to 0, this unctionality will be disabled

---

## Events

There are multiple events you can add in your actor, you can add them by going into the "Details" window of your `ItemManager` component and by clicking on the "+" button next to the event name.

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/08264867-7694-4987-acab-ea71efff73e2)

### On Switch Item
* Called when switching item has been done successfully.


### Failed To Switch Item
* Called when the item manager failed to switch item. This event return error code.

- 1.Invalid Item.
- 2.Try to switch on the same item.
- 3.Item is switching


### On Spawned Item
* Called when item 'spawn' when switched (even if the actor is already loaded, this event will be called)


### On Despawn Item
* Called when item 'despawn' when switched (only called if item can despawn)


### On Item Collected
* Called when item is collected


### Cannot Collect Item
* Called when the item cannot be collected


### On Begin Overlap Pickable Item
* Called when `ItemCollectable's` TriggerBox is begin overlapping


### On End Overlap Pickable Item
* Called when `ItemCollectable's` TriggerBox is end overlapping


### On Adding Item
* Called when adding an item. This event return error code

- 0.No Error.
- 1.Invalid Item.
- 2.Item limit reached
- 3.Duplicates

--- 

## Use component

To use the `ItemManager` component, you need to use some blueprint nodes

### Add Item
* This node is used to add an item to the `ItemManager` component. Needs a `AItemParent` Class reference to call this node.

### Drop Item
* This node is used to drop the current item.

### Collect Item
* This node is used to collect the current overlapped `ItemCollectable`

### Use Item
* This node is used to call to `ItemManager` to use the item. The `ItemManager` will call to your `AItemParent` subclasses the `OnItemUsed` function.

### Switch Index Item
* Switch to the given index

### Switch Next Item
* Switch to the next 'usable' item (if item has `CanBeUsed` set to false, the function will be use the next one)

### Switch Previous Item
* Switch to the previous'usable' item (if item has `CanBeUsed` set to false, the function will be use the previous one)


# Item Class
All of your items must be an `ItemParent` class.

## Create Class
To create an `ItemParent` subclass, do a right click on the content browser, go in blueprint class, unroll the `ALL CLASSES` list and search for `ItemParent`

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/8d726604-b1f5-4895-b4be-6725f38d56e2)

## Setup Class

### Setup Mesh
To setup your custom `SkeletalMeshComponent`, click on `SkeletalMesh` on the components window.
Then select your mesh in the Mesh category.

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/bd668b44-7c12-4ac5-8a58-04d1c64cbcbb)

### Setup Item
To setup your item, click on the actor class on the components window

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/03c5d9e5-8586-4e1c-9e7d-7a7d000c08cc)

- FriendlyName : your item in-game name
- ItemAttachSocket : your skeletal mesh socket (the item will be attach to this socket)
- ItemDetachSocket : your skeletal mesh socket (if the item will not despawn when switched, the item will be attach to this socket)
- SpawnRelativeTransform : you can adjust the `SkeletalMeshComponent` transform here (this will only be applied when the item is equipped)
- TimeBeforeDespawn : when `SwitchItem` is called, item will despawn after this given time.
- TimeBeforeSpawn : when `SwitchItem` is called, item will spawn after this given time + TimeBeforeDespawn
- IsDropable : if true, the item will be able to be dropped

- CanBeUsed : if true, the item will be able to be used
- CanBeCollected : if true, the item will be able to be collected
- CanBeSwtiched : if true, the `ItemManager` will be able to switch on this item
- EquipWhenCollected : if true, the item will be automatically switch on this item.

## Events

- OnItemUsed - called when the `UseItem` from `ItemManager` is called and can use the item
- CannotUseItem - called when the `UseItem` from `ItemManager` is called and cannot use the item for any reason

# Item Collectable
the `ItemCollectable` must be placed in the world.

- ItemToBeCollected : `ItemParent` subclass
- TriggerItemSize : the size of the trigger box
- ItemDisplayType : The type of how the item will be displayed (None, Grounded, Animated, Physics)

### Item Ground Properties
- ItemGroundType : Keep Ground Rotation or Keep Mesh Rotation
- ItemMaxHeight : Max height of the line trace
- ItemAjustedRotation : you can adjuste the rotation of the mesh
- InvertGroundRotation : add 180° to the mesh rotation

### Item Animated Properties
- Height : max height of the mesh
- HeightSpeed: speed of the height animation
- RotationSpeed : speed of the mesh rotation

- EnableCollisions : Will enable collisions **REQUIRE A PHYSICS ASSET IN YOUR SKELETAL MESH**
- EnableTransparency : Actor will be able to see item through walls **REQUIRE A POST PROCESS** (you can use the `ItemManagerPostProcess`)
- EnableOutline : Actor will be able to see an outline when overlapping the trigger box.
- OutlineMaterial : Outline material used when overlapping the trigger box.

![CollectablesDetails](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/29c08475-cbb0-4a15-996c-9c08d7ad567e)

