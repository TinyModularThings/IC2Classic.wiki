Machine Upgrades are upgrades that can be inserted directly into Machines.  

Percentage effects are stacking. Example: two overclocker upgrades make machine run 169% faster (1.3\*1.3), not 160% (1+2\*0.3). As result, each next such upgrade gives both more effect and more cost.  
Other effects are just summing.

## Overclocker Upgrade
The Overclocker Upgrade increases speed of a machine.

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
The Redstone Inverter Upgrade Invertes redstone requirement on a machine, which not ignores redstone signal.       
A machine that haven't required redstone signal will need it after inserting the upgrade.     

- Maximum stack size: 64
- Inverts: Redstone requirement

## Basic Import Upgrade
The Basic Import Upgrade allows you to Import from another Inventory into a Machine.     
Right Click on a Blocks Side and it will copy the direction the Side is facing. Shift Right Click for the opposite side.      
Right Click with the Side Inventory Key Pressed will set you as the owner of the Upgrade allowing you to take Items from Personal Safes.     
A Basic Import Upgrade imports every Time a machine is finishing a Operation or when the machine was 20 Ticks idle.   

- Maximum stack size: 64, but no stack-boost in a Machine
- Item transfer rate: 1 Item

## Import Upgrade
The Import Upgrade is a more Advanced Version of a Basic Import Upgrade.     
The only real difference is that it can import a lot more items and is using Energy to do that.    
The energy will be consumed from the internal machine buffer.     

- Maximum stack size: 64, but no stack-boost in a Machine
- Item transfer rate: Up to 64 Items
- Energy Usage: 1 EU for 3 Items (Minimum 1 EU)

## Basic Export Upgrade
The Basic Export Upgrade allows you to Export from the Machine to another Inventory.      
Right Click on a Blocks Side and it will copy the direction the Side is facing. Shift Right Click for the opposite side.      
Right Click with the Side Inventory Key Pressed will set you as the owner of the Upgrade allowing you to send Items into Personal Safes.      
A Basic Export Upgrade Exports every time a Machine is finishing a Operation or when a Machine was 20 Ticks idle.     

- Maximum stack size: 64, but no stack-boost in a Machine
- Item transfer rate: 1 Item

## Export Upgrade
The Export Upgrade is a more Advanced Version of a Basic Export Upgrade.     
The only real difference is that it can export a lot more items and uses energy to do that.     
The energy will be consumed from the internal machine buffer.     

- Maximum stack size: 64, but no stack-boost in a Machine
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
- Experience storage: 250 (~13 Levels)
- Experience loss: 90%

## Efficency Upgrade
The Efficency Upgrade is basicly a Power Consumer decreaser.     
You can put it into machines to let them use less power.
Only downside you need to have either a crazy power consumption or a lot of them to actually show a effect.

- Maximum stack size: 16
- Power consumption: -5% EU

## Energy Multiplier Upgrade
The Energy Multiplier Upgrade is a very advanced version of the Energy Storage Upgrade that can drastically increase internal energy buffer.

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
The Slowness Upgrade is the opposite of the Oveclocker upgrade just more drasticly.      
What it basicly does is slowing down your machine and reducing power consumption to make it more efficent.
But unlike the Efficency Upgrade this upgrade does decrease the power consumption a lot.

- Maximum stack size: 5
- Power consumption: -40% EU
- Processing speed: -50%