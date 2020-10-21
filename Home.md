# Welcome to the Chisel wiki!

Welcome to Chisel's resource of information related to the Chisel mod!

### Downloads

The official downloads are on the [CurseForge project](http://minecraft.curseforge.com/projects/chisel). People who like to live dangerously can try out our unstable, untested, and highly volatile builds on our [Jenkins](http://ci.tterrag.com/job/Chisel/). 

## Chisel, the Minecraft Mod for your Decorative Tastes

Chisel adds a tool and then some more that lets players pile their worlds with many decorative blocks! The common tool that lets them achieve this is, of course, the Chisel. It comes in a few material types for varying degrees of durability.

### Starting out

Please refer to [Just Enough Items](http://minecraft.curseforge.com/projects/just-enough-items-jei) for recipes. Players on Minecraft version 1.7.10 or before should check [Not Enough Items](http://minecraft.curseforge.com/projects/notenoughitems).

All players need is one iron and a stick to begin with the Chisel mod. <sub><sup>Unless someone used Minetweaker.</sup></sub> The recipe will be shown the whichever recipe mod.

Right-click with the chisel tool in the right hand (or the left hand, because that's how 1.9 rolls). This will open a gui with one big slot on the top left, rows of smaller slots on the top middle to top right, and then the player inventory on the bottom. 

![The chisel gui](http://i.imgur.com/fSaTHso.png)

The big slot is for inserting blocks or items. The rows of smaller slots will show the items you can chisel from that item in the big slot.

**TODO:** _Let players know which items are chiselable besides "Look at the Chisel Blocks in (N/J)EI"._

### Development

#### Making Non-Chisel blocks Chiselable

You can do this via IMC in 1.7.10.

`FMLInterModComms.sendMessage("chisel", "variation:add", "group|mod:block|meta");`

Replace "group" with the string name of the variation group you want to add the block to. Replace "mod" with the ModId string of your mod. Replace "block" with the registry name of your block. Replace "meta" with the meta id of the block. Here is an [example](https://github.com/BluSunrize/ImmersiveEngineering/blob/1.7.10/src/main/java/blusunrize/immersiveengineering/common/util/compat/ChiselHelper.java) from the Immersive Engineering mod.

#### Resourcepacking

Resource Pack developers can take full advantage of our customized json system to use our fancy CTM rendering.

#### Blockpacking

**TODO:** _???_