# Inherited Effects

An Inherited Effects mod can be used to add effects to multiple symbols and items without having to copy/paste the same effect in multiple script files.

In order to create an Inherited Effects mod, we need a GD file in our mod's `scripts` folder. The content of the file must be as follows:

```
extends "res://Mod Data.gd"

func _init():
	mod_type = "inherited_effects"
	type = ""
	display_name = ""
	effects = []
```

The `type` variable must be a unique string so modded symbols and items can reference it in their `inherited_effects` array.

The `display_name` variable is just displayed in the Mods menu when the player is deciding if they want to toggle the effect inheritance within the mod. `localized_names` can also be used.

The `effects` array is where we'll add effects that we want modded symbols or items to potentially inherit.