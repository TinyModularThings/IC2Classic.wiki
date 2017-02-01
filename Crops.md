Most of the focus of IndustrialCraft 2 is on the machinery and the industry. Why not apply industry to other things too, like agriculture? **Crops** are IC2's answer to that question. Crops are grown by planting ordinary growable plants onto "Cropsticks" (made from sticks, look like sticks when placed on a farm plot, the item is actually just called "Crop" though). [For clarity: this article will refer to the actual plants as "Crops", and the 'Crop' block as "Cropsticks".] Once fully grown, Crops can spread to adjacent Cropsticks, and if an empty Cropstick has two or more grown Crops around it, those other Crops can "crossbreed", creating potentially a completely different plant. Most Crops require crossbreeding to access.

Additionally, all Crops have three statistics: Growth, Yield, and Resistance. 
* Growth decreases the amount of time required for a Crop to grow to full size. It also increases the rate at which the Crop spreads and crossbreeds... and at very high levels, can cause adjacent Cropsticks to be overrun by Weeds.
* Yield increases the number of items dropped when a Crop is harvested.
* Resistance slightly reduces the rate at which a Crop spreads, but makes it less likely to be destroyed by Weeds. It also increases a Crop's ability to survive without Fertilizer or Hydration.

As Crops spread, they copy their previous stats, however whenever Crops crossbreed, the resulting plant will have randomly better (or worse) stats than the average of the parents.

Cropsticks themselves are TileEntities, with a set of properties in themselves.
* Nutrients are added by using Fertilizer items on Cropsticks
* Hydration is added by using Hydration Cells on Cropsticks
* Weed-Ex, when applied to a Cropstick, significantly reduces the rate at which Weeds try to spread to that set of sticks. However, if used excessively, it will also randomly reduce the stats of any Crops grown on those sticks.

The total stats of a Crop, as well as its 'tier', determine the amount of Nutrients and Hydration consumed per crop growth tick. One crop growth tick occurrs every 256 server ticks (12.8 seconds), which also means that as long as Crops are hydrated and fertilized, they have a constant growth rate. If, however, the total stats on a Crop are too high, it may become extremely difficult to sustain its hydration and fertilization, and Crops with very high resource demands will likely die if they hit a growth tick with no Nutrients or Hydration.

A full list of possible growable Crops in IC2 Classic:
- [Wheat](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#wheat)
- [Pumpkin](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#pumpkin)
- [Melon](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#melon)
- [Dandelion](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#dandelion)
- [Rose](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#rose)
- [Blackthorn](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#blackthorn)
- [Tulip](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#tulip)
- [Cyazint](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#cyazint)
- [Venomilia](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#venomilia)
- [Reed](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#reed)
- [Sticky Reed](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#sticky-reed)
- [Cocoa Beans](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#cocoa-beans)
- [Ferru](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#ferru)
- [Aurelia](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#aurelia)
- [Redwheat](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#redwheat)
- [Nether Wart](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#nether-wart)
- [Terra Wart](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#terra-wart)
- [Coffee](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#coffee)
- [Hops](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#hops)
- [Carrots](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#carrots)
- [Potato](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#potato)
- [Red Mushroom](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#red-mushroom)
- [Brown Mushroom](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#brown-mushroom)
- [Cactus](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#cactus)
- [Tea](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#tea)
- [Beet Roots](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#beet-roots)
- [Oak Sapling](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#oak-sapling)
- [Birch Sapling](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#birch-sapling)
- [Spruce Sapling](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#spruce-sapling)
- [Jungle Sapling](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#jungle-sapling)
- [Acacia Sapling](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#acacia-sapling)
- [Dark Oak Sapling](https://github.com/TinyModularThings/IC2Classic/wiki/CropList#dark-oak-sapling)

#### Crop Breeding Logic
The IC2 Crop breeding Logic was always never fully Explained.     
That should be changed now.    

Ok how does the Crop Breeding logic work.
- First Step: 
If the crop is set to breed then you have every Crop Tick a 33% Chance that crops try to actually breed.
If that is given it ask all Horizontal Coliding Blocks if they want to join in with the breeding process.    
That means basicly when you have 4 crops around it it could end that only 2 join in.    
This can be modified by the [Crop Dificulty](https://github.com/TinyModularThings/IC2Classic/wiki/Config#cropdifficulty).     
If we think of the default setting you have 20% Chance per crop that it joins in. Provided that the crop is ready to breed.    
If more then 2 Crops did decide to join in on Breeding then the Second Step kicks in.      
- Second Step:     
In this step the most important logic Kicks in. The Decider Logic.     
This Logic Decides which crops are actually possible to come out, which will be decided in these steps:
   - 1: It combines all Breeding Crops that are joined in into 1 list.
   - 2: Then it compares all Possible Crops (Weed Exluded) with the Breeding Crops and adds Points to them
The points are caluclated like this:


NOT FINISHED YET