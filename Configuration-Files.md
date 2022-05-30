# blocks.conf
## Block definition
This xml file defines all of the blocks that jmc2obj can export and what models they will use.
Each block is defined within a `<block>` element which has an `id` and `name` attribue along with a number of sub elements. `id` is the minecraft block id that this definition will apply to and `name` is the human readable name of the block.

For example the stone definition starts with `<block id="minecraft:stone" name="Stone">`

The elements that can be defined in the `<block>` element can depend on the model that is used, the ones that are always valid are:
* `<model>` - This is the name of the java class that will handle exporting this model, if absent, it defaults to `Registry` which will load the model from the chosen resource packs. The full list of models can be found [here](https://github.com/jmc2obj/j-mc-2-obj/tree/master/src/org/jmc/models), most are no longer used since transitioning to using resource pack models.

* `<occlusion>` - This defines how the block is seen by other blocks in terms of how solid it is, used in determining if other blocks should export faces on sides facing this block. Also determines if the map view will show the block.
  * full        - adj. faces are never drawn (default)
  * none        - adj. faces are always drawn
  * transparent - adj. faces are not drawn if they have the same block id
  * bottom      - the top face of the block below is not drawn
  * custom      - use special occlusion rules in model
  * volume      - occlusion for a transparent volume; similar to transparent, but also adds faces on boundaries with other block types 

* `<materials>` - A comma separated list of textures for the model to use to use. For most models the textures given are used for certain sides with the following patters: `all_sides` or `top_and_bottom, sides` or `top, sides, bottom` or `top, front, back, left, right, bottom` (`top, north, south, west, east, bottom`)

* `<waterlogged>` - `true` or `false`, default `false`. Some blocks are 'waterlogged' in game but do not save this in their blockstate, set waterlogged to true to make the block act waterlogged when this tag is missing.

## Mesh model
The `Mesh` model is one of the most customisable models, it allows loading in custom obj file to use but there are many options that you can apply to modify which obj is chosen and how it is transformed.

# textures.json
tbd

# entities.conf
tbd
