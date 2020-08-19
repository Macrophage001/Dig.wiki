The JSON format for creating entities that can be 'stolen' from can be found here: https://pastebin.com/snHA62Ue

Thing(s) to keep in mind:

> The 'entity_restock_timer' basically acts as a way to prevent the player from spam clicking a mob by putting the mob on cooldown for the desired amount of time.

>The 'entity_name' value accepts the displayed name for the entity and is case-insensitive. (i.e. 'Enderman' and 'enderman' would work, as well as 'Cow' and 'cow')

>Some nbt values have a 'Damage:#' entry in them. This is ignored by the mod. So if in the value for 'tool_nbt' a Damage entry is found, the mod will not see it and only look at everything else within the nbt data.

>Some entities (Like sheep, and horses) have there own right-click functionality which interferes with this mod, making it so that, for the time being, those mobs can't be used.

