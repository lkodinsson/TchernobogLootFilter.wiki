# Welcome to the TchernobogLootFilter wiki!

This wiki will serve as a guide to building a filter profile. For a reference list of all configurable variables, [click here](https://github.com/lkodinsson/TchernobogLootFilter/wiki/Configurable-Variables).

## Getting Started

If you want to build a profile from scratch, go to your loot filter folder:

```
Tchernobog/lootFilter/profiles/
```

Then create a new text file called whatever you want, like say "NewProfile." Open that file with any text editor, then add lines for every variable you want to configure. A basic profile might look something like this:

```
strictness = 50
alwaysHide = {
	"scroll of resurrect",
	"mana potion",
	"healing potion",
}
highValue = {
	"book of apocalypse",
	"staff of apocalypse",
}
```

To load the profile in Tchernobog open up your config file:

```
Tchernobog/lootFilter/config.ini
```

Change the line that says:

```
PROFILE = "Default"
```

to match whatever it is that you called your profile, such as:

```
PROFILE = "NewProfile"
```

The loot filter will look for a "NewProfile.ini" profile, then if that doesn't exist, it will look for a "NewProfile.txt" and use that.