# Import

Make sure you import the class in your script:

```zenscript
import mods.novelties.Oven;
```
# Methods:
## addShaped
```zenscript
Oven.addShaped(IItemStack output, IIngredient[] inputs, int cookTime, @Optional float xp, @Optional IItemStack[] replacements)
```
## addShapeless
```zenscript
Oven.addShapeless(IItemStack output, IIngredient[] inputs, int cookTime, @Optional float xp, @Optional IItemStack[] replacements)
```
## addShapedMirrored
```zenscript
Oven.addShapedMirrored(IItemStack output, IIngredient[] inputs, int cookTime, @Optional float xp, @Optional IItemStack[] replacements)
```
## clear
```zenscript
Oven.clear() //clears all registered Oven recipes
```
# Notes:
* Arrays (inputs, replacements) must contain 9 items. This doesn't affect crafting for recipes of smaller size (2x2, 1x3 etc).
* Outputs and replacements must be specific items and do not accept oredictionary.