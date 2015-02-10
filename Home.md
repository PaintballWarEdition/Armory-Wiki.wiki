## Welcome to the wiki of Armory

### About

Armory adds highly customizable guns and other unique and fun to use weapon and gadget types to minecraft.<br>
It is used by multiple plugins, including [**Paintball War Edition**](https://github.com/PaintballWarEdition/Paintball-Wiki) and [**BattleArmory**](https://github.com/PaintballWarEdition/BattleArmory-Issues).

Creating new guns and weapons is as easy as creating a few configuration files and choosing from the wide range of available settings. Take a look at the documentation of the available **[[Weapon Types & Modules]]** to find out more.

### Directory structure

Because Armory can be used by multiple plugins on the server, it will create it's own base directory inside the server's plugins folder at: `<serverRoot>/plugins/Armory/`

The whole directory structure looks like this:

```ruby
../plugins/ # The server's plugins folder
    +--Armory/ # Base directory for Armory
        |-- config.yml # Contains core Armory settings
        |
        |-- lang/ # Contains all Armory language files
        |    |-- enUS.txt
        |    +-- ..
        |
        |   # Each weapon module will get it's own sub-directory inside here
        +-- modules/
             |-- airstrikes/
             |    |   # Contains all configuration files for a certain module
             |    |-- settings/
             |    |    +-- ..
             |    |
             |    +-- config.yml # Some modules might use a module config file
             |
             |-- explosives/
             |    +-- settings/
             |         |   # The config file names will be the identifier with
             |         |   # which other configurations can reference it
             |         |-- airstrike_bomb.yml
             |         |-- grenade.yml
             |         +-- ..
             |
             |-- projectiles/
             |    +-- settings/
             |         +-- ..
             |
             |-- guns_and_throwables/
             |    +-- settings/
             |         |-- marker.yml
             |         |-- grenade.yml
             |         +-- ..
             +-- ..
```
