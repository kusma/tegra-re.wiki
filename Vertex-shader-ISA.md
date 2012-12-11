The vertex shader seems to be a VLIW (128bit) architecture.

|    Bits | Meaning       |
|--------:|:--------------|
|   0..12 | ???           |
|  13..16 | rD write-mask |
|  28..31 | opcode (?)    |
|  32..45 | ???           |
|  46..47 | rB.w swizzle  |
|  48..49 | rB.z swizzle  |
|  50..51 | rB.y swizzle  |
|  52..53 | rB.x swizzle  |
|      54 | rB negate     |
|  55..62 | ???           |
|  63..64 | rA.w swizzle  |
|  65..66 | rA.z swizzle  |
|  67..68 | rA.y swizzle  |
|  69..70 | rA.x swizzle  |
|      71 | rA negate     |
| 72..128 | ???           |
