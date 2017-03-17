Transformer, essentially, takes one packet of higher voltage and sends a few packets of smaller one.  
Redstone signal inverts this, allowing to turn lower voltage into higher one.  

Sides with single circle are for smaller voltage and one with multiple - for higher.

|      Name       | Lower voltage | Higher voltage | Internal Storage
| --------------- | ------------: | -------------: | ---------------:
| LV-transformer  | 32 eU         | 128 eU         | 256 eU
| MV-transformer  | 128 eU        | 512 eU         | 1,024 eU
| HV-transformer  | 512 eU        | 2,048 eU       | 4,048 eU
| EV-transformer  | 2,048 eU      | 8,096 eU       | 16,384 eU
| IV-transformer  | 8,096 eU      | 32,768 eU      | 65,536 eU

### Adjustable-Transformer

Adjustable Transformer is a little different. It can take in any voltage up to LuV but instead of turning it into 4 smaller packets it can be configured in GUI to output any voltage up to LuV in up to 32 packets. The 4-dot side is an input.

 - Lower Tier: ULV-LuV (1-32767 EU/t)
 - Upper Tier: LuV
 - Packets: 1 - 32 P/t
 - Internal Storage: 32 - 1,048,544 EU
