This list just mentions changes that needs to be done and which things are missing or are wrong.

[[Canning Machine]]:
- The new Two modes where it refills refillable items (like Condensators or Reflectors)
- To Above: I (Ninja) have begun adding a list of the refillable items, but need more information from Speiger (I will receive). I am aware of no "modes", except that new things were added. I will contact Speiger about this, and hopefully get this removed from the Fix List!

[[Machines]]
- Electroylzer references Paladines old AdvMachine class not the Charged Electroylzer.

[[Adv Machines]]:
- Missing Power info (Storage, Usage)
- Charged Electrolyzer has invalid data. Needs a recheck. 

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

[[Debug Item (Admin)]]:  
- Needs more information