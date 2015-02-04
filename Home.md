## Welcome to the wiki of Armory

### About

Armory is a framework which adds lots of highly customizable and fun to use weapons and other types of gadgets to minecraft.<br>
It is used by multiple plugins, including [**Paintball War Edition**](https://github.com/PaintballWarEdition/Paintball-Wiki) and [**BattleGadgets**](https://github.com/PaintballWarEdition/BattleGadgets-Issues).

### Directory structure

Because Armory can be used by multiple plugins on the server, it will create it's own base directory inside the servers plugins folder at: `<serverRoot>/plugins/Armory/`

The whole directory structure looks like this:

```
../plugins/ # The servers plugins folder
    +--Armory/ # Base directory for Armory
        |-- config.yml # Contains core Armory settings
        |-- lang/ # Contains all Armory language files
        |    |-- enUS.txt
        |    +-- ..
        +-- modules/ # Each weapon module will get it's own sub-directory inside here
             |-- airstrikes/
             |    |-- settings/ # All configuration files for a certain module go into this folder
             |    |    +-- ..
             |    +-- config.yml # Some modules might use a module config file
             |-- explosives/
             |    +-- settings/
             |         |-- airstrike_bomb.yml
             |         |-- grenade.yml
             |         +-- ..
             |-- projectiles/
             |    +-- settings/
             |         +-- ..
             |-- weapons/
             |    +-- settings/
             |         |-- marker.yml
             |         |-- grenade.yml
             |         +-- ..
             +-- ..
```
