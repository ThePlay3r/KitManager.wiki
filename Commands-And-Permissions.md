# Overview

----
- [Player Commands](#player-commands)
  - [`/kit help`](#kit-help)
  - [`/kit <name>`](#kit-name)
  - [`/kit list`](#kit-list)
- [Admin Commands](#admin-commands)
  - [`/akit help`](#akit-help)
  - [`/akit <name>`](#akit-name)
  - [`/akit give <player> <name>`](#akit-give-player-name)
  - [`/akit create <name> <cooldown>`](#akit-create-name-cooldown)
  - [`/akit remove <name>`](#akit-remove-name)

----
# Player Commands
These command are intended to be used by players. <br>
Player needs to have permission `kitmanager.use` to use any of these.

----
#### `/kit help`
**Permission**: <br>
kitmanager.help

**Description**: <br>
Displays player help message to player.

**Example**: <br>
`/kit help`

----
#### `/kit <name>`
**Permission**: <br>
kitmanager.kit.`<name>`

**Description**: <br>
Gives player desired kit.

**Arguments**: <br>
`<name>` - Name of the kit, player will receive.

**Example**: <br>
`/kit food`

----
#### `/kit list`
**Permission**: <br>
kitmanager.list

**Description**: <br>
Displays the list of available kits (that player has permission for) to player.

**Example**: <br>
`/kit list`

----
# Admin Commands
These command are intended to be used by administrators. <br>
Player needs to have permission `kitmanager.admin.use` to use any of these.

----
#### `/akit help`
**Permission**: <br>
kitmanager.admin.help

**Description**: <br>
Displays the admin help to player.

**Example**: <br>
`/akit help`

----
#### `/akit <name>`
**Permission**: <br>
kitmanager.admin.kit

**Description**: <br>
Gives player the desired kit, ignoring cooldown and other permissions.

**Arguments**: <br>
`<name>` - Name of the kit, player will receive.

**Example**: <br>
`/akit food`

----
#### `/akit give <player> <name>`
**Permission**: <br>
kitmanager.admin.give

**Description**: <br>
Gives desired kit to selected player, ignoring cooldown and other permissions.

**Arguments**: <br>
`<player>` - Name of the player, that will receive the kit.
`<name>` - Name of the kit, player will receive.

**Example**: <br>
`/akit give 9hx food`

----
#### `/akit create <name> <cooldown>`
**Permission**: <br>
kitmanager.admin.create

**Description**: <br>
Creates a brand new kit, with desired name and cooldown, from items in player's inventory.

**Arguments**: <br>
`<name>` - Name of the kit, that will be created.
`<cooldown>` - Cooldown of the kit, that will be created. (In seconds)¨

**Example**: <br>
`/akit create food 600`

----
#### `/akit remove <name>`
**Permission**: <br>
kitmanager.admin.remove

**Description**: <br>
Removes the desired kit.

**Arguments**: <br>
`<name>` - Name of the kit, that will be removed.

**Example**: <br>
`/akit remove food`