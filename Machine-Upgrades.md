Machine Upgrades are upgrades that can be inserted directly into Machines.  

Percentage effects stack multiplicatively. For example, two Overclocker upgrades make machine run 169% faster (1.3\*1.3), at the cost of 256% power (1.6\*1.6). Non-percentage effects stack additively. Non-numeric effects stack independently.

## Overclocker Upgrade
The Overclocker Upgrade increases the speed and energy consumption of a machine. Note: Excessive overclocking can result in a machine's energy consumption being greater than its energy storage, in which case some form of Energy Storage Upgrade will be required to allow the machine to run at all. Additionally, machines cannot operate faster than one operation per tick. Any additional Overclockers after this point will still increase energy cost, but will not increase speed.

- Maximum stack size: 64
- Power consumption: +60% EU
- Processing speed: +30%

## Transformer Upgrade
The Transformer Upgrade increases the energy tier of a machine, allowing it to accept a higher voltage without explosion.

- Maximum stack size: 64
- Machine tier: +1 (Max 13)

## Energy Storage Upgrade
The Energy Storage Upgrade increases the internal energy storage of a machine.

- Maximum stack size: 64
- Power storage: +10000 EU

## Redstone Sensitivity Upgrade
The Redstone Sensitivity Upgrade allows you to change redstone effect on a machine.    
A machine that required redstone signal will no longer need it.    

- Maximum stack size: 64
- Inverts: Redstone sensitivity 

## Redstone Inverter Upgrade
The Redstone Inverter Upgrade inverts the redstone signal requirement on a machine for a machine to operate. Machines that require a signal will not; machines that do not require a signal will need one.

- Maximum stack size: 64
- Inverts: Redstone requirement

## Basic Import Upgrade
The Basic Import Upgrade allows you to Import from another Inventory into a Machine.     
Right Click on a Block's Side and it will copy the direction the Side is facing. Shift Right Click for the opposite side.      
Right Clicking with the Side Inventory Key Pressed will set you as the owner of the Upgrade allowing you to take Items from Personal Safes.
A Basic Import Upgrade imports every Time a machine is finishing an Operation or when the machine is idle for 20 Ticks.   

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: 1 Item

## Import Upgrade
The Import Upgrade is a more advanced version of the Basic Import Upgrade. It automatically takes in full stacks of items from the selected machine side, however it consumes EU to operate. EU is consumed from the inserted machine's buffer.     
Unlike the basic import upgrade, it will only import instantly if there is more than 3 Items consumed in the recipe.
If that parameter is not given it will wait 20 Ticks (worldTime) until it tries to import. 

- Maximum stack size: 64 
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)

## Basic Export Upgrade
The Basic Export Upgrade allows you to Export from a Machine to another Inventory.      
Right Click on a Block's Side and it will copy the direction the Side is facing. Shift Right Click for the opposite side.      
Right Clicking with the Side Inventory Key Pressed will set you as the owner of the Upgrade allowing you to send Items into Personal Safes.
A Basic Export Upgrade Exports every time a Machine is finishing an Operation or when a Machine is idle for 20 ticks.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: 1 Item

## Export Upgrade
The Export Upgrade is a more Advanced Version of a Basic Export Upgrade.
It attempts to export up to full stacks of produced items, however it consumes EU to operate. EU is consumed from the inserted machine's buffer.     
Unlike the basic export upgrade, it will only export instantly if there is more then 2 Items in the output or if the stacksize of 1 Item is bigger than 3.
If these parameters are not given it will wait 20 Ticks (worldTime) until it tries to export.

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)

## Muffler Upgrade
The Muffler Upgrade simply reduces the loudness of your Machine.      
This allows you to almost mute a Machine that is annoying you.

- Maximum stack size: 64
- Machine volume: -20%

## Mute Upgrade
The Mute Upgrade is an upgraded version of a Sound Muffler Upgrade.
It disables all noise of a Machine including noises from other upgrades.

- Maximum stack size: 1
- Machine volume: -100%

## Experience Collector Upgrade
The Experience Collector Upgrade collects experience as if a player extracted items from the machine. This Upgrade loses a fraction of the experience and only works for machines that can provide experience. 

- Maximum stack size: 1
- Experience storage: 5000 (~21 Levels)
- Experience loss: 50%
- Power consumption: +5 EU

## Efficiency Upgrade
The Efficiency Upgrade reduces the power consumption of machines. Unlike other Upgrades, a single Efficiency Upgrade has a minimal effect, so they must be stacked to have a meaningful effect.

- Maximum stack size: 16
- Power consumption: -5% EU
- Maximum reduction: -56%

## Energy Multiplier Upgrade
The Energy Multiplier Upgrade is a very advanced version of the Energy Storage Upgrade that can drastically increase the internal energy buffer of a machine. It multiplies the base energy storage of a machine, and stacks independently from Energy Storage Upgrades.

- Maximum stack size: 3
- Power storage: +100%

## Loudness Upgrade
The Loudness Upgrade is an inverted version of the Muffler Upgrade. It makes machines louder.

- Maximum stack size: 64
- Machine volume: +35%

## Round Robin Export Upgrade
The Round Robin Export Upgrade is an advanced version of the Export upgrade.    
The difference is that that you can set multiple directions in different slots and it will cycle through them.    
Until it has sent a List of Items to 1 side it will not switch to the next direction.     
Exported slots will be defined by the machine itself. It can be either the current processing results or just whole inventory.
The amount that gets sent does not matter in that case. Just that it did send something.      
Using the Mode Switch Key while Right Clicking the Upgrade allows you to switch between the slots.
Sneaking while doing that will clear that slot.

- Maximum stack size: 64
- Item transfer rate: up to 64 items
- Energy usage: 1 EU for 3 items (Minimum 1 EU)
- Direction slots: 4

## Slowness Upgrade
The Slowness Upgrade is the extreme opposite of the Overclocker Upgrade. The Slowness Upgrade significantly reduces the speed and energy cost of a machine. While these will stack with Overclocker Upgrades, their relative reduction in speed is greater than their relative reduction in energy cost; combining them is inefficient.

- Maximum stack size: 5
- Power consumption: -40% EU
- Processing speed: -50%

## Filtered Basic Import Upgrade
The Filtered Basic Import Upgrade is an upgraded version of the Basic Import Upgrade.     
The addition it gets is an Inventory, which allows you to decide which items are allowed and which are not.     
On top of that there is an Invert Button, which allows you to make it a blacklist.

- Maximum stack size: 64 (but effects to not stack)
- Item transfer rate: 1 Item
- Filtered Slots: 9

## Filtered Import Upgrade
The Filtered Import Upgrade is an upgraded version of a Import Upgrade.     
The addition it gets is an Inventory, which allows you to decide which items are allowed and which are not.     
On top of that there is an Invert Button, which allows you to make it a blacklist.    
It will also copy the same behavior from the normal Import Upgrade.     
This upgrade can be upgraded to have a Exact Mode.    
When doing this the Import Upgrade loses the Ability to invert but it will only import items    
if their stacksize is bigger or equal to what you have set it to.     
The maximum Stacksize of this upgrade will be also set to 1 so stacking will not work. 

- Maximum stack size: 64 (upgraded: 1)
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)
- Filtered Slots: 9

## Filtered Basic Export Upgrade
The Filtered Basic Export Upgrade is a upgraded version of a Basic Export Upgrade.     
The addition it gets is an Inventory, which allows you to decide which items are allowed and which are not.     
On top of that there is an Invert Button, which allows you to make it a blacklist.

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: 1 Item
- Filtered Slots: 9

## Filtered Export Upgrade
The Filtered Export Upgrade is an upgraded version of the Export Upgrade.     
The addition it gets is an Inventory, which allows you to decide which items are allowed and which are not.     
On top of that there is an Invert Button, which allows you to make it a blacklist.  
It also follows the same Export Rules as the Export Upgrade.
This upgrade can be upgraded to have an Exact Mode.    
When doing this the Export Upgrade loses the Ability to invert but it will only Export items    
if their stacksize is bigger or equal to what you have it set to.     
It will also lose the ability to export instantly when a process is finished.
The maximum Stacksize of this upgrade will also be set to 1 so stacking will not work.

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)
- Filtered Slots: 9

## Basic Fluid Import Upgrade
The Basic Fluid Import Upgrade is an upgrade used to move fluids around.       
It accesses a connecting machine to extract Fluids from there and insert it into the machine you have inserted the upgrade into.
To define the side where it draws from you have to click on the side to draw from while sneaking.      
Since this upgrade is very basic it only transfers a small amount.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB

## Fluid Import Upgrade
The Fluid Import Upgrade is the Upgraded Version of the Basic Fluid Import Upgraded.    
It provides a greater transfer rate while using Electricity to transfer it.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU

## Basic Fluid Export Upgrade
The Basic Fluid Export Upgrade is an upgrade used to move fluids around.       
It accesses a connecting machine to insert Fluids into it from the machine you have inserted the upgrade into.
To define the side where it pushes to you have to click on the side to draw from while sneaking.      
Since this upgrade is very basic it only transfers a small amount.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB

## Fluid Export Upgrade
The Fluid Export Upgrade is the Upgraded Version of the Basic Fluid Export Upgraded.    
It provides a greater transfer rate while using Electricity to transfer it.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU

## Basic Filtered Fluid Import Upgrade
The Basic Filtered Fluid Import Upgrade is a Filtered Version of the Basic Fluid Import Upgrade.    
It allows you to set filters on what fluids you want to import.      
But other than that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB
- Filtered Slots: 9

## Filtered Fluid Import Upgrade
The Filtered Fluid Import Upgrade is a Filtered Version of the Fluid Import Upgrade.    
It allows you to set filters on what fluids you want to import.      
But other than that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU
- Filtered Slots: 9

## Basic Filtered Fluid Export Upgrade
The Basic Filtered Fluid Export Upgrade is a Filtered Version of the Basic Fluid Export Upgrade.    
It allows you to set filters on what fluids you want to export.      
But other than that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB
- Filtered Slots: 9

## Filtered Fluid Export Upgrade
The Filtered Fluid Export Upgrade is a Filtered Version of the Fluid Export Upgrade.    
It allows you to set filters on what fluids you want to export.      
But other than that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU
- Filtered Slots: 9

## Reactor Tracking Upgrade
The Reactor Track Upgrade is a basic Upgrade which allows you to track components with their durability.
This Upgrade is very basic and only allows you to replace components that are almost broken or have disappeared.
To Track a reactor you set what you want to track, if it should be exporting Items that it tracks or if it should import items.     
Once that is done click on the Nuclear Reactor and then it will remember what to track on the reactor.     
Define a side and put it into a Machine/MachineBuffer that is connected to the Reactor (Chambers are fine too).    
It will automatically try to add/remove components and check it frequently.    
This is the only way to detect if items need to replaced and where to place them.      
(Speiger's Note: It's not the best upgrade and you can't do Complex reactors with it. I am aware of that. Sadly it's the only way to track the durability of Components)

- Maximum stack size: 1
- Check Delay: 10 Ticks

## Cobblegen Upgrade
The Cobblegen Upgrade is an Upgrade that automatically Inserts 1 Piece of Cobblestone into the input slot of a machine.     
This happens every second. The more the Upgrade stacks the more Cobblestone you get per second.

- Maximum stack size: 64

## Crafting Upgrade


## Quantum Overclocker Upgrade
The Quantum Overclocker Upgrade is an Advanced Overclocker Upgrade.    
It provides more speed and has a reduced energy cost increase which makes it the best Overclocker you will ever find.
Sadly it will come with a hefty price.

- Maximum stack size: 64
- Power consumption: +30% EU
- Processing speed: +60%

## Efficient Sawblade Upgrade
The Efficient Sawblade Upgrade is a Sawmill Upgrade.     
This means it can be only used in a Sawmill. It will increase output, speed and energy cost by a tiny bit.

- Maximum stack size: 1
- Power consumption: +1 EU
- Processing speed: +2 Progress Extra/t
- Extra Output: +4 Items
- Durability: 1000

## Durable Sawblade Upgrade
The Durable Sawblade Upgrade is a Sawmill Upgrade.     
This means it can be only used in the Sawmill. It will increase output, speed and energy cost by a tiny bit.

- Maximum stack size: 1
- Power consumption: +2 EU
- Processing speed: +4 Progress Extra/t
- Extra Output: +2 Items
- Durability: 10000

## Creative Upgrade
The Creative Upgrade is basically the upgrade that sets the machine to a godlike mode.     
This means the Machine processes Items instantly, uses almost no Energy and also auto charges.

- Maximum stack size: 64
- Power consumption: 0% EU
- Processing speed: 10000% (Basically instant)
- Auto Charging