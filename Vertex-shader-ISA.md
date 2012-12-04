The vertex shader seems to be a VLIW (4x32 bit = 128bit) architecture.

Instruction word #3

|   Bits | Meaning          |
|-------:|:-----------------|
| 14..15 | rB.w swizzle (?) |
| 16..17 | rB.z swizzle (?) |
| 18..19 | rB.y swizzle (?) |
| 20..21 | rB.x swizzle (?) |
|     22 | negate modifier  |

Instruction word #4

|   Bits | Meaning          |
|-------:|:-----------------|
| 12..16 | rD write-mask    |
