# Version 0.3.0
### **1.18 Update!**
- A simple update to Minecraft 1.18.2!
- No new features at this time, but hopefully more on the near horizon!

# Version 0.3.1
### **Bugfix: Flax Crop Growth**
- Flax crop blocks were incorrectly checking the light emissiveness of their location rather than the light level at that location. This prevented them from growing if the configured minimum light level for their growth was nonzero.

# Version 0.3.2
### **Bugfix: Server Crash while calculating Basket capture area**
- Fixed a crash-bug on dedicated servers related to the computation of the capture area of sideways **Basket** blocks.
### **Improvement: Basket Placement**
- When a player places a basket while crouching, the basket will orient such that the the open face of the basket is towards that player.
- Otherwise, the open face of the basket will face opposite of the solid face of the block it is placed against.
- This makes it easier to place a basket sideways on open ground without having to first place another block to place the basket against.
### **Improvement: Flax Crop**
- Flax crops can now be broken more quickly with **Shears** (and similar items from other mods, hopefully)
- By default, **Shears** will break **Flax Crops** twice as fast as by hand, but this can be changed in the configuration file.

# Version 0.3.3
### **Improvement: Silk Touch Retted Fiber Bales**
- With **Silk Touch** it is now possible to reclaim fully-retted fiber bales. For what purpose? You decide!
- Feature suggested by *ZephyrWindSpirit*, thank you!
### **Improvement: Compostable Everything!**
- What an oversight! How did this not occur to me?
- **Plant Fibers**, **Flax Seeds** and **Flax Flowers** (all types) create compost on par with low-quality items such as **Grass** or **Saplings** - 30% increment chance per item contributed.
- **Flax Stalks** and **Fiber Bales** (all types) create compost on par with higher-quality items such as **Apples** or **Melon Slices** - 65% increment chance per item contributed.
- Feature suggested by *ZephyrWindSpirit*, much gratitude!

# Version 0.3.4
### **Bugfix: Client Crash when playing on server with WilyTextiles not present**
- Fixed a crash caused by breaking blocks when playing on a server that does not have WilyTextiles installed
- Bug identified and investigated by *ZephyrWindSpirit*, thanks again!
### **Improvement: Visually stagger Flax Crop model placement**
- Visually staggers the placement of Flax Crop models in relation to the related block, much like other "tall plants" like **Roses** or **Tall Grass**
- Cosmetic only, no gameplay change - crop hitbox remains the same.
