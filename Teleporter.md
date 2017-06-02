Have you been looking for something to move from base to base with? maybe move chests of items around? or even move eu and fluids around!? well look no further!

The teleporter is versatile in nature but simple when you understand it. lets start with it being used by players for personal teleportation or mobs. first you must place it down. id advise placing it facing up, but it doesnt matter as long as whatever your teleporting is in the block-space in front of it or on top of it. put a power storage such as a mfsu next to it, with the power port facing the teleporter. the teleporter that is sending the object requires a redstone signal to kick start the teleport, the mfsu (_or any powerstorage unit_) needs to have enough power in it to teleport you or the entity (_calculations below_). you will also require a destination, so you will require atleast two of these, one in each location. however **both** sides will require power if being used to go back and forth, along with redstone signals. teleporters are linked with frequency transmitters by right clicking on one with the transmitter, then the opposite one. 

you can also teleport to teleporterhubs, or vice versa. however this is limited to only entities (_players, mobs, animals, etc_).

you want to move items around? prep your teleporters as before for personal teleporting but face the teleporter to a chest, or some sort of storage container (_this excludes ender chests and the sort_). again teleportation requires power and a redstone signal. the destination storage can be partially filled with items since the teleporter teleports as much as it can, anything that cant be teleported stays behind. 

moving power? use the previous item setup but instead put an mfsu (_or any ic2c powerstorage units_). teleporters still require power and redstone signals. you will require similar power storage units on both sides to send to and receive from. (_ex. batbox to batbox, mfsu to mfsu_). rotation of these do not matter. if you give the teleporter enough power you can teleport a full mfsu's stored power anywhere even to partially filled mfsu's.

need lava from the nether in the overworld, or water to nether? you can even transport fluids similar to items and power.

**the base eu cost can be calculated by using this formula**<br/>
W = the weight of the thing your teleporting

W(10 + distance in Blocks (_square math_)  ^ 0.7 (_if it is a dimswitch its 0.9_) * 5)

the weight of things:<br/>
Item: 100 (_% based of the stacksize vs max stacksize_) Weight<br/>
Animals, Minecart, Boats: 100 Weight<br/>
Players: 1000 Weight + Every Item in his inventory (_item calculation_),<br/>
Ghast: 2500 Weight<br/>
EnderDragon/Wither: 10000 Weight,<br/>
Monster/Animals/Villagers: 500 Weight + Inventory Weight.<br/>
Fluids: 1 Weight per 10 millibuckets of fluid.


