This is the second iteration of the CoU server's inventory storage system, which uses slot-based instead of item-based storage, and allows for bags and other item metadata.

The code is located in `coUserver/gameServer/inventory_new.dart`

# Usage

## The `InventoryV2` class has the following static methods, which cover most of the inventory usage:

### `Future<bool> addItemToUser(WebSocket userSocket, String email, Map item, int count, [String fromObject])`

Adds the item to the user's inventory, and notifies the client

- `userSocket` - Reference to the user's websocket (used for client notification)
- `email` - String representing the email address of the user owning the inventory to add the item to
- `item` - Map of the item to add
- `count` - How many to add
- `fromObject` - **(Optional)** Used in the client to show where on the street the item came from. Defaults to `_self` if not provided, meaning the user created it (no street interaction)

Returns how many items were successfully added (in case some could not fit, and the calling function can decide how to handle the remaining items)

### `Future<bool> takeItemFromUser(WebSocket userSocket, String email, String itemType, int count)`

Adds the item to the user's inventory, and notifies the client

- `userSocket` - Reference to the user's websocket (used for client notification)
- `email` - String representing the email address of the user owning the inventory to take the item from
- `itemType` - Type of the item to take
- `count` - How many to take

Returns how many items were successfully taken (in case they didn't have enough, and the calling function can decide how to handle the remaining items)

### `Future<InventoryV2> getInventory(String email)`

Not usually needed outside of the `InventoryV2` file
 
- `email` - String representing the email address of the user owning the inventory to return

## And the following non-static methods, which must be called on the result of `getInventory()` when used externally.

### `List<Map> getItems()`

Returns a list of maps (one per slot) representing the inventory.

### `bool containsItem(String itemType, [int count])`

- `itemType` - Type of the item to look for
- `count` - **(Optional)** How many they must have for the result to be `true`. Defaults to 1 if not provided (whether they have the item at all)

Returns `true` if the inventory contains at least the number of the item given, or `false` if it does not.

### `int countItem(String itemType])`

- `itemType` - Type of the item to look for

Returns how many of the given item the inventory contains.

# Internals

## Each instance of `InventoryV2` has the following data:

### `inventory_id`

The unique row id of the inventory in the database.

### `inventory_json`

A JSON string that represents the inventory in the database.

### `user_id`

The id of the user that the inventory belongs to.

## And the following private methods:

### `Future<int> _addItem(Map item, int count, String email)`

Adds the item to the inventory in the database (server-side)

- `item` - Map of the item to add
- `count` - How many items to add
- `email` - String representing the email address of the user owning the inventory to add the item to

Returns how many items were successfully added.

### `Future<int> _takeItem(Map item, int count, String email)`

Removes the item from the inventory in the database (server-side)

- `item` - Map of the item to remove
- `count` - How many items to remove
- `email` - String representing the email address of the user owning the inventory to take the item from

Returns how many items were successfully removed.

### `static void _fireInventoryAtUser(Websocket userSocket, String email)`

Sends the inventory to the client for display.

- `userSocket` - Reference to the user's WebSocket (where the message is sent)
- `email` - String representing the email address of the user owning the inventory to send

Returns nothing.