Whenever you can specify a firework effect, or a list of firework effects, each firework effect is specified with a section containing the following settings:
```
type: BURST
flicker: true
trail: false
colors:
- 255,255,255
fade colors: []
```

***

#### Currently available firework effect types are:

```
BALL
BALL_LARGE
STAR
BURST
CREEPER
```

An always up-to-date list of accepted firework effect types can also be found in [Spigot's code documentation](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/FireworkEffect.Type.html).

An overview over how the different firework effects look like can be found in [the minecraft wiki](http://minecraft.gamepedia.com/Firework_Star).

Keep in mind that the minecraft client has a limit of how many particles it can display at the same time.
This limit can be reached very fast by using firework effects, especially when using the trail effect.