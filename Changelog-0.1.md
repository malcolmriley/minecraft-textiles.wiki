# Version 0.1.0
### **Feature:** Fabrics
- Can be used in crafting wherever **Wool** can, such as in **Beds** or **Banners** or **Carpets**
- Obtainable from other textiles such as **Silk Thread** or **Twine**, or from **Wool** at a 4:5 yield, or by crafting **White Fabric** with **Dyes**.
- These bolts of **Fabric** are placeable in-world for aesthetic purposes
- Available in the 16 standard colors and one "undyed" color
### **Feature:** Villager Trading
- The **Wandering Trader** will occasionally deal in **Fabric**. This feature can be disabled in the configuration.
- **Shepherd Villagers** of sufficient level will sometimes sell **Fabric**. By default, they must be of level **Journeyman** or higher. This feature can be configured: It can be disabled, and the minimum skill level can be set.
### **Feature:** Flaxseed Oil
- A **Flaxseed Oil Bottle** can be crafted using two **Flax Seeds** and a **Glass Bottle**.
- A **Flaxseed Oil Bucket** can be crafted using six **Flax Seeds** and a **Bucket**.
- **Flaxseed Oil Buckets** are useable as fuel in a **Furnace**, they aren't quite as good as **Coal**.
### **Feature:** Wood Staining
- A means of recoloring wooden items so convincingly that they can't be distinguished from the real thing!
- **Wood Stain** is made from **Flaxseed Oil** and **Brown Mushrooms**. It can be used to darken wood item types, from **Birch** -> **Oak** -> **Spruce** -> **Dark Oak**, or from **Jungle** -> **Acacia**.
- **Wood Bleach** is the reverse of **Wood Stain** and is crafted from **Flaxseed Oil** and **Red Mushrooms**. It can be used to lighten wood plank types, from **Dark Oak** -> **Spruce** -> **Oak** -> **Birch**, or **Acacia** -> **Jungle** -> **Birch**.
- Additionally, **Birch** wooden items can be converted into **Jungle** wooden items using **Wood Stain** and any kind of **Pink Dye** as a little help to get started.

# Version 0.1.1
## Improvements
### **Improvements: Fabric Blocks**
- **Fabric Blocks** are now flammable and will be incinerated by **Fire** and **Lava**.
- Flowing fluids (such as water) will displace **Fabric Blocks**, dropping them.

### **Improvements: Compatibility**
- **Flax Stalks** item now tagged as `forge:crops/flax` for use in other mod crafting recipes that use that tag.

### **Improvements: Flax Crop**
- Blocks of the **Flax Crop** will now break somewhat faster.

# Version 0.1.2
### **Bugfix: Villager Trading**
- **Fixed:** The Villager Trading feature did not properly distinguish between Villager professions, causing textile trades to be added to all villager professions and not just Shepherds.

# Version 0.1.3
### **Bugfix: Fabric Blocks**
- **Fixed:** Bolts of Fabric placed in close proximity would trigger model face culling, creating visible "gaps" in the model since the inbuilt models aren't full-cube.
- **Fixed:** Bolts of Fabric of different colors could not be placed on top of eachother due to faulty position validity checks.

# Version 0.1.4
### **Bugfix: Flax Crops**
- **Fixed:** There was an error in the flax crop light level checking that caused the block to check against how much light it was emitting, rather than how much light it was receiving.

### **Internal Changes**
- Upgraded ForgeGradle
