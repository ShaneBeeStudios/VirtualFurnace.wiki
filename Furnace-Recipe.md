By default the furnaces will not have any recipes, so let's quickly learn how to make some!

## Creating and Registering a Furnace Recipe
Let's cook some chicken :)
### Creating a recipe
```java
// Create a new FurnaceRecipe object
// PARAMS:
// NAMESPACED KEY = This is the key for your recipe. This API's UTIL class has a quick little
//                  method for getting namespaced keys linked to your plugin
// INGREDIENT = This will be the material that will be cooked
// RESULT = This will be the material that will result from cooking the ingredient
// COOK TIME = This is the time (in ticks) it'll take to cook this item
FurnaceRecipe cooked_chicken = new FurnaceRecipe(Util.getKey("cooked_chicken"), Material.CHICKEN, Material.COOKED_CHICKEN, 200);
```

#### Special Note:
At this time, recipe ingredients may only include items that can actually be cooked. IE: Items you can actually put in a furnace. I hope to fix this in the future to allow any material, regardless if Minecraft allows it or not.

### Registering a recipe
This is pretty darn easy to do.
```java
// We are now going to use our RecipeManager and register our new recipe
recipeManager.registerFurnaceRecipe(cooked_chicken);
```

That's it! Easy right? I bet you're hungry now, I know I am!