# Commands

A list of all permissions for commands can be found [on the Permissions page, here](https://github.com/jojodmo/CustomItems/wiki/Permissions)

### All commands are prefixed by the main command "/customitems"
Arguments in [] are mandatory
Arguments in {} are optional

| Label | Description | Arguments | Additional Information |
|---|---|---|---|
|list | Opens a GUI containing all custom items | 
|inspect | Opens a GUI containing information about item in the player's hand | 
|info|Opens a GUI containing information about the specified item|[item] the id of the custom item to lookup
|scan|Prints internal information about the item in the player's hand — it's item ID and the variables on it| | Admin Command
|give|Gives a player a number of a custom item | [Player] [Item] {Amount} | Default amount is 1
|get|Gives yourself a number of a custom item | [Item] {Amount} | Default amount is 1
|take|Takes {amount} of [item] from the player | [item] {amount} | default amount is 1
|repair|Repairs the item in your hand | | Repairs the item completely
|create|Opens a GUI to create a custom item|[ItemID]
|edit|Opens a GUI to edit a custom item|[ItemID]
|setblock|Sets the block at the specified location to the item ID provided|[ItemID] [world] [x-coord] [y-coord] [z-coord]
|drop|Drops the item at the specified location|[ItemID] [world] [x-coord] [y-coord] [z-coord] {naturally}|By default, the item "pops" as if dropped by mining a block or slaying an entity. Set naturally to false to make the item drop without "popping"
|reload|Reloads the item files. This command isn't supported and should only be used for testing; you should always restart your server to ensure your changes take effect. 
|blockstorage|Manage blockstorage settings|{migrate/verify} [migrate-from] [migrate-to]|If you're running /cui blockstorage migrate, migrate-from and migrate-to can be SQLite, MySQL, or YAML