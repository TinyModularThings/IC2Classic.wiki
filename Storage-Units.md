# Storage Units

|                 Name                   | Tier | Capacity, eU  | Voltage, eU
| -------------------------------------- | ---- | ------------: | --------------:
| Batbox                                 |  LV  |        40,000 |      32
| MFE (Multi-functional energy storage)  |  MV  |       600,000 |     128
| MFSU (Multi-funct. storage unit)       |  HV  |    10,000,000 |     512
| Plasma Energy Storage Unit             | LuV  | 1,000,000,000 |  32,768
| Battery station                        | var. |      variable |    var.
| _Creative Storage_                     | var. |      variable |    var.

+ Batbox is flammable.  
+ Battery Station is special storage that works as container for battery-items.  
  It has 3 operation modes:
  - normal;
  - charge only;
  - discharge only.  

  It has 3 energy modes:
  - "Low energy" - uses first non-empty battery only;
  - "High energy" - 
    > output a sum of energy outputs of the batteries inside, rounded down to the closest tier. So, if there are 3 Energy crystals, their tier is MV, MV max output is 128 EU, the sum is 384 EU so the output is 128 EU because it's not enough to go HV. But if one more is added, the sum is 512 EU, which is HV, so the output is 512 EU.
  - "Packet mode" - uses all at once, a packet for every battery
  