# Commands
### All commands are prefixed by the main command "/customitems"
Arguments in [] are mandatory
Arguments in <> are optional

| Label | Description | Arguments | Additional Information |
|---|---|---|---|
|list | Opens a GUI containing all custom items | 
|inspect | Opens a GUI containing information about item in the player's hand | 
|info|Opens a GUI containing information about the specified item|[item] the id of the custom item to lookup
|give|Gives a player a number of a custom item | [Player] [Item] <Amount> | Default amount is 1
|get|Gives yourself a number of a custom item | [Item] <Amount> | Default amount is 1
|create|Opens a GUI to create a custom item|[ItemID]
|edit|Opens a GUI to edit a custom item|[ItemID]
|reload|Reloads the item files. This command isn't supported and should only be used for testing; you should always restart your server to ensure your changes take effect. 
|blockstorage|Manage blockstorage settings|migrate [from-database] [to-database]|from-database and to-database can be SQLite, MySQL, or YAML