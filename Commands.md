**Information**

*Auto completion:*\
All commands support auto-completion, you will have auto-completion for the player name but also for map name but you need at least one character to trigger map name auto-completion.

*Arguments:*\
For arguments of commands below I followed some rules :
- `[]` are used to define an optional argument
- `<>` are used to define a mandatory argument
- if your map name contains spaces you can surround it with double quotes. (i.e /mapsaver save "my awesome map")
- you can use colors in your map name with the character `&` (i.e /mapsaver save "&cmy &bawesome map")

*Default behavior with param "map_name":*\
All commands that request the optional map_name parameter , if it is not filled in, the command will try to use the map you have in hand.

*Alias:*\
MapSaver can be used with command `mapsaver` but also with its aliases: `maps` and `msaver`.

---

## Help

**Usage:**

`/mapsaver [help]`

**Permissions:**

Use permission: `mapsaver.commands.help`

**Description:**

Display the help command with a short description

## Save

**Usage:**

`/mapsaver save <map_name> [visibility]`

**Permissions:**

Use permission: `mapsaver.commands.save`\
Admin permission: `mapsaver.admin.commands.save`

**Description:**

This command saves all the data of the map you have in the main hand with the name specified in the parameter to the database.\
The plugin will create a Locked copy of your map on each server.\
You can also add visibility. If you want to save the map only for yourself and nobody else can see it or import it you can set the visibility to PRIVATE.\
It is not possible to save the same map twice, whether the person is the owner or not.\
Two people can have a card with the same name but a player cannot have two maps with the same name. The uniqueness management is composed of "map name" + "player ID". 

## Update

**Usage:**

`/mapsaver update`

**Permissions:**

Use permission: `mapsaver.commands.update`\
Admin permission: `mapsaver.admin.commands.update`

**Description:**

This command is used to update an existing map. It updates the data in the database and also updates the Locked copy.\
This way you can have a picture of your city all over the server that will update whenever you want without having to take your maps out of their frame.

A message will be send to Bungee to sync the map over all servers.

*Before Update*

NB: On the right the saved minecraft map not locked. On the left and in the item frame the locked map get with import command.\
![before](https://user-images.githubusercontent.com/29657498/183451680-6e43f2ff-d2bf-439a-9686-e038b9ea9cb4.png)

*After Update*

![after](https://user-images.githubusercontent.com/29657498/183452002-907b6cce-7414-42a3-b514-d4ea5653f2f7.png)

<img width="297" alt="magic" src="https://user-images.githubusercontent.com/29657498/183452060-4330a0a6-2982-4aea-8fb6-1c686863fc88.png">


## Import

**Usage:**

`/mapsaver import [player] <map_name>`

**Permissions:**

Use permission: `mapsaver.commands.import`\
Admin permission: `mapsaver.admin.commands.import`

**Description:**

This command allows you to obtain a locked copy of the saved map. This item being locked you will not be able to modify.

## List

**Usage:**

`/mapsaver list [player] [page]`

**Permissions:**

Use permission: `mapsaver.commands.list`\
Admin permission: `mapsaver.admin.commands.list`

**Description:**

This command lists all the maps of a player saved in the database.\
The size of a page is configurable by default there are 10 cards per page.\
You can change page with the bottom arrows.\
You also have the info and import actions on the right if you want to get information or get the selected map in one click. 

![Screenshot_20211003_224545 png 2f24566c12693c846074ed339bffa864](https://user-images.githubusercontent.com/29657498/183451088-c9614463-5057-447f-b814-2150684da1f2.png)


## Info

**Usage:**

`/mapsaver info [player] [map_name]`

**Permissions:**

Use permission: `mapsaver.commands.info`\
Admin permission: `mapsaver.admin.commands.info`

**Description:**

This command displays the details of a map that has been previously saved.\
If the map is private or does not exist you will have an error. 

![Screenshot_20220811_232841](https://user-images.githubusercontent.com/29657498/184245460-6069ff88-4db6-4ac6-941f-383ffb3fc07d.png)

## Visibility

**Usage:**

`/mapsaver visibility [player] [map_name] <visibility>`

**Permissions:**

Use permission: `mapsaver.commands.visibility`\
Admin permission: `mapsaver.admin.commands.visibility`

**Description:**

This command allows you to change the visibility of a map. For example, if you were making a secret map and you want to make it public all of a sudden. This is possible with this command.

## Lock

**Usage:**

`/mapsaver lock [player] [map_name]`

**Permissions:**

Use permission: `mapsaver.commands.lock`\
Admin permission: `mapsaver.admin.commands.lock`

**Description:**

This command allows you to lock a card completely. It will be impossible to update, delete or rename the map. This command will be especially useful to avoid accidental updates

## Unlock

**Usage:**

`/mapsaver unlock [player] [map_name]`

**Permissions:**

Use permission: `mapsaver.commands.unlock`\
Admin permission: `mapsaver.admin.commands.unlock`

**Description:**

This command allows you to unlock a map completely. You have changed your mind and finally want to update your map while it is locked.

## Delete

**Usage:**

`/mapsaver delete [player] [map_name]`

**Permissions:**

Use permission: `mapsaver.commands.delete`\
Admin permission: `mapsaver.admin.commands.delete`

**Description:**

This command allows you to delete a map from your list of maps you own. By deleting the map you only delete your ownership of the map, which means that anyone can save the map in their name, the data will not be deleted. 

## Rename

**Usage:**

`/mapsaver rename [player] [old_map_name] <new_map_name>`

**Permissions:**

Use permission: `mapsaver.commands.rename`\
Admin permission: `mapsaver.admin.commands.rename`

**Description:**

Change the name of a map.

