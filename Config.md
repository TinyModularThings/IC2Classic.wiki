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

###WorldGen
The WorldGen Category is all about things that spawn in the World.
Is it ores, Trees or how much of each spawns.

####


```
		
		//WorldGen
		add(new ConfigEntry(flag, "worldgen", "enableWorldGenTreeRubber", "Enable generation of rubber trees in the world", "WorldGenTreeRubber", true));
		add(new ConfigEntry(flag, "worldgen", "enableWorldGenOreCopper", "Enable generation of copper in the world", "WorldGenOreCopper", true));
		add(new ConfigEntry(flag, "worldgen", "enableWorldGenOreSilver", "Enable generation of silver in the world", "WorldGenOreSilver", true));
		add(new ConfigEntry(flag, "worldgen", "enableWorldGenOreTin", "Enable generation of tin in the world", "WorldGenOreTin", true));
		add(new ConfigEntry(flag, "worldgen", "enableWorldGenOreUranium", "Enable generation of uranium in the world", "WorldGenOreUranium", true));
		add(new ConfigEntry(ronr, "worldgen", "oreDensityFactor", "Factor to adjust the ore generation rate", "oreDensityFactor", 1F));
		
		//Features
		add(new ConfigEntry(flag, "features", "enableQuantumSpeedOnSprint", "Enable activation of the quantum leggings' speed boost when sprinting instead of holding the boost key", "QuantumSpeedOnSprint", true));
//		add(new ConfigEntry(flag, "features", "enableLossLessWrench", "Enable that that the IC2 Wrench is lossless", "LossLessWrench", false));
		add(new ConfigEntry(flag, "features", "enableChargePadUpgradeAnySide", "Enable that you can upgrade Chargepads from any side", "ChargePadUpgradeAnySide", false));
		add(new ConfigEntry(flag, "features", "enableTeleporterInventory", "Enable calculation of inventory weight when going through a teleporter", "TeleporterInventory", true));
		add(new ConfigEntry(flag, "features", "enableIC2EasyMode", "Enable IC2 easy mode dissables explosions of Machines and melting of cables", "IC2EasyMode", false));
		add(new ConfigEntry(flag, "features", "enableSpecialElectricArmor", "Enables the feature that electric armor absorbs Electric Damage", "SpecialElectricArmor", true));
		add(new ConfigEntry(flag, "features", "enableMinerLapotron", "Enable usage of lapotron crystals on miners", "MinerLapotron", true));
		add(new ConfigEntry(flag, "features", "enableBurningScrap", "Enable burning of scrap in a generator", "BurningScrap", true));
		add(new ConfigEntry(flag, "features", "enableHardEnrichedUran", "Enable Harder Enriched Uranium Processing. Making it not so easy to create", "HardEnrichedUran", false).setGameRestart());
		add(new ConfigEntry(flag, "features", "enableSteelRecipes", "Enable that Refined Iron gets replaced with Steel in Recipes", "SteelRecipes", false).addCallback(new SteelCallback()).setGameRestart());
		add(new ConfigEntry(flag, "features", "enableElytraWindEffect", "Enables on the ServerSide that Wind Can Effect EytraFlight", "ElytraServer", false).setGameRestart());
		add(new ConfigEntry(flag, "features", "enableElytraPlayerEffect", "Enables for the Player to be Effected by the WindEffect", "ElytraClient", false).setWorldRestart());
		add(new ConfigEntry(innr, "features", "reactorPlannerMaxTicks", "Sets the max tick per tick config in the ReactorPlanner", "reactorPlannerMaxTicks", 1000).addLimiter(new ReactorPlannerChecker()));
		add(new ConfigEntry(ronr, "features", "enableEnergyBurn", "Enables that whenever a cable burns or a machine explodes a fire can spawn. Range: 0-1. 0 = Dissabled (0%) 1 = 100%", "energyBurn", 0F).addLimiter(new EnergyBurnChecker()));
		add(new ConfigEntry(innr, "features", "enetRenderLimit", "Sets the Render Limit for the Enet Renderer. Increasing can cause more lag when activly used default: 5", "renderLimit", 5).addLimiter(new EnetRendererLimiter()));
		
		//Balance
		add(new ConfigEntry(innr, "balance", "energyGeneratorBase", "Base energy generation values - increase those for higher energy yield", "energyGeneratorBase", 10).setWorldRestart());
		add(new ConfigEntry(ronr, "balance", "energyGeneratorScrap", "", "ScrapGenerator", 12.5F).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorLiquid", "", "liquidGenerator", 100).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorGeo", "", "energyGeneratorGeo", 20).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorThermal", "", "thermalEnergy", 25).setWorldRestart());
		add(new ConfigEntry(ronr, "balance", "energyGeneratorThermalPassive", "", "thermalEnergyPassive", 1F).setWorldRestart());
		add(new ConfigEntry(innr, "balance", "energyGeneratorWater", "", "energyGeneratorWater", 100).setWorldRestart());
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