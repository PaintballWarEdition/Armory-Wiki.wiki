Explosives can't be used by a player directly, but instead are used by multiple other modules to define their behavior.

```yaml
explosion-trigger:
  # The explosive will detonate after this amount of ticks.
  # 0 to disable delayed detonating.
  delay-in-ticks: 0

  proximity:
    # The explosive will detonate, if an enemy comes into this
    # range of the explosive.
    # 0.0 to disable proximity trigger.
    range: 0.0

    # The interval in ticks, how often the explosive checks for
    # nearby enemies.
    scan-interval-in-ticks: 10

# Ticking will make the explosive emit a sound in a defined interval.
ticking:
  # Set to true to enable ticking.
  enabled: false

  # The ticking interval in ticks.
  interval-ticks: 10

  # The distances in which the ticking sounds can still be heard.
  # The ticking sound volumns adapt to the distance the player is
  # away from the explosive.
  sound-range: 15.0

  # A stackedlist of sounds. The volumns will be dynamically
  # reduced depending on a player's distance towards the explosive.
  sounds: ''

# Instant damage applies damage to nearby enemies, or heals nearby
# allied players
instant-damage:
  # Set to true to enable instant damage.
  enabled: false

  # The range in which instant damage will be applied.
  range: 3.0

  # The damage to apply to enemies. If negative, friendly players
  # will be healed instead.
  damage: 1.0

# Fragments are projectiles which will be randomly shot into all
# directions when the explosive detonates.
fragments:
  # Set to true to enable fragments.
  enabled: false

  # The settings to use for the spawned fragment projectiles.
  projectile-settings: ''

  # The projectiles will get removed after this delay in ticks.
  lifetime-in-ticks: 60

  # The speed with which the projectiles are going to be launched.
  velocity: 2.0

# Potion effects which get applied to nearby enemies or allied players.
potion-effects:
  # Set to true to enable potion effects.
  enabled: false

  # The range in which the potion effects get applied.
  range: 7.0

  # The potion effects which get applied to enemy players.
  enemy-effects: []

  # The potion effects which get applied to allied players.
  friendly-effects: []

detonation:
  # A stacked list of effects which will be played when the
  # explosive detonates.
  effects: ''

  # A stacked list of world sounds which will be played when
  # the explosive detonates.
  sounds: ''

# Spawns a bunch of firework effects randomly in a certain radius around
# the explosive on detonation.
firework-effects:
  # Set to true to enable firework effects.
  enabled: false

  # The radius in which the firework effects will be played.
  radius: 7

  # A list of firework effects, from which will be randomly chosen.
  effects: []

```