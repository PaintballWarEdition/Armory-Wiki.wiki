Mines are blocks which can be placed down by a player and which have an explosive attached to them. If the explosive has for example the proximity trigger activated in it's configuration, the block will act as proximity mine.<br>
Additionally mines can also get triggered when being shot by a projectile, or, in case the block is a pressure plate, when being walked on.<br>
The item **has** to be of some placeable block type. Otherwise players won't be able to place down the mines.

All mine settings with their default values:
```yaml
# General weapon settings, and their values for the default proximity_mine:

item:
  # This has to be some placeable block!
  type: FLOWER_POT_ITEM
  display name: '&eProximity Mine'
  lore: []

messages:
  on use: '&aProximity mine is active!'
  death message format: '{pre_target}{target_color}{target}{after_target} {feed_color}ran into &r{pre_killer}{killer_color}{killer}''s{after_killer} &r{feed_color}trap'

limits:
  match: 50
  player: 10

# Mine specific settings:

explosive:
  # The explosive settings to use for the mine.
  # The explosive needs to have the proximity-trigger setting activated,
  # in order for the mine to trigger on proximity.
  settings: 'proximity_mine'

# The block type to use for the placed mine. Supports data values.
# Any special block-specific meta data (like skull owner, etc.)
# is currently not supported.
block type: FLOWER_POT

# If enabled, it is tried to prevent placing of mines, if they would block
# a hallway in a way, that it blocks players walking there.
check hallway: true

# If this setting is active and the mine's block type is some sort of
# pressure plate which can be pressed by a player walking over it,
# then the mine will trigger when an enemy player walks over it.
trigger on pressure: true

# Determines who can trigger mines by shooting projectiles at them.
can be shot by:
  creator: true
  enemies: true
  allies: false

```

For documentation on how to configure the `explosive` take a look at the [[Explosives Module]].