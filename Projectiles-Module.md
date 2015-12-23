```yaml
projectile-type: <projectile type>
dropped-item-type: ''

damage: 1.0

burning: false

incendiary-duration: 0

explosive:
  settings: ''

trail:
  effects: ''
  interval-ticks: 2

beeping:
  sounds: ''
  interval-ticks: 5

impact:
  world-sounds: ''
  player-sounds: ''
  effects: ''

headshots:
  enabled: false
  bonus-damage: 0.0
  shooter-sounds: ''
  victim-sounds: ''

flight-time:
  bonus-damage-per-tick: 0.0
  maximum-bonus-damage: 0.0
  required-flight-ticks: 0

```

### Projectile Types

`SNOWBALL`, `EGG`, `ARROW`, `ENDER_PEARL`, `SPLASH_POTION`, `FIREBALL`, `WITHER_SKULL`, `EXP_BOTTLE`, `ITEM`, `RAY`

Special behaviors:
* `ITEM`: Item projectiles don't generate hit or impact events. They can for example be used for time triggered explosives, like grenades.
* `RAY`: Ray projectiles are like invisible and infinite fast projectiles, which hit exactly where the shooter is looking at.