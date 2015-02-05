## Welcome to the wiki of Armory

### About

Armory adds highly customizable guns and other unique and fun to use weapon and gadget types to minecraft.<br>
It is used by multiple plugins, including [**Paintball War Edition**](https://github.com/PaintballWarEdition/Paintball-Wiki) and [**ArmoryGadgets**](https://github.com/PaintballWarEdition/ArmoryGadgets-Issues).

Creating new guns and weapons is as easy as creating a few configuration files and choosing from the wide range of available settings. Take a look at the documentation of the available **[[Weapon Types & Modules]]** to find out more.

### Directory structure

Because Armory can be used by multiple plugins on the server, it will create it's own base directory inside the server*s plugins folder at: `<serverRoot>/plugins/Armory/`

The whole directory structure looks like this:

```
../plugins/ # The server's plugins folder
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
             |-- guns/
             |    +-- settings/
             |         |-- marker.yml
             |         |-- grenade.yml
             |         +-- ..
             +-- ..
```
