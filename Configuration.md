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

# Disabled/Restricted warp names
restricted:
  - create
  - remove
  - list
  - listown
  - reload
  - updatemsg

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
  # Warp placeholder used in help
  warp: '<warp>'
```