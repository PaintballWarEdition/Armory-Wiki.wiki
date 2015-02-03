When modifying or creating configuration files you may come across different kinds of settings, each expecting different kinds of values.<br>
Some settings might even expect a combination of different other setting types (ex. Firework Effects).

Here is an overview over all the different types of settings:

***

#### Booleans (true/false)

Valid values: `true` and `false`

***

#### Numbers

There is differed between 2 types of numbers:
* Integers (whole numbers), valid values: `0`, `-5`, `12`, ..
* Doubles (decimal numbers), additional valid values: `0.0`, `1.5`, `-3.1415`, ..

Don't mix them up, and always use the one which the specific setting is asking for.

Some settings might have a maximum and/or minimum limit built in.<br>
If the given value is outside those bounds, the nearest valid value will be used instead.

***

#### [[Strings]] (text, names, identifiers)

***

#### Material, Item Type

You can find all valid **_item type names_** in [**Spigot's code documentation**](https://hub.spigotmc.org/javadocs/spigot/org/bukkit/Material.html). Note, that some material names might slightly differ from the corresponding minecraft item name.<br>
There is no guarantee that item ids (numbers) will work, so always prefer using the type names.<br>

Some items (or blocks) additionally use an optional **_data value_**.<br>
For example, `WOOL~0` will represent white wool, while `WOOL~14` will be red wool.<br>
If you don't explicitly specify the data value, `0` is used.

_Sometimes_ a data value of `-1` is used to express '_any item of the given type, regardless of the data value_'. However, the documentation will clearly state, whenever this is possible.

You can find an overview about blocks and items which use data values, and their specific meaning in the [**minecraft wiki**](http://minecraft.gamepedia.com/Data_values#Data).

***

#### Lists

***

#### Stacked lists

***

#### Pairs

***

#### Colors

***

#### (Particle) Effects

***

#### Potion Effects

***

#### [[Firework Effects]]

***

#### Sound Effects
