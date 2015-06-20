Strings are used whenever names, identifiers, messages or other kinds of text is required.
Example:
```
projectile:
  # The name of the projectile configuration, in this case the grenade settings are used.
  settings: grenade
```

***

#### Color & Formatting codes

Whenever the text you enter in a configuration is going to be displayed to some player, it most likely supports color and formatting codes.<br>
Examples are: messages printed to players, item display names, item lore, ..
```
Code    Result
--------------------
&0      Black
&1      Dark Blue
&2      Dark Green
&3      Dark Aqua
&4      Dark Red
&5      Purple
&6      Gold
&7      Gray
&8      Dark Gray
&9      Blue
&a      Green
&b      Aqua
&c      Red
&d      Light Purple
&e      Yellow
&f      White
&k      Obfuscated
&l      Bold
&m      Strikethrough
&n      Underline
&o      Italic
&r      Reset
\n      New Line (usually not supported though)
```
An overview over how the result of those color and formatting codes looks like can be found in the [**minecraft wiki**](http://minecraft.gamepedia.com/Formatting_codes).

Note: If you use color codes, you have to surround the entire string with quotes as shown below.

***

#### Special characters

Some special characters require that you surround the whole string with single or double quotes.
Examples:
```
'This is some &acolored &rtext'
'You can use single quotes inside a string like this: ''text in single quotes'' '
"You can also use double quotes inside like this: \"text in double quotes\" "
```

~~If you use non-ascii special characters, you will have to make sure that your configuration is encoded in utf-8.~~<br>
TODO: Currently non-ascii special characters are not yet supported, so they might not work, even with utf-8 config file encoding..

***

#### Placeholders

Some messages support special placeholders, which will be replaced with their corresponding values before being displayed.<br>
Example:
```
death message format: '{killer_color}{killer}''s {feed_color}grenade was caught by &r{target_color}{target}'
```
If a player named 'Bob', who is in the red colored team, kills player 'Alice' with a grenade, who is in the blue colored team, the message printed could look like:
```
&cBob's &7grenade was caught by &r&9Alice
```
Of course the color codes wouldn't be displayed, instead the message would be colored accordingly.

The available placeholders and their meaning can differ from setting to setting. It is usually specified in the setting's documentation, which placeholders are available.