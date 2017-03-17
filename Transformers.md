Transformer, essentially, takes one packet of higher voltage and sends a few packets of smaller one.  
Redstone signal inverts this, allowing to turn lower voltage into higher one.  

Sides with single circle are for smaller voltage and one with multiple - for higher.

|      Name       | Lower voltage | Higher voltage | Internal Storage
| --------------- | ------------: | -------------: | ---------------:
| LV-transformer  | 32 EU         | 128 EU         | 256 EU
| MV-transformer  | 128 EU        | 512 EU         | 1,024 EU
| HV-transformer  | 512 EU        | 2,048 EU       | 4,048 EU
| EV-transformer  | 2,048 EU      | 8,096 EU       | 16,384 EU
| IV-transformer  | 8,096 EU      | 32,768 EU      | 65,536 EU

### Adjustable-Transformer

Adjustable Transformer is a little different. It can take in any voltage up to LuV, but instead of turning it into 4 smaller packets, it can be configured in GUI to output any voltage up to LuV in up to 32 packets. The 4-dot side is an input.

 - Lower Tier: ULV-LuV (1-32767 EU/t)
 - Upper Tier: LuV
 - Packets: 1 - 32 P/t
 - Internal Storage: 32 - 1,048,544 EU
