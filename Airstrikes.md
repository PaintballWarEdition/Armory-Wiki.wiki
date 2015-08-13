While holding the configured item in hand, a fence post, which is only visible to you, is marking the location you are looking at. When you click, a mark is placed at that location, only visible to you again, and an airstrike is ordered to bomb the marked location.

After a configurable delay the bombing begins and bomb projectiles are dropped a certain height above the marked location, one after the other, during an overflight from one side to another.

All airstrike settings with their default values:
```yaml
# General weapon settings, and their values for the default airstrike:

item:
  type: STICK
  display-name: '&eAirstrike'
  lore: []

messages:
  on-use: '&aAn airstrike is on its way!'
  death-message-format: '{pre_killer}{killer_color}{killer}{after_killer} {feed_color}bombed &r{pre_target}{target_color}{target}{after_target}'

limits:
  match: 3
  player: 1

# Airstrike specific settings:

marking:
  # Determines the maxmimum range a player can select the target location
  # for an airstrike. Bounds: [1, 256]
  maximum-range: 160

activation:
  # World sounds which will be played when an airstrike is requested.
  world-sounds: 'ENDERMAN_STARE-10.0-2.0-0'

  # The delay in ticks until the first bomb is dropped. Bounds: [0, ∞)
  bombing-delay: 80

bombing:
  # The projectile settings to use for the bombs.
  bomb-projectile-settings: 'airstrike_bomb'

  # The height relative to the target location at which the bombs are going
  # to be dropped at. Bounds: [0, ∞)
  drop-height: 20

  # The bombing will start at this distance ahead of the target location
  # and will end at the same distance behind the target location.
  # Bounds: [0, ∞)
  range: 30

  # The number of bombs which are going to be dropped per strike. The bomb
  # drop locations will be spaced out to equally fill the full strike range.
  # Bounds: [1, ∞)
  bombs-per-strike: 15

  # The delay in ticks between the individual bomb drops. Bounds: [0, ∞)
  delay-between-bomb-drops: 5

parallel-strikes:
  # The amount of additional strikes, which drop their bombs simultaneously
  # and parallel to the main strike. `0` to disable parallel strikes.
  # Bounds: [0, ∞)
  additional-amount: 0

  # The distance between the parallel strikes.
  # Bounds: [0, ∞)
  spacing: 3

multiple-strikes:
  # The amount of additional delayed strikes. Each delayed strike will come
  # with the configured amount of parallel strikes. `0` to disable.
  # Bounds: [0, ∞)
  additional-amount: 0

  # The delay in ticks between the individual delayed strikes.
  # Bounds: [0, ∞)
  delay: 20
```
For documentation on how to configure the `bomb projectile` take a look at the [[Projectiles Module]].