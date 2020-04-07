One of the coolest things with this API, is the ability to create "Furnace Items". These are virtual furnaces attacked to item stacks. Players can hold the item and open their virtual furnace wherever they are. The other benefit is these virtual furnaces will tick no matter what, unlike normal furnaces which will only tick if the chunk they're in is loaded.

## How They Work
The simple explanation on how these virtual furnace items work is as follows:

When a virtual furnace is created, it is given a UUID. When linked to an ItemStack, the item stores the virtual furnace's uuid. When a player clicks whilst holding one of these items, the virtual furnace with the matching ID is then opened to the player.   
Simple right?

## Creating Furnace ItemStacks
We have a few methods to easily create some ItemStacks with attached furnaces. We will use the furnace manager to create these.
```java
// Use the create item with furnace method to create a new ItemStack with attached virtual furnace
// PARAMETERS
// NAME = This will be the name of the furnace UI itself NOT the name of the itemstack
// PROPERTIES = Furnace properties, You can use the pre-made ones or make your own
// MATERIAL = The material which this stack will be
// GLOWING = whether the item will glow like an enchanted item
ItemStack furnace_item = furnaceManager.createItemWithFurnace("Virtual Furnace", FurnaceProperties.FURNACE, Material.FURNACE, true);

// Same as above plus an optional consumer
// The consumer allows you to modify the virtual furnace before creation.
// You can for example add an input or fuel to the virtual furnace
ItemStack smoker_item = furnaceManager.createItemWithFurnace("Virtual Smoker", FurnaceProperties.SMOKER, Material.SMOKER, false, furnace -> {
    furnace.setInput(new ItemStack(Material.CHICKEN, 10));
    furnace.setFuel(new ItemStack(Material.COAL, 2));
});

// This method allows use to use a previously created item stack.
// Do not, the return will be a CLONE and will not modify the original itemstack
// PARAMETERS
// NAME = This will be the name of the furnace UI itself NOT the name of the itemstack
// PROPERTIES = Furnace properties, You can use the pre-made ones or make your own
// ITEMSTACK = The itemstack you wish to clone
// GLOWING = whether the item will glow like an enchanted item
ItemStack hand = player.getInventory().getItemInMainHand(); // <-- example stack we're gonna use. This will clone the player's held item
ItemStack furny = furnaceManager.createItemWithFurnace("Furny", FurnaceProperties.FURNACE, hand, true);

// Same as method above, but also including the consumer
// This again, allows us to modify the furnace before creating an item with it
ItemStack blast = furnaceManager.createItemWithFurnace("Virtual Blast", FurnaceProperties.BLAST_FURNACE, hand, false, furnace -> {
    furnace.setFuel(new ItemStack(Material.COAL, 10));
    furnace.setInput(new ItemStack(Material.IRON_ORE, 20));
});
```

Now these items can be given to a player, and as long as they don't lose them, they can be cooking forever.