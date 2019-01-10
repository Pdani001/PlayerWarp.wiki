Please note, that the commands can be changed in the config, so theese are only the default ones!
# Commands
* /playerwarp - Main command, sends help if no argument is supplied
  * Permission required: `playerwarp.use`
* /playerwarp list [page] - Get list of warps by page number (Warps are limited to 10 warps per page)
* /playerwarp listown - Get list of own warps
  * Permission required: `playerwarp.create`, `playerwarp.remove`
* /playerwarp info <warp> - Get information about the specified warp
  * Permission required: `playerwarp.info`
* /playerwarp count <add/del/info> <player> [amount] - Get/Set the number of warps a player can create
  * Permission required: `playerwarp.grant`
* /playerwarp create <warp> - Creates a warp by the specified name
  * Permission required: `playerwarp.create`
* /playerwarp remove <warp> - Remove a warp by the specified name
  * Permission required: `playerwarp.remove`
  * Removing other players warp requires the `playerwarp.reload` permission
* /playerwarp reload - Reloads everything in the plugin
  * Permission required: `playerwarp.reload`
* /playerwarp updatemsg - Re-creates the messages.properties file if there is a new update available
  * Permission required: `playerwarp.reload`

# Permissions
Defaults: true - grant by default, false - won't do anything, op - grant for ops by default

* `playerwarp.use`
  * default: `true`
* `playerwarp.info`
  * default: `false`
* `playerwarp.create`
  * default: `false`
* `playerwarp.create.override`
  * default: `false`
  * Permission to override existing warps
* `playerwarp.remove`
  * default: `false`
* `playerwarp.remove.others`
  * default: `false`
  * Permission to remove other players warps
* `playerwarp.grant`
  * default: `false`
  * Add or Del number of warps a player can create
* `playerwarp.limit.#`
  * default: `false`
  * Replace `#` by the number of warps you want to allow the player to be able to create
  * This can be bypassed with using the "count" sub-command
* `playerwarp.limit.unlimited`
  * default: `false`
  * Allow the player to create unlimited warps
* `playerwarp.reload`
  * default: `false`
* `playerwarp.*`
  * default: `op`
  * Allows everything