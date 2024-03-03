Welcome to the ItemManager wiki!

# Setup component

## Add ItemManager component

Click on the "Add" button and search for 'ItemManager'. Then click on it to add the component to your actor.

![AddComponent](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/66f9310d-c247-4f8c-bff9-230b4e70a74c)

## Settings

You can change few settings on the component,
Click on the ItemManager component in your actor Components window and look at the "Item Manager" section in the "Details" window.

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/2586ed86-e39e-4a6e-9d2e-7e75c8bb247a)

* Loop Switching 
    - If enabled, the items will indefinitely pass through all items.

* Add Empty Item By Default
    - If enabled, an empty item will be add and the ItemManager will be able to switch on this item.

* Allows Duplicates
    - If enabled, the ItemManager will allows to collect same item multiple times.

* Item Limit
    - Set the max number of item. If set to 0, this unctionality will be disabled

## Events

There are multiple events you can add in your actor, you can add them by going into the "Details" window of your ItemManager component and by clicking on the "+" button next to the event name.

![image](https://github.com/P0mmeDeTerre/ItemManager/assets/63980206/08264867-7694-4987-acab-ea71efff73e2)

* On Switch Item
    - Called when switching item has been done successfully.

* Failed To Switch Item
    Called when the item manager failed to switch item. When the item is invalid or trying to switch on the same item
    Return errors
    * 1. Invalid Item.
    * 2. Try to switch on the same item.
    * 3. Item is switching


