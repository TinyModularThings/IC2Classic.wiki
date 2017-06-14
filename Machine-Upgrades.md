Machine Upgrades are upgrades that can be inserted directly into Machines.  

Percentage effects stack multiplicatively. For example, two Overclocker upgrades make machine run 169% faster (1.3\*1.3), at the cost of 256% power (1.6\*1.6). Non-percentage effects stack additively. Non-numeric effects stack independently.

## Overclocker Upgrade
The Overclocker Upgrade increases the speed and energy consumption of a machine. Note: Excessive overclocking can result in a machine's energy consumption being greater than its energy storage, in which case some form of Energy Storage Upgrade will be required to allow the machine to run at all. Additionally, machines cannot operate faster than one operation per tick. Any additional Overclockers after this point will still increase energy cost, but will not increase speed.

- Maximum stack size: 64
- Power consumption: +60% EU
- Processing speed: +30%

## Transformer Upgrade
The Transformer Upgrade increases energy tier of a machine, allowing it to accept higher voltage without explosion.

- Maximum stack size: 64
- Machine tier: +1 (Max 13)

## Energy Storage Upgrade
Energy Storage Upgrade increases internal energy storage of a machine.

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
Right Click on a Blocks Side and it will copy the direction the Side is facing. Shift Right Click for the opposite side.      
Right Click with the Side Inventory Key Pressed will set you as the owner of the Upgrade allowing you to take Items from Personal Safes.     
A Basic Import Upgrade imports every Time a machine is finishing a Operation or when the machine was 20 Ticks idle.   

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: 1 Item

## Import Upgrade
The Import Upgrade is a more advanced version of the Basic Import Upgrade. It automatically takes in full stacks of items from the selected machine side, however it consumes EU to operate. EU is consumed from the inserted machine's buffer.     
Unlike its basic version it will only import instantly if there is more then 3 Items consumed in the recipe.
If that parameter is not given it will be waiting 20 Ticks (worldTime) until it tries to import

- Maximum stack size: 64 
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)

## Basic Export Upgrade
The Basic Export Upgrade allows you to Export from the Machine to another Inventory.      
Right Click on a Blocks Side and it will copy the direction the Side is facing. Shift Right Click for the opposite side.      
Right Click with the Side Inventory Key Pressed will set you as the owner of the Upgrade allowing you to send Items into Personal Safes.      
A Basic Export Upgrade Exports every time a Machine is finishing a Operation or when a Machine was 20 Ticks idle.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: 1 Item

## Export Upgrade
The Export Upgrade is a more Advanced Version of a Basic Export Upgrade.
The Export Upgrade is a more advanced version of the Basic Export Upgrade. It attempts to export up to full stacks of produced items, however it consumes EU to operate. EU is consumed from the inserted machine's buffer.     
Unlike its basic version it will only export instantly if there is more then 2 Items in the output or if the stacksize of 1 Item is bigger then 3
If these parameters are not given it will be waiting 20 Ticks (worldTime) until it tries to export

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)

## Muffler Upgrade
The Muffler Upgrade simply reduces the loudness of your Machine.      
Making it that you can almost mute a noise Machine that starts annoying you.

- Maximum stack size: 64
- Machine volume: -20%

## Mute Upgrade
The Mute Upgrade is an upgraded version of a Sound Muffler Upgrade.
It disables all noise of a Machine including one from other upgrades.

- Maximum stack size: 1
- Machine volume: -100%

## Experience Collector Upgrade
The Experience Collector Upgrade collects experience as if player extracted items from machine. Upgrade loses some fraction of experience and only works for machines that can give it.

- Maximum stack size: 1
- Experience storage: 5000 (~21 Levels)
- Experience loss: 50%
- Power consumption: +5 EU

## Efficiency Upgrade
The Efficiency Upgrade reduces the power consumption of machines. Unlike other Upgrades, a single Efficiency Upgrade has minimal effect, so they must be stacked to have meaningful effects.

- Maximum stack size: 16
- Power consumption: -5% EU
- Maximum reduction: -56%

## Energy Multiplier Upgrade
The Energy Multiplier Upgrade is a very advanced version of the Energy Storage Upgrade that can drastically increase internal energy buffer. It multiplies the base energy storage of a machine, and stacks independently from Energy Storage Upgrades.

- Maximum stack size: 3
- Power storage: +100%

## Loudness Upgrade
The Loudness Upgrade is the inverted form of a Muffler Upgrade. It makes machines louder.

- Maximum stack size: 64
- Machine volume: +35%

## Round Robin Export Upgrade
The Round Robin Export Upgrade is advanced version of Export upgrade.    
The difference is that that you can set multiple directions in different slots and it will go through them.    
Now until it has send a List of Items to 1 side it will not switch not to the next direction.     
Exported slots will be defined by the machine itself. It can be either the current processing results or just whole inventory.      
The amount that get sent does not matter in that case. Just that it did send something.      
Using the Mode Switch Key while RightClicking the Upgrade allows you to switch between the slots.
Sneaking while doing that will clear that slot.

- Maximum stack size: 64
- Item transfer rate: up to 64 items
- Energy usage: 1 EU for 3 items (Minimum 1 EU)
- Direction slots: 4

## Slowness Upgrade
The Slowness Upgrade is the extreme opposite of the Overclocker Upgrade. The Slowness Upgrade significantly reduces the speed and energy cost of a machine. While these will stack with Overclocker Upgrades, their relative reduction in speed is greater than their relative reduction in energy cost; combining them is not efficient.

- Maximum stack size: 5
- Power consumption: -40% EU
- Processing speed: -50%

## Filtered Basic Import Upgrade
The Filtered Basic Import Upgrade is a upgraded version of a Basic Import Upgrade.     
The addition it is getting is a Inventory which allow you to decide which items are allowed and which not.     
On top of that there is a Invert Button which allows you to make it a blacklist.

- Maximum stack size: 64 (but effects to not stack)
- Item transfer rate: 1 Item
- Filtered Slots: 9

## Filtered Import Upgrade
The Filtered Import Upgrade is a upgraded version of a Import Upgrade.     
The addition it is getting is a Inventory which allow you to decide which items are allowed and which not.     
On top of that there is a Invert Button which allows you to make it a blacklist.    
It will also copy the same behavior from the none Filtered Import Upgrade.     
Also this upgrade can be upgraded to have a Exact Mode.    
When doing this the Import Upgrade loses the Ability to invert but it will import only items    
if their stacksize is bigger or equal to what you have set it to.     
The maximum Stacksize of this upgrade will be also set to 1 so stacking no longer works.

- Maximum stack size: 64 (upgraded: 1)
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)
- Filtered Slots: 9

## Filtered Basic Export Upgrade
The Filtered Basic Export Upgrade is a upgraded version of a Basic Export Upgrade.     
The addition it is getting is a Inventory which allow you to decide which items are allowed and which not.     
On top of that there is a Invert Button which allows you to make it a blacklist.

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: 1 Item
- Filtered Slots: 9

## Filtered Export Upgrade
The Filtered Export Upgrade is a upgraded version of a Export Upgrade.     
The addition it is getting is a Inventory which allow you to decide which items are allowed and which not.     
On top of that there is a Invert Button which allows you to make it a blacklist.
It also follows the same Export Rules as the Export Upgrade.
Also this upgrade can be upgraded to have a Exact Mode.    
When doing this the Export Upgrade loses the Ability to invert but it will Exports only items    
if their stacksize is bigger or equal to what you have set it to.     
It will also lose the ability to export instantly when a process was being finished.
The maximum Stacksize of this upgrade will be also set to 1 so stacking no longer works.

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)
- Filtered Slots: 9

## Basic Fluid Import Upgrade
The Basic Fluid Import Upgrade is the upgrade to move fluids around.       
It accesses a connecting machine to extract Fluids from there to insert it into the machine you have inserted into.
To define the side where it draws from you have to click on the side where to draw from while sneaking.      
Since this upgrade is very basic it transfers only a small amount.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB

## Fluid Import Upgrade
The Fluid Import Upgrade is the Upgraded Version of the Basic Fluid Import Upgraded.    
It provides a bigger transfer rate while using Electricty to transfer it.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU

## Basic Fluid Export Upgrade
The Basic Fluid Export Upgrade is the upgrade to move fluids around.       
It accesses a connecting machine to insert Fluids from the machine you have inserted into.
To define the side where it pushes to you have to click on the side where to draw from while sneaking.      
Since this upgrade is very basic it transfers only a small amount.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB

## Fluid Export Upgrade
The Fluid Export Upgrade is the Upgraded Version of the Basic Fluid Export Upgraded.    
It provides a bigger transfer rate while using Electricty to transfer it.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU

## Basic Filtered Fluid Import Upgrade
The Basic Filtered Fluid Import Upgrade is the Filtered Version of the Basic Fluid Import Upgrade.    
It allows you to set the filters on what fluids you want to import.      
But other then that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB
- Filtered Slots: 9

## Filtered Fluid Import Upgrade
The Filtered Fluid Import Upgrade is the Filtered Version of the Fluid Import Upgrade.    
It allows you to set the filters on what fluids you want to import.      
But other then that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU
- Filtered Slots: 9

## Basic Filtered Fluid Export Upgrade
The Basic Filtered Fluid Export Upgrade is the Filtered Version of the Basic Fluid Export Upgrade.    
It allows you to set the filters on what fluids you want to export.      
But other then that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 10mB
- Filtered Slots: 9

## Filtered Fluid Export Upgrade
The Filtered Fluid Export Upgrade is the Filtered Version of the Fluid Export Upgrade.    
It allows you to set the filters on what fluids you want to export.      
But other then that the upgrade is basically the same.     

- Maximum stack size: 64
- Maximum effective Stack Size in Machine: 9
- Fluid Transferlimit/t: 1000mB
- Energy Usage: 1EU for every 100mB with a minimum of 1EU
- Filtered Slots: 9

## Reactor Tracking Upgrade
The Reactor Track Upgrade is a basic Upgrade which allow you to track components with their durability.
This Upgrade is very basic and only allows you to replace components that are almost broken or disapeared.
To Track a reactor you set what you want to track, if it should be exporting Items that it tracks or if it should import items.     
Once that is done click on the Nuclear Reactor and then it will remember what to track on the reactor.     
Define a side and put it into a Machine/MachineBuffer that is connected to the Reactor (Chambers are fine too).    
It will automaticly try to add/remove components and check it frequently.    
This is the only way to detect if items need to replaced and where to place them.      
(Speigers Note: Its not the best upgrade and you can't do Complex reactors with it. I am aware of that. Sadly its the only way to track the durability of Components)

- Maximum stack size: 1
- Check Delay: 10 Ticks

## Cobblegen Upgrade
The Cobblegen Upgrade is a Upgrade that automatically Inserts 1 Piece of Cobblestone into the input slot of a machine.     
That happens every second. The more the Upgrade stacks the more Cobblestone you get per second.

- Maximum stack size: 64

## Crafting Upgrade


## Quantum Overclocker Upgrade
The Quantum Overclocker Upgrade is your Advanced Overclocker Upgrade.    
It provides more speed and has a reduced energycost increase which makes it the best Overclocker you will ever find.
Sadly it will come with a hefty price.      

- Maximum stack size: 64
- Power consumption: +30% EU
- Processing speed: +60%

## Efficient Sawblade Upgrade
The Efficient Sawblade Upgrade is a Sawmill Upgrade.     
This means it can be only used in a Sawmill, but it will increase output, speed and energycost by a tiny bit.

- Maximum stack size: 1
- Power consumption: +1 EU
- Processing speed: +2 Progress Extra/t
- Extra Output: +4 Items
- Durability: 1000

## Durable Sawblade Upgrade
The Durable Sawblade Upgrade is a Sawmill Upgrade.     
This means it can be only used in a Sawmill, but it will increase output, speed and energycost by a tiny bit.

- Maximum stack size: 1
- Power consumption: +2 EU
- Processing speed: +4 Progress Extra/t
- Extra Output: +2 Items
- Durability: 10000

## Creative Upgrade
The Creative Upgrade is basicly the upgrade that sets the machine to a godlike mode.     
Where the Machine processes Items instantly, using almost no Energy and also beeing auto charged.

- Maximum stack size: 64
- Power consumption: 0% EU
- Processing speed: 10000% (Basicly instant)
- Auto Charging