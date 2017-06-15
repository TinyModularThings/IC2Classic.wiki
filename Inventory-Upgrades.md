Inventory Upgrades are a customization Upgrade for Inventory Access to almost every Machine that IC2Classic adds.      
To add them you require a [[Machine Tool]] in Inventory Mode to access the special Inventory for them.       
Every Machine has 5 Inventory Upgrade Slots. And they get Processed from Left to right.     
The order can be important.      
There are Two Types of Inventory Upgrades.
- Slot Modifiers (Which effect slots of a machine)
- Machine Modifiers (Which effect the machine)

Machine Modifiers can be installed into every Machine that accepts Inventory Upgrades,    
while not every Machine can not Accept Slot Modifiers. (In This case Nuclear Reactors cant)

Also something to Keep in mind: Almost every Machine that is rotateable will rotate Machine Access with it.
So if you want to modify the left of your Machine you can do that and as soon you Rotate the Machine it will still be on the Left. That can be dissabled with a Rotation Dissable Upgrade.

## Automation Upgrade
The Automation Upgrade is the most basic Inventory Upgrade.      
It changes that all Inventory slots can be accessed via any side.     
When you rigthclick with the Upgrade then it inverts the Effect.      
That means every slot can no longer be accessed.

- Upgrade Type: Slot Modifier

## Machine Access Upgrade
The Machine Access Upgrade allows you to Modify the World Access on the Machine.    
In other words you can decide which side allows Item Inserection/Extraction.     
This Upgrade needs to be bound to a machine by shiftClicking onto a Machine with it.    
Once bound to a Machine it will only apply Effects to that type of machine.    
On top of that it will get the Default and the Master Rules of that Machine applied to the Upgrade,
and when you click on a Block side it will cycle through the Possible Configurations for that Side.    
Those are: Import/Export, Import, Export, None.    
The Master Rules define what rules you can choose from and those can not be overriden.    
That means if a masterRule is set to import you can't switch to Export or Import/Export.    
It still allows you to set it to None or Import but these are your limitations.    
Once you set your Rules you put this Upgrade via Machine Tool into the machines and the machine will apply them.     

- Upgrade Type: Machine Modifier

## Rotation Dissable Upgrade
The Rotation Dissable Upgrade is the Upgrade to Disable Inventory Rotation.      
When you define a Slot for the West Side (Left of the machine) it will always be on the left side when you look from the Front.    
This Upgrade will basically force that the Slot stays on the West and not Rotate with it.

- Upgrade Type: Machine Modifier

## Slot Type Upgrade
The Slot Type Upgrade is the Upgrade to define Slot Groups to Sides which can be seen from the world.     
This Upgrade needs to be bound to a machine by shiftClicking onto a Machine with it.    
Once bound to a Machine it will only apply Effects to that type of machine,    
on top of that it will receive all Slot Groups (Types) from the Machine.    
To Modify the Slot Groups you RightClick the Upgrade.    
It will open a Gui with all Slot Groups and a list of Buttons underneath them defining the sides they should be accessed from.    
By toggleing them you enable/disable the Visiblity of that Slot Group from that side.
Once done you click the save button to Apply the Changes and put the Upgrade via Machine Tool into the machine to apply the Effects to it.    
SideNote: This Upgrade will add and remove Slot Visiblity based on how you set it.

- Upgrade Type: Slot Modifier

## Slot Access Upgrade
The Slot Access Upgrade is the Upgrade that allows you to define which Insertion/Extraction rules Apply.      
These can be defined per Inventory Slot and Side.     
These Rules are: Import/Export, Import, Export, None.    
This Upgrade needs to be bound to machine which can be done by SneakClicking on to it.     
Once bound it will apply the effects only to that type of Machine,     
on top of that it will receive all the default and master rules for each slot.    
Like the Machine Access Upgrade you can not modify the MasterRules but you can move inside their range.    
If the master Rules says: Import then you can't say Export or Export/Import you are limited to Import or None.    
To Modify the Rules you Rightclick the Upgrade.    
It will open a Gui with all the Slots with buttons underneath them providing the Respective Sides and their Current Rules.     
Clicking on to these Buttons will Cycle through the possible Access Rules.     
Once done you click the save button to Apply the Changes and put the Upgrade via Machine Tool into the machine to apply the Effects to it.    

- Upgrade Type: Slot Modifier

## Slot Side Upgrade
The Slot Side Upgrade is advanced Version of the Slot Type Upgrade.     
The only difference is instead of defining Access via Slot type you can define Slots themselves which side it can be accessed from.     
Everything else is the same as the Slot Type Upgrade.

- Upgrade Type: Slot Modifier

## Redstone Deconductor Upgrade
The Redstone Deconductor Upgrade is a upgrade that allows you to turn a Machine into a Glass Block.     
It will not turn it literaly into a Glass Block but it gets the redstone behavior of a Glass Block.     
That basicly allows that the machine gets powered by a redstone signal but the signal will not travel through it.    

- Upgrade Type: Machine Modifier

## Slot Diversity Upgrade
The Slot Diversity Upgrade is a Upgrade which allowes no longer Items to be placed in 2 Differend Slots.    
This means you can only insert 1 Slot 1 Item. This counts only for InWorld Interaction like Hoppers or Upgrades.     
This also can be affected by Slot Access Upgrade since this effects only slots that can be seen from that side.    
Which allows to make differend combos.     
If more then 1 Slot of 1 Item/Block is found it blocks the insertion of these items.

- Upgrade Type: Slot Modiifer


## Stack Diversity Upgrade
The Stack Diversity Upgrade is a Upgrade Extension to the Slot Diversity Upgrade.     
That means it requires that Upgrade to work.
What it does it changes the 1 Item per slot and not more to 1 Stack per Item in the seen Inventory Slots.     
Which means you can have 2 Slots filled with the same item but it will not block the insertion until you have more then 1 Full Stack in the Inventory.

- Upgrade Type: Slot Modiifer