This list just mentions changes that needs to be done and which things are missing or are wrong.

[[Miner]]:
- Differend Tools in miner (drills/MiningLaser) have the miner operate at differend speeds and changes the cost of it.
- Miner has a Config to increase its inventory Tier to HV so HV Batteries can be inserted.
- Enchantment on drills/mininglaser effects speed & energy cost.
- Cost info for tools is missing.<br/>

  Tool Speed List:
  - Mining Drill: 200 Ticks (10 second) per block mined. (No boost) (Enchantment Support)
  - Diamond Drill: 66 ticks (3,3 seconds) per block Mined. (3 Ticks boost per tick) (14 EU energy Cost increase/t) (Enchantment Support)
  - Mining Laser: 2 Ticks (0.1 second) per block mined. (100 Ticks boost per tick) (80 EU energy Cost increase/t) (No Enchantment Support)

  Efficiency Enchantment Speed Boost:
  - lvl 1: 2 Ticks boost.
  - lvl 2: 5 ticks boost.
  - lvl 3: 10 ticks boost.
  - lvl 4: 17 ticks boost.
  - lvl 5: 26 ticks boost. 
   
  Enchantment Cost Modifiers (if eu cost modifier is below 0 eu it stops at 0 EU): 
  - Efficiency: Equal to Speed Boost Increase. (just as a increase)
  - Unbreaking: 
    - lvl 1: 2 EU reduction
    - lvl 2: 8 EU reduction
    - lvl 3: 18 EU reduction
  

[[Canning Machine]]:
- The new Two modes where it refills refillable items (like Condensators or Reflectors)

[[Adv Machines]]:
- Missing Power info (Storage, Usage)

[[Frequency Transmitter]]:
- Missing Air Right Click removes the current stored position

[[Insulation Cutter]]:
- Durability info of 512 is missing.

[[Dynamite Remote]]:
- Remote Only detonates loaded & Same dimension Dynamite Sticks. And it doesnt delete them all after a call.
It stores the ones which didnt detonate.

[[Thermometer]]:
- Missing info of Durability (200)

[[Cells]]:
- Some Special Cells like the Air cell (which provides air with a Scuba Helmet) is missing in there.

[[Treetap]]:
- Durability info is missing (16),
- When multi click on resin spots with Tree tap it drains them completly and also prevents them from refilling.

[[Wrench]]:
- Wrench interaction information is completly wrong.
- Normal Click will try to rotate it towards the side you click it on.
- Sneak Click will try to rotate it twowards the opposite side you clicked on.
- Alt key + Normal Click will rotate it clockwise on facing.
- Alt key + Sneak Click will rotate it anti clockwise on facing.
- When facing fails it tries to do some special action that the machine could have. (Like Multipart luminators or others)
- If that fails then it tries to pickup the machine.
- The success chance is not defined by the wrench. Its defined by the machine which is depeinging on the tier.
- Rotation cost 1 Durability,
- Special Action costs 5 Durability
- Picking up takes 10 Durability.

[[Electric Wrench]]:
- Electric Wrench turns durability into EU. 1 Durability cost = 50EU
- The Electric Wrench has a 10% loss reduction chance modifier (80% turns into 88%)
- On top of that the Fortune Enchantment reduces the loss rate by 3% per level: (lvl 0: 88%, lvl 1: 90,64%, lvl 2: 91,67%, lvl 3: 94.4201% of getting it back)
- If that is not enough for you you have the optional Lossless mode which will prevent a loss of a machine. It takes a big chunk of power, but only if the Machine would have been lost.
- Lossless mode has a limit. You can use it only 15 times. that means you can save only 15 machines from beeing lost. (it consumes only the point if a machine would have been lost)


[[Explosives]]:
- Needs complete rewrite...

[[Construction Foam (CF)]]:
- Needs complete rewrite...