# Dig Wiki [WIP]
***
Dig is a mod that allows the player to shift-right-click on blocks of their choosing to effectively 'dig' through them for resources. The blocks that the player can dig through, and the resources that they can obtain from them can all be defined inside a '.ds' file that they can create inside the pre-defined scripts folder, by default: "minecraft_root/dig". This folder can be redefined in the config file for the mod.

The syntax for the script files is as follows:

`[modifier,item_registry_name/GENERIC](block_modid)block_name:meta=durability|(item_modid)item_name:meta=drop_chance`

`[modifier, item_registry_name/GENERIC]` defines what item you want to use as a 'tool' to break the block with. The 'modifier' would determine what effects would occur to the tool item upon breaking the specified block. The current modifiers are '~' which would cause damage to the item, or '!' which would break the item entirely or reduce the stacksize by 1 if there are more than one of that item in the player's hand.

`item_registry_name` is simply the registry name of the item that you want to use. An example is minecraft's flint item would appear as: `minecraft:flint`

`GENERIC` would just be a keyword that can be used to specify a general item type to use a tool. Currently supported are:
**HAND** - Allows the player to use their hand as the tool.
**TOOL** - Anything that minecraft considers to be a 'tool' could be used.
**PICKAXE** - Anything that minecraft considers to be a 'pickaxe' could be used.
**SHOVEL** - Anything that minecraft considers to be a 'shovel' could be used.

Examples of correct tool section syntax is as follows:

`[minecraft:flint]`
`[!minecraft:flint`
`[minecraft:wooden_pickaxe]`
`[~minecraft:wooden_pickaxe]`
