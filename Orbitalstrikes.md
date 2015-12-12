While holding the configured item in hand, a nether fence post, which is only visible to you, is marking the location you are looking at. When you click, a mark is placed at that location, only visible to you again, and an orbitalstrike is ordered to strike at that marked location.

Players will see the orbitalstrike incoming if they look into the sky above the mark. Once it hits the ground, projectiles are shot into all directions, possibly even multiple times at slightly different heights.

All orbitalstrike settings with their default values:

``` yaml
# General weapon settings, and their values for the default orbitalstrike:

item:
  type: BLAZE_ROD
  display-name: '&eOrbitalstrike'
  lore: []

messages:
  on-use: '&aIncoming space bombardment!'
  death-message-format: '{pre_victim}{victim_color}{victim}{after_victim} {feed_color}was pulverized by &r{pre_killer}{killer_color}{killer}{after_killer}'

limits:
  match: 3
  player: 1

# Orbitalstrike specific settings:

marking:
  # Determines the maxmimum range a player can select the target location
  # for an orbitalstrike. Bounds: [1, 256]
  maximum-range: 160

projectile:
  # The projectile settings to use.
  settings: 'paintball'

  # The speed at which the projectiles are launched. In case the projectile
  # is of type 'ray' this determines the ray's range, and should therefore
  # be increased to something higher. Bounds: [0.0, ∞)
  speed: 4.0

incoming:
  # The height at which the orbitalstrike starts coming down from.
  # Bounds: [1, ∞)
  start-height: 40

  # The time in ticks the orbitalstrike takes per block of height.
  # Bounds: [1, ∞)
  ticks-per-block: 2

bursts:
  # Each burst shoots projectiles horizontally in all directions.
  # Every burst shoots it's projectile one block higher than the last burst.
  # Bounds: [1, ∞)
  amount: 4

  # The delay in ticks between bursts.
  delay: 2
```

For documentation on how to configure the `projectile` take a look at the [[Projectiles Module]].