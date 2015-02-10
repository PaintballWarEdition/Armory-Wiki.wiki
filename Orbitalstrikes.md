While holding the configured item in hand, a nether fence post, which is only visible to you, is marking the location you are looking at. When you click, a mark is placed at that location, only visible to you again, and an orbitalstrike is ordered to strike at that marked location.

Players will see the orbitalstrike incoming if they look into the sky above the mark. Once it hits the ground, projectiles are shot into all directions, possibly even multiple times at slightly different heights.

All orbitalstrike settings with their default values:

``` yaml
marking:
  # Determines the maxmimum range a player can select the target location
  # for an orbitalstrike. Bounds: [1, 256]
  maximum range: 160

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
  start height: 40

  # The time in ticks the orbitalstrike takes per block of height.
  # Bounds: [1, ∞)
  ticks per block: 2

bursts:
  # Each burst shoots projectiles horizontally in all direction.
  # Every burst shoots it's projectile one block higher than the last burst.
  # Bounds: [1, ∞)
  amount: 4

  # The delay in ticks between bursts.
  delay: 2
```