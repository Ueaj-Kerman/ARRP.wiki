https://github.com/Devan-Kerman/Unnamed/blob/1f4127f485e5a8b821de472faf8c023041f99089/src/main/java/net/devtech/unnamed/util/resource/ResourceGenerateable.java#L28
https://github.com/Devan-Kerman/Unnamed/blob/master/src/main/java/net/devtech/unnamed/registry/UItems.java

```json
{
  "variants": {
    "": {
      "model": "minecraft:block/acacia_planks"
    }
  }
}
```

```java
RuntimeResourcePack#addBlockState(JState.state(JState.variant(JState.model("minecraft:block/acacia_planks")))
```

```java
JState iron_block = state(variant(JState.model("block/iron_block")));
		JState oak_fence = state(multipart(JState.model("block/oak_fence_post")),
				multipart(JState.model("block/oak_fence_side").uvlock()).when(when().add("north", "true")),
				multipart(JState.model("block/oak_fence_side").y(90).uvlock()).when(when().add("east", "true")),
				multipart(JState.model("block/oak_fence_side").y(180).uvlock()).when(when().add("south", "true")),
				multipart(JState.model("block/oak_fence_side").y(270).uvlock()).when(when().add("west", "true")));

		JModel model = model().textures(textures().var("all", "block/bamboo_stalk").particle("block/bamboo_stalk"))
		                      .element(element().from(7, 0, 7).to(9, 16, 9)
		                                        .faces(faces().down(face("all").cullface(Direction.DOWN)
		                                                                       .uv(13, 4, 15, 6))
		                                                      .up(face("all").cullface(Direction.UP).uv(13, 0, 15, 2))
		                                                      .north(face("all").uv(9, 0, 11, 16))
		                                                      .south(face("all").uv(9, 0, 11, 16))
		                                                      .west(face("all").uv(9, 0, 11, 16))
		                                                      .east(face("all").uv(9, 0, 11, 16))));
```
## recipes
This section contains examples of runtime-generated JSON recipes.

### smithing
cobblestone + dirt -> ender chest:
```
        resources.addRecipe(new Identifier("arrp", "smithing0"), JRecipe.smithing(
                JIngredient.ingredient().item(
                        Items.COBBLESTONE
                ),
                JIngredient.ingredient().item(
                        Items.DIRT
                ),
                JResult.item(Items.ENDER_CHEST)
        ));
```
The above code generates a smithing recipe with identifier `arrp:smithing0`
that allows `cobblestone` to be combined with `dirt` to produce an `ender chest`.

The JSON equivalent of this recipe is 
```json
{
    "type": "smithing",
    "base": {
        "item": "minecraft:cobblestone"
    },
    "addition": {
        "item": "minecraft:dirt"
    },
    "result": {
        "item": "minecraft:ender_chest"
    }
}
```
stored in `src/main/resources/data/arrp/recipes/smithing0.json`.

### stonecutting
acacia boat -> 1 observer
```
        resources.addRecipe(new Identifier("arrp", "stonecutting0"), JRecipe.stonecutting(
                JIngredient.ingredient()
                        .item(Items.ACACIA_BOAT),
                JResult.itemStack(Items.OBSERVER, 1)
        ));
```
The above code generates a stonecutting recipe with identifier `arrp:stonecutting0`
that allows `acacia boat` to be converted to `1 observer`.

The JSON equivalent of this recipe is
```json
{
    "type": "stonecutting",
    "ingredient": {
        "item": "minecraft:acacia_boat"
    },
    "result": "minecraft:observer",
    "count": 1
}
```
stored in `src/main/resources/data/arrp/recipes/stonecutting0.json`.

(acacia boat || observer) -> 7 ender pearl
```
        resources.addRecipe(new Identifier("arrp", "stonecutting1"), JRecipe.stonecutting(
                JIngredient.ingredient()
                        .item(Items.OBSERVER)
                        .item(Items.ACACIA_BOAT),
                JResult.itemStack(Items.ENDER_PEARL, 7)
        ));
```
The above code generates a stonecutting recipe with identifier `arrp:stonecutting1`
that allows either `acacia boat` or `observer` to be converted to `7 ender pearls`.

This JSON equivalent of this recipe is
```json
{
    "type": "stonecutting",
    "ingredient": [
        {
            "item": "minecraft:observer"
        },
        {
            "item": "minecraft:acacia_boat"
        }
    ],
    "result": "minecraft:ender_pearl",
    "count": 7
}
```
stored in `src/main/resources/data/arrp/recipes/stonecutting1.json`.

### shapeless
dirt + (iron ingot || cobblestone) -> 2 anvil:
```
        resources.addRecipe(new Identifier("arrp", "shapeless0"), JRecipe.shapeless(
                JIngredients.ingredients()
                        .add(
                                JIngredient.ingredient()
                                        .item(Items.DIRT)
                        )
                        .add(
                                JIngredient.ingredient()
                                        .item(Items.IRON_INGOT)
                                        .item(Items.COBBLESTONE)
                        ),
                JResult.itemStack(Items.ANVIL, 2)
        ));
```
The above code generates a shapeless recipe with identifier `arrp:shapeless0` that allows `dirt` to be combined
with either `iron ingot` or `cobblestone` to produce `2 anvils`.

### shaped
(dirt || cobblestone) + wheat seeds -> 1 cobblestone:
```
        resources.addRecipe(new Identifier("arrp", "shaped0"), JRecipe.shaped(
                JPattern.pattern(
                        "   ",
                        "AB ",
                        "   "
                ),
                JKeys.keys()
                        .key("A",
                                JIngredient.ingredient()
                                        .item(Items.DIRT)
                                        .item(Items.COBBLESTONE)
                        )
                        .key("B",
                                JIngredient.ingredient()
                                        .item(Items.WHEAT_SEEDS)
                        ),
                JResult.item(Items.COBBLESTONE)
        ));
```
The above code generates a shaped recipe with identifier `arrp:shaped0` that allows either `dirt` or `cobblestone`
to be combined with `wheat seeds` to produce `1 cobblestone`.

### cooking
All vanilla cooking recipes have the same JSON format; 
thus, all of them can be generated in the same format as that which is shown in the following example,
in which `JRecipe.blasting` can be replaced with a call to a `JRecipe` cooking factory method of your choice: 
```
        resources.addRecipe(new Identifier("arrp", "blasting0"), JRecipe.blasting(
                JIngredient.ingredient()
                        .item(Items.SPRUCE_PLANKS)
                        .item(Items.COBBLESTONE)
                        .item(Items.DIRT),
                JResult.item(Items.BREAD)
        ).cookingTime(10).experience(2000));
```
The above code generates a blasting recipe that produces bread from
any one of `spruce planks`, `cobblestone` and `dirt` and 2000 experience points in 10 ticks.

Note that calling `cookingTime` and `experience` is optional if custom values are not required; Minecraft
will just set `cookingtime` and `experience` to their default values depending on the recipe type.

The JSON equivalent of this recipe is
```json
{
    "type": "blasting",
    "ingredient": [
        {
            "item": "minecraft:spruce_planks"
        },
        {
            "item": "minecraft:cobblestone"
        },
        {
            "item": "minecraft:dirt"
        }
    ],
    "result": "minecraft:bread",
    "experience": 2000,
    "cookingtime": 10
}
```
stored in `src/main/resources/data/arrp/recipes/blasting0.json`.
