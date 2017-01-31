Every mod has a Config. IndustrialCraft Classic is no exception.    
In this page you will find a detailed explanation for each config entry.

###Crafting
This category defines all configs around Recipes of things

####EnableCraftingBucket
Enables the Bucket Recipe which requires Tin instead of Iron.
- Requires Game-Restart
- Valid Inputs: true / false


####EnableCraftingGlowstoneDust
Enables the Hidden Recipe to create a Glowstone Dust out of other Resources
- Requires Game-Restart
- Valid Inputs: true / false


####EnableCraftingGunpowder
Enables the Hidden Recipe to create a Gunpowder out of other Resources
- Requires Game-Restart
- Valid Inputs: true / false


####EnableCraftingITnt
Enables the Recipe for Industrial TNT which allows you to get new Type of TNT
which doesnt kill Items.
- Requires Game-Restart
- Valid Inputs: true / false


####EnableCraftingNuke
Enables the Recipe for the Nuke which allows to get a Mega Explosion.
- Requires Game-Restart
- Valid Inputs: true / false


####EnableCraftingRail
Enables the Optional Recipe for Rails beeing made out of Bronze.
- Requires Game-Restart
- Valid Inputs: true / false


####EnableCraftingPiston
Enables the Optional Recipes for Pistons using differend Metals instead of pure iron    
allowing to reduce the Iron consumtion a bit.
- Requires Game-Restart
- Valid Inputs: true / false


####EnableSecretRecipeHiding
Enables that Secret Recipes will be hidden from you. This includes some Optional Recipes and UUMatter recipes.
- Valid Inputs: true / false


####EnableKeepSameMachineRecipes
This Enables that Recipes for Machines can be the same input with differend Input Requirement amount    
without ignoring the newly added Recipes.
- Requires Game-Restart
- Valid Inputs: true / false
- Note: For Modpackdesigners made


####EnableFurnaceRecipeVanillaShare
Enables that the Electric Furnace shares Recipes with the Vanilla Furnace.    
This includes only Recipes that were added via the IC2Furnace RecipeList.    
It basicly allows you to make Electric Furnaces Special.
- Requires Game-Restart
- Valid Inputs: true / false
- Note: For Modpackdesigners made


####RecyclerBlacklist
This Config allows you to add a Blacklist to the Recycler things that you dont want to have recycled.    
There is a basic format to apply something to the Recycler Blacklist.    
- Item/Block, No Meta: minecraft:stick
- Item/Block: minecraft:coal-1
- OreDictionary: ore:ingotCopper
- Requires Game-Restart
- Note: For Modpackdesigners made


####DissableBronzeTools
This config removes the Bronze Tools Recipes and their Visiblity in minecraft completly.    
It was a requested feature because of to many types of the same kind.     
- Requires Game-Restart
- Valid Inputs: true / false


####EnableSteelRecipes
This Config Replaces all Recipes that Require Refined Iron to require Steel.     
That will increase the difficulty a lot.    
This config will auto Dissable if the OreDictionary doesnt contain a Steel Ingot Entry.    
- Requires Game-Restart
- Valid Inputs: true / false


###WorldGen
The WorldGen Category is all about things that spawn in the World.
Is it ores, Trees or how much of each spawns.

####EnableWorldGenTreeRubber
This config enables if IC2 RubberTrees should spawn. Note: You need rubber to get into the mod.    
So make sure you have another way of spawning rubber
- Valid Inputs: true / false


####EnableWorldGenOreCopper
Enables that Copper Ore spawns in the Overworld. Another Note: Make sure you have another mod    
that spawns copper if you want to play this mod.
- Valid Inputs: true / false


####EnableWorldGenOreSilver
Enables that Silver Ore spawns in the Overworld. Another Note: Make sure you have another mod    
that spawns Silver if you want to play this mod.
- Valid Inputs: true / false


####EnableWorldGenOreTin
Enables that Tin Ore spawns in the Overworld. Another Note: Make sure you have another mod    
that spawns Tin if you want to play this mod.
- Valid Inputs: true / false


####EnableWorldGenOreUranium
Enables that Uranium Ore spawns in the Overworld. Another Note: Make sure you have another mod    
that spawns Uranium if you want to play this mod.
- Valid Inputs: true / false


####OreDensityFactor
This config decides how much Ore Spawns in the world and also how deep it spawn.    
If your think that your IC2 Ores spawn to much or to less then you can modify this number.    
Note: This effects all active oreSpawns Except Rubbertrees.
- Valid Inputs: Anything bigger or Equal to 0


###Features
The Feature category are special options to things that are in the game they allow you to decide
what you actually want and what not. These can be most of the time be changed all the time on the fly.

####EnableQuantumSpeedOnSprint
This Enables if you get a Quantum boost while running or if you have to press the [Boost Key](https://github.com/TinyModularThings/IC2Classic/wiki/Keybindings#boost-key),      
It effects only the Quantum Armor in IC2Classic.    
- Valid Inputs: true / false


####EnableChargePadUpgradeAnySide
This config effects [[Charge Pads]] if they have Special Upgrades installed,
by default when PVP Upgrades are installed into the ChargePads these lock the access on all sides,
but the bottom. This config can override it.
- Valid Inputs: true / false


####EnableTeleporterInventory
This Enables that the Teleporter / TeleporterHub are teleporting a Player with its inventory or not,     
When this is dissabled and the Teleporter teleports you then it will drop your inventory beforehand     
so keep that in mind.
- Valid Inputs: true / false

####EnableIC2EasyMode
This config is for all those People who hate Explosions and Cable Melting in IC2,     
what it basicly does it prevents MachineExplosions and Cable Melting,     
But when a Machine/Cable would break it cuts the EnergyFlow.     
that means you cant trick the system. You have to still take care of stuff while not risking things.
- Valid Inputs: true / false


####EnableSpecialElectricArmor
This Config Enables that Electric Armor gets Charged from EUDamage.     
So Cable ShockDamage or TeslaCoil Damage charge the armor.
But this feature has a catch,     
If your armor is full anything that can not be aborbed will be applied as damage.
This can be prevented by standing on the ground while having on Electric Boots.
Lightning also Charges you but anything that could not be absorbed or put into the ground    
will be applied as Damage. So if you absorb 1 EU the rest get applied as damage.     
It provides 10 Million EU.
- Valid Inputs: true / false

####EnableMinerLapotron
This Config changes the Tier of the Miner and the Ranged Pump to be increased by 2 Tiers    
It basicly allows you to use a Lapotron Crystal in these machines while it wouldn't been possible before     
- Valid Inputs: true / false


####EnableBurningScrap
This Config enables that you can burn scrap in any fuel user.    
- Valid Inputs: true / false


####EnableHardEnrichedUran
This Enables that easy Enriched Uranium Ingot into Enriched Uranium Cell are removed.     
To get the differend type of Uranium Cells you have to use Reactor Breeding.    
- Valid Inputs: true / false
- Requires Game-Restart


####EnableElytraWindEffect
This Config Enables that the IC2 Wind Simulation supports or works against the Elytra Flight,     
based of the wind and the player Direction.     
- Valid Inputs: true / false
- Requires Game-Restart


####EnableElytraPlayerEffect
This Config Enables that you get actually Effected by the IC2Wind.     
Every Player can decide if he wants that kind of effect.     
But also it makes flying overall harder.    
- Valid Inputs: true / false
- Requires World-Reload/Server-Relog


####ReactorPlannerMaxTicks
This Config Sets the Maximum Ticks a Reactor Planner can do at maximum,    
because the Simulation itself can be really Lagging if you have it set high and have a big setup.     
- Valid Inputs: anything bigger or equal to 10 Ticks


####EnableEnergyBurn
This Config Enables and Sets the Chance of the features when cables burn that they leave a fire Behind.
What it basicly adds is a new level of actual base management since Fires can start in wooden bases if you make a mistake.    
- Valid Inputs: Anything in range of 0-1


####EnetRenderLimit
The EnergyNet Renderer is a extra Level of showing you what the EnergyNet has decided on path building.    
Now there is a way where people can actually share views of that kind of renderer.      
The problem is weak computers can be overloaded if something gets spammed.    
This Config basicly sends a limit of how many renderers you can have active at once.   
- Valid Inputs: anything bigger or equal to 5


###Balance
This Category is about PowerGen balance in terms of how much Energy Each generator produces.    
There are two types of Configs in this area and we go a bit differend from what you already saw,    
Because it would be a lot repeating Text and it makes it way easier.    
There are 2 differend types of PowerGen Config.
- % Modifier Production, which is basicly you decide on how much % of the default production is 
created. They do default to most of the time to 100% but can be set between 0-100.000 to give a limit.     
- Actual Production config these configs apply the production you have typed in directly.     
If you say 50EU then it produces 50EU if you say 5 it produces 5.    
 
I think i made my point clear.

####% Modifiers
- EnergyGeneratorLiquid: Modifies the production of the Liquid Fuel generator. Its a overall modifier.
- EnergyGeneratorThermalPassive: Modifies the Power Production through the Heat Collection.
- EnergyGeneratorWater: Modifies the Passive Powere Production of the Watermill.
- EnergyGeneratorWaterLV:
- EnergyGeneratorWaterLV:
- EnergyGeneratorWaterLV:

####


####
```
		//Balance
		add(new ConfigEntry(innr, "balance", "energyGeneratorBase", "Base energy generation values - increase those for higher energy yield", "energyGeneratorBase", 10).setWorldRestart());
		add(new ConfigEntry(ronr, "balance", "energyGeneratorScrap", "", "ScrapGenerator", 12.5F).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorGeo", "", "energyGeneratorGeo", 20).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorThermal", "", "thermalEnergy", 25).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorWaterLV", "", "energyGeneratorWaterLV", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorWaterMV", "", "energyGeneratorWaterMV", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorWaterHV", "", "energyGeneratorWaterHV", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorSolar", "", "energyGeneratorSolar", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorSolarLV", "", "energyGeneratorSolarLV", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorSolarMV", "", "energyGeneratorSolarMV", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorSolarHV", "", "energyGeneratorSolarHV", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorSolarTurbine", "", "energyGeneratorSolarTurbine", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorWind", "", "energyGeneratorWind", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorNuclear", "", "energyGeneratorNuclear", 5).setWorldRestart());
		add(new ConfigEntry(ronr, "balance", "electricSuitAbsorbtionScale", "Sets the Absorbtion Ratio of Electric Armor", "electricSuitAbsorbtionScale", 1F).addLimiter(new ElectricArmorChecker(false)));
		add(new ConfigEntry(ronr, "balance", "electricSuitEnergyCostModifier", "Modifies the Energy Cost per damage", "electricSuitEnergyCostModifier", 1F).addLimiter(new ElectricArmorChecker(true)));
		add(new ConfigEntry(innr, "balance", "cropDifficulty", "Defines the Difficulty Level of Crops. 0 = Very Easy, 1 = Easy, 2 = Normal, 3 = Hard. This effects CropGrowth, Breeding, And StatBreeding", "CropDifficulty", 2).addLimiter(new CropDifficultyLimiter()).setWorldRestart());
		
		//World
		add(new ConfigEntry(ronr, "world", "explosionPowerNuke", "Explosion power of a nuke, where TNT is 4", "explosionPowerNuke", 35F));
		add(new ConfigEntry(ronr, "world", "explosionPowerReactorMax", "Maximum explosion power of a nuclear reactor, where TNT is 4", "explosionPowerReactorMax", 45F));
		add(new ConfigEntry(innr, "world", "maxWindChangeDelay", "Sets the Maxium Time for the WindSimulator to Update.", "maxWindChangeDelay", 6000));
		add(new ConfigEntry(innr, "world", "maxWindStreams", "change how many wind streams exist, nr between 1-20", "maxWindStreams", 5).addLimiter(new WindStreamChecker()).setWorldRestart());
		add(new ConfigEntry(flag, "world", "useRealisticWind", "enables the Realistic Wind Simulator. Makes the Classic Windmills anywhere efficent but less worth", "useRealisticWind", false).setWorldRestart());
		
		//Sound
		add(new ConfigEntry(flag, "sounds", "enableSounds", "", "enableSounds", true));
		add(new ConfigEntry(innr, "sounds", "soundSourceLimit", "Maximum number of audio sources, only change if you know what you're doing", "soundSourceLimit", 32));
		add(new ConfigEntry(ronr, "sounds", "Master Sound Volume", "Master Volume that you can change ingame. Please do not change it. If you really want to then do a number between 0-1", "masterVolume", 0.5F).addLimiter(SoundCheck.instance));
		add(new ConfigEntry(ronr, "sounds", "Tile Sound Volume", "Master Volume for all Machines from IC2. Please do not change it. If you really want to then do a number between 0-1", "blockMasterVolume", 1F).addLimiter(SoundCheck.instance));
		add(new ConfigEntry(ronr, "sounds", "Equippet Item Sound Volume", "Master Volume for all Items that play Sounds in your Hand from IC2. Please do not change it. If you really want to then do a number between 0-1", "currentItemMasterVolume", 1F).addLimiter(SoundCheck.instance));
		add(new ConfigEntry(ronr, "sounds", "Backpack Sound Volume", "Master Volume for all Backpack Items that play Sounds from IC2. Please do not change it. If you really want to then do a number between 0-1", "currentBackpackMasterVolume", 1F).addLimiter(SoundCheck.instance));
		
		//Client
		add(new ConfigEntry(flag, "client", "enableKeysInGuis", "Enable IC2 Keybinding Detection is active even if a gui is Open", "KeysInGuis", true));
		add(new ConfigEntry(innr, "client", "cropRenderMode", "Custom Config to ensure a CropRendering mode, 0 = Facing, 1 = MCRenderSettings, 2 = Fast. IC2Classic does not change anything there at the moment. But if a addon changes crop Renderring that is here to control it", "cropRenderMode", 1).addLimiter(new CropLimiter()));
		
```