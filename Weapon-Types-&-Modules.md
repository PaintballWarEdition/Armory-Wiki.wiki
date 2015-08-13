Armory splits its functionality into different '**modules**', which either add components which can be used by other modules to build their final weapon from (ex. Projectiles Module, Explosives Module, ..) or which add completely new **weapon types** (ex. Airstrikes, Mines, Gifts, ..).

Having those components separated from each other allows reusing them in different weapons:
* For example you can configure a bullet projectile once and then reuse it among different guns.
* Or you could create an airstrike which uses the flashbang grenade projectile for it's bombs.
* **. . .** There are lots of possible combinations, allowing creation of new weapons and gadgets.

### Common Weapon Type Settings

All **weapon types** share the following settings. However, not all weapons actually make use of all of those settings.
```yaml
# Defines the item which will represent the weapon in minecraft.
item:
  type: <item_type> # required
  display-name: ''
  lore: []

messages:
  # Gets printed to the player when using the weapon.
  on-use: ''
  # Might be used for customizable death messages in the future.
  # Is not used currently by Armory itself, but might be used by plugins using Armory weapons.
  death-message-format: ''

# Some weapons might be limited in the amount of concurrently active instances.
# For example mines: each player can only have a certain amount of placed
# mines, and there can also only be a certain amount of active mines in the
# whole match. The player won't be able to place new mines, if one of those
# limits is reached.
limits:
  # The per-match limit. 0 to disable the limit. Bounds: [0, ∞)
  match: 0
  # The per-player limit. 0 to disable the limit. Bounds: [0, ∞)
  player: 0
```

***

## Overview over all weapon modules:
Alternatively you can navigate to the individual weapon modules via the sidebar.

***

#### [[Projectiles Module]]

***

#### [[Explosives Module]]

***

#### [[Guns and Throwables]]

***

#### [[Airstrikes]]

***

#### [[Orbitalstrikes]]

***

#### [[Mines]]

***

#### [[Turrets]]

***

#### [[Gifts]]
