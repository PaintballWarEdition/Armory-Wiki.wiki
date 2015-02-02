## Welcome to the Gadgets wiki

### About

Gadgets is a framework which adds lots of highly customizable and fun to use weapons and other types of gadgets to minecraft.<br>
It is used by multiple plugins, including [**Paintball War Edition**](https://github.com/PaintballWarEdition/Paintball-Wiki) and [**BattleGadgets**](https://github.com/PaintballWarEdition/BattleGadgets-Issues).

### Directory structure

Because Gadgets can be used by multiple plugins on the server, it will create it's own base directory inside the servers plugins folder at: `<serverRoot>/plugins/Gadgets/`

The whole directory structure looks like this:

```
../plugins/ # The servers plugins folder
    +--Gadgets/ # Base directory for Gadgets
        |-- config.yml # Contains core Gadgets settings
        |-- lang/ # Contains all language files
        |    |-- enUS.txt
        |    +-- ..
        +-- gadgets/ # Each gadget module will get it's own sub-directory inside here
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
