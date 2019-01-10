```yaml
# Command aliases, that will be registered along with the main command
aliases:
  - pw
  - pwarp
  - playerw

# Some debug messages
debug: false

# If this is enabled, the messages.properties file will re-create itself on a new update
# The old one will be renamed to messages.old.properties, so you always have a backup
autoUpdateMessages: true

# Use the worlds list as blacklist?
worldsAsBlacklist: false

# Theese worlds will be used as a whitelist or a blacklist depending on the setting above
worlds:
  - world_the_end
  - world_nether

# World name aliases used in the "info" sub-command
worldAlias:
  world: World
  world_the_end: The End
  world_nether: Nether

# Delay before teleporting to a warp in seconds (To disable this, set it to 0 or lower)
warpDelay: 0

# Whether or not use case insensitivity
# NOTE: If you set this to true, and there are more warps with the same name, but different cases, only one of them will be loaded.
warpNameIgnoreCase: false

# Disabled/Restricted warp names
restricted:
  - create
  - remove
  - list
  - listown
  - reload
  - updatemsg
  - info
  - count

# Color code for the commands in help
cmdcolor: 6

# Command arguments
cmdargs:
  # Warp creating
  create: create
  # Warp removing
  remove: remove
  # List all warps
  list: list
  # List own warps
  listown: listown
  # Reload config & warps (and also messages)
  reload: reload
  # Only used, if autoUpdateMessages is set to false
  updatemsg: updatemsg
  # Get information about warps
  info: info
  # Get/Set the number of warps a player can create
  count: count
  count-add: add
  count-del: del
  count-info: info
  # Player placeholder used in help
  player: '<player>'
  # Amount placeholder used in help
  amount: '[amount]'
  # Warp placeholder used in help
  warp: '<warp>'
```