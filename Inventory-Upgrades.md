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
the Automation Upgrade is the most basic Inventory Upgrade.      
It changes that all Inventory slots can be accessed via any side.     
When you rigthclick with the Upgrade then it inverts the Effect.      
That means every slot can no longer be accessed.

- Upgrade Type: Slot Modifier

## Machine Access Upgrade
The Machine Access Upgrade allows you to Modify the Access Rule to a Machine.     
(Example: You can say: North = Export Only, Bottom = Import Only, South = Closed, East = In/Out)     
First thing you have to do is: Sneak Click on a Machine that will import the Machine Data from that Machine and load it into the Upgrade.     
Then you can RightClick on a BlockSide and it will modify the Access Rule based on the Side is looking at.     
If the Upgrade is not initialized it will not allow you to add any Modification to it.     
Also it will remember which Machine Type you laded from (Macerator for example) and if you try to add it to a Electric Furnace it will prevent adding data to it to prevent any Issues.

- Upgrade Type: Machine Modifier

## Rotation Dissable Upgrade
The Rotation Dissable Upgrade is very Basic.      
You put it into a Machine that supports Rotation and it will no longer Rotate Side Access.

- Upgrade Type: Machine Modifier

## Slot Type Upgrade
The Slot Type Upgrade is a bit more advanced then the other Inventory Upgrades.     
It allows you to set a group of Slots Based of their Type to each direction only.    
Like the Machine Access Upgrade do you need to Sneak Click to a Machine to initialize the Upgrade.     
But instead of Rightclicking onto BlockSides you will just need to right Click the Upgrade and it will open a gui for you.      
This gui contains a list of Names & 6 Buttons for each Name.       
These buttons allow you to say which Slot Type is accessable to which side.       
It can be any combination as you wish. But that will effect all slots of that type.     
Pressing the + & - Button allow you to scrol through the list if there is to many Entries to show at once.   
When you made Changes you have to Press the Save Button else the Changes will not be saved to the Upgrade.   
And when you install the Upgrade to a machine it counts for the same rules as Machine Access Upgrade,     
if it is a differend Machine Type then the Upgrade knows then it will be not activated in the Machine.

- Upgrade Type: Slot Modifier

## Slot Access Upgrade
The Slot Access Upgrade is basicly a combo of a Slot Side & Machine Access Upgrade.     
What this allows you to do is that you can define with this Upgrade the Access rule to each slot for each side.     
You can say: Slot 0 is you can only insert from the Top and all other sides can be only exported.     
This can be usefull in the case if you want to make differend things happen on a differend side.
One thing you have to keep in mind: Slot Access Rules are hardcoded.      
So you can not say to a slot that can be only inserted to extracting only.    
And another difference is: The Gui has 6 buttons for each slot and when you click them its modifying the AccessRule with it.     
Also you have to save changes by clicking the Save button.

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