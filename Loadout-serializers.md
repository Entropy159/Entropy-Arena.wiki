Loadout serializers are a way to extend upon the loadout system and add support for mods like Curios that have additional items. The base mod registers one, ```VanillaLoadoutSerializer```, that handles the vanilla inventory, but that's as far as built-in support goes.

You can create your own serializer in two easy steps:

## Create a serializer class

This is just a class that extends ```LoadoutSerializer``` and implements it's two methods. Serialize is called to convert the player's inventory to a tag, and deserialize loads the tag back to the player. You can look at the vanilla serializer to get an idea of how it works, but the exact implementation will depend on the mod you're adding compatibility for.

## Register the serializer

This is as easy as adding one line in your mod's constructor, calling ```LoadoutSerializerRegistry.addSerializer(new CustomLoadoutSerializer())```, replacing ```CustomLoadoutSerializer``` with your serializer class. This registers it so that the mod automatically calls the serialization and deserialization.