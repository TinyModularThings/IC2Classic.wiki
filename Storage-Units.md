The **Storage Units** are block-based EU storage. They generally output all the EU their tier allows.

The side with a dot is the output.

## Storage Units

### BatBox

Wooden and prone to catching on fire.

 - Storage: 40,000 EU
 - Transfer Rate: 32 EU/t
 - Tier: LV

### Multi Functional Electric storage(MFE)

Warranty void if dropped into void.

 - Storage: 600,000 EU
 - Transfer Rate: 128 EU/t
 - Tier: MV

### Multi Functional Storage Unit (MFSU)

A big mofo storage unit.

 - Storage: 10,000,000 EU
 - Transfer Rate: 512 EU/t
 - Tier: HV

### Plasma Energy Storage Unit

LuV! True LuV!

 - Storage: 1,000,000,000 EU
 - Transfer Rate: 32,768 EU/t
 - Tier: LuV

## Variable Storage

### Battery Station

Battery Station allows you to use any [[Batteries]] in a block as a Storage Unit. It bypasses any limits of batteries but cannot discharge tools or non-dischargable armor.

It has 3 Energy Modes: Low Energy Mode, High Energy Mode and Packet Mode.<br/>
 - Low Energy Mode makes the Battery Station output the first non-empty battery, left to right.
 - High Energy Mode makes the Battery Station output a sum of energy outputs of the batteries inside, rounded down to the closest tier. So, if there are 3 Energy crystals, their tier is MV, MV max output is 128 EU, the sum is 384 EU so the output is 128 EU because it's not enough to go HV. But if one more is added, the sum is 512 EU, which is HV, so the output is 512 EU.
 - Packet Mode simply connects all batteries in parallel, outputting a packet for every battery. Every packet has the tier of the battery it was emitted from.

It also has 3 Box Modes: BatBox Mode, Charging Bench Mode and Battery Station Mode. BatBox Mode allows both input and output, while Charging Bench Mode disables output and Battery Station Mode disables input.

 - Storage: Sum of battery storage
 - Transfer Rate: Variable
 - Tier: Input: 10 Output: Variable

### Creative Storage

All the energy you could ever want!

 - Transfer Rate: 1 - 536,870,912 EU/t
 - Packets: 1 - 100 P/t
 - Tier: ULV - UnkV