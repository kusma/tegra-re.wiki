The fragment shader seems to be split in several instruction streams:
* ALU (arithmetic logic unit)
* SFU (special function unit - rcp, sqrt, log, exp, sin, cos etc)
* TEX (texture lookup)

It seems the SFU unit can only get inputs from the ALU pipeline directly, and that the ALU pipe is the only one able to write outputs.

### ALU instruction word

|   Bits | Meaning                                             |
|-------:|:----------------------------------------------------|
|  0..11 | rA  (operand)                                       |
|     12 | Enable extended operands                            |
|     13 | ??? (indicates fixed10-write)                       |
| 14..19 | destination register index                          |
| 20..23 | ??? (seen with discard, indicates condition code?)  |
|     24 | saturate result (and MSB of condition code?)        |
| 25..26 | scale result                                        |
| 27..29 | ???                                                 |
| 30..31 | Opcode                                              |
| 32..33 | ???                                                 |
|     34 | ??? (seen when doing "rA * rB + rC * rC" etc)       |
| 35..36 | ???                                                 |
|     37 | ??? (seen when doing "rA * rB + rC * rC")           |
| 38..49 | rC  (operand)                                       |
|     50 | ??? (seen when doing "var + float(gl_FrontFacing)") |
| 51..62 | rB  (operand)                                       |
|     63 | ???                                                 |
 
The destination register index is dividable by two (bit 14 is cleared) for normal fp20 writes.

### destination register index

| decimal | Binary | Meaning                       | fixed10 |
|--------:|:------:|:------------------------------|:--------|
|      49 | 110001 | unconditionally kill fragment | 0       |
|      51 | 110011 |   conditionally kill fragment | 0       |

### ALU scale result

| vale | Scale result by |
|-----:|:----------------|
|    0 | 1.0             |
|    1 | 2.0             |
|    2 | 4.0             |
|    3 | 0.5             |

### ALU opcodes

| opcode | Mnemonic | Meaning                   | pseudo-code               |
|-------:|:--------:|:--------------------------|:--------------------------|
|      0 |    FMA   | Fused Multiply-Add        | rD = rA + rB * rC         |
|      1 |    MIN   | Minimum                   | rD = min(rA, rB) (?)      |
|      2 |    MAX   | Maximum                   | rD = max(rA, rB) (?)      |
|      3 |   CSEL   | Conditional select        | rD = rA > 0 ? rB : rC (?) |

### ALU operands

| Bit offset | Meaning                                             |
|-----------:|:----------------------------------------------------|
|          0 | multiply input by two                               |
|          1 | negate input                                        |
|          2 | take absolute value of input                        |
|          3 | read fixed10                                        |
|          4 | ??? (index == 31: differentiates between 0 and 1)   |
|      5..10 | register index                                      |
|         11 | read constant register                              |

Register index 60-63 are special (when not accessing constant registers). If 63, it returns 0.0 if bit 4 is 0, and 1.0 if it's 1. The multiply by two and negate modifiers works when it returns 1.0, otherwise unknown.
Register index 60-62 means embedded constants.

### extended operands

If extended operands are enabled (ALU bit 12), then the following indices are special:

| decimal | Binary | Meaning                   | fixed10 |
|--------:|:------:|:--------------------------|:--------|
|      16 | 010000 | fragment x-position       | 0       |
|      18 | 010010 | fragment y-position       | 0       |
|      22 | 010110 | polygon face (back/front) | 1       |