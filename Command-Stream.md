# CDMA / FIFO Commands:

CDMA commands are split into 32-bit words, the first of which contains the opcode as it's most significant nibble (in little endian), and other opcode-specific parameters in the less significant nibbles. After that word, a series of payload words might follow, depending on the opcode-parameters.

format:

    0oooxxxx xxxxxxxx xxxxxxxx xxxxxxxx
    o - opcode
    x - opcode specific

## opcodes

### setclass

format:

    0000oooo oooooooo iiiiiiii iimmmmmm
    o - offset
    i - class id
    m - mask

payload words: none

It's not entirely clear what this command does, but it seems to be related to the syncpt-stuff.

### incr:

format:

    0001oooo oooooooo cccccccc cccccccc
    o - offset
    c - count

payload words: 'count'

writes 'count' payload values to register 'offset' + n (where n is the payload index)

pseudocode: `for (int n = 0; n < count; ++n) registers[offset + n] = *payload++;`

### nonincr:

format:

    0002oooo oooooooo cccccccc cccccccc
    o - offset
    c - count

payload words: 'count'

rewrites register at 'offset' with 'count' payload values

pseudocode: `for (int n = 0; n < count; ++n) registers[offset] = *payload++;`

### mask:

format:

    0003oooo oooooooo mmmmmmmm mmmmmmmm
    o - offset
    m - mask

payload words: number of high bits in 'mask'.

writes a payload value to register 'offset' + n for every value where bit #n is set in 'mask'.

pseudocode: `for (int n = 0; n < count; ++n) if (mask & (1 << n)) registers[offset + n] = *payload++;`

### imm

format:

    0004oooo oooooooo vvvvvvvv vvvvvvvv
    o - offset
    v - value

payload words: none

writes 'value' to register 'offset'

pseudocode: `registers[offset] = value`

### other

There are more, but they seem to be unused by the user-mode drivers. Opcode 5 is 'restart', and opcode '6' is 'gather'.

It's not entirely clear what 'restart' does, but 'gather' seems to gather the command-stream from different memory addresses. In other words, it's somewhat similar to a 'call' command.

Encoders for these commands can be found [here](http://nv-tegra.nvidia.com/gitweb/?p=linux-2.6.git;a=blob;f=drivers/video/tegra/host/nvhost_hardware.h;h=f69f467dd64e3ca2058fb2ab36efff1234b8f4eb;hb=e5bc8c86174f909e5323167bbe9605c667d31b1a#l182).


## old information

    handle ec7797e0
    00003A40 02 00 04 14 00 00 00 00 FF FF 0F 00 09 00 54 33        |..............T3|
    00003A50 F0 FF FF 3E F0 FF FF 3E 35 00 40 47 79 07 26 4E        |...>...>5.@Gy.&N|
    00003A60 02 00 46 13 01 14 00 00 00 00 80 3F 02 00 4C 13        |..F........?..L.|
    00003A70 02 00 00 00 00 00 00 3F 01 00 00 20 16 02 00 00        |.......?... ....|
    00003A80 1B 00 52 33 00 00 80 44 00 00 80 44 00 00 80 44        |..R3...D...D...D|
    00003A90 00 00 80 44 03 00 58 13 00 F0 73 42 00 F0 73 42        |...D..X...sB..sB|
    00003AA0 14 AE DF 40 01 00 43 13 00 00 E0 B8 02 00 50 13        |...@..C.......P.|
    00003AB0 80 00 00 00 80 00 00 00 01 00 10 1E 00 00 00 00        |................|
    00003AC0 01 00 12 1E 00 00 00 00 01 00 13 1E 00 00 00 00        |................|
    00003AD0 01 00 12 1E 0D 00 01 00 01 00 11 1E 19 00 01 04        |................|
    00003AE0 01 00 03 19 02 00 00 00 01 00 15 1E 19 00 00 00        |................|
    00003AF0 01 00 16 1E 19 00 00 00 01 00 17 1E 19 00 00 00        |................|
    00003B00 01 00 18 1E 19 00 00 00 01 00 19 1E 19 00 00 00        |................|
    00003B10 01 00 1A 1E 19 00 00 00 01 00 1B 1E 19 00 00 00        |................|
    00003B20 04 00 48 13 00 00 80 3F 00 00 00 00 00 00 00 00        |..H....?........|
    00003B30 00 00 80 3F 01 00 27 4E 06 00 02 1A FF 01 00 00        |...?..'N........|
    00003B40 FF 01 00 00 FF 01 00 00 30 00 00 00 20 00 00 00        |........0... ...|
    00003B50 30 00 00 00 00 0E 00 4A 00 01 08 4A 06 00 02 1A        |0......J...J....|
    00003B60 FF 01 00 00 FF 01 00 00 FF 01 00 00 30 00 00 00        |............0...|
    00003B70 20 00 00 00 30 00 00 00 00 0E 00 4A 00 01 08 4A        | ...0......J...J|
    00003B80 10 06 03 44 06 00 02 1A FF 01 00 00 FF 01 00 00        |...D............|
    00003B90 FF 01 00 00 30 00 00 00 20 00 00 00 30 00 00 00        |....0... ...0...|
    00003BA0 00 0E 00 4A 00 01 08 4A 06 00 02 1A FF 01 00 00        |...J...J........|
    00003BB0 FF 01 00 00 FF 01 00 00 30 00 00 00 20 00 00 00        |........0... ...|
    00003BC0 30 00 00 00 00 0E 00 4A 00 01 08 4A 01 00 00 20        |0......J...J... |
    00003BD0 16 02 00 00                                            |................|

3AB0->3AB8 ("80 00 00 00 80 00 00 00") seems to be the framebuffer width and height.

It's the scissor-command.

glScissor(0x1, 0x2, 0x10, 0x20) generates (with GL_SCISSOR_TEST enabled):

    13500002 00010011 00020022

So, it seems the format is:

    LLLLRRRR BBBBTTTT

Another dump:

    handle eb82a4e0
    00003C08 06 00 02 1A FF 01 00 00 FF 01 00 00 FF 01 00 00        |................|
    00003C18 30 00 00 00 20 00 00 00 30 00 00 00 00 0E 00 4A        |0... ...0......J|
    00003C28 00 01 08 4A 06 00 0C 44 00 00 07 42 08 00 08 22        |...J...D...B..."|
    00003C38 00 00 00 3F 00 00 00 00 00 00 00 00 00 00 00 00        |...?............|
    00003C48 00 00 00 00 00 00 80 3F 00 00 C0 3F 00 00 00 00        |.......?...?....|
    00003C58 01 00 20 18 80 00 00 00 01 00 01 11 4D 00 00 00        |.. .........M...|
    00003C68 01 00 20 11 41 00 01 00 02 00 44 13 00 00 00 00        |.. .A.....D.....|
    00003C78 00 00 00 00 01 00 00 20 16 01 00 00 40 00 00 00        |....... ....@...|
    00003C88 01 00 09 20 03 00 03 16 00 18 00 00 01 0E 00 4A        |... ...........J|
    00003C98 01 00 00 20 16 02 00 00 40 00 00 00 01 00 09 20        |... ....@...... |
    00003CA8 04 00 03 16 00 18 00 00 01 00 01 1E EF BE AD DE        |................|
    00003CB8 01 00 02 1E EF BE AD DE 01 00 00 11 EF BE AD DE        |................|
    00003CC8 01 00 0C 11 00 00 00 00 02 00 22 11 00 00 00 C8        |..........".....|
    00003CD8 00 00 00 00 02 00 27 4E 01 00 00 20 16 02 00 00        |......'N... ....|
    00003CE8 01 00 00 20 16 01 00 00 40 00 00 00 01 00 09 20        |... ....@...... |
    00003CF8 06 00 03 16 00 18 00 00 40 00 00 00 01 00 0C 20        |........@...... |
    00003D08 06 00 00 03 00 18 00 00 01 00 00 20 16 01 00 00        |........... ....|
    00003D18 40 00 00 00 01 00 0C 20 01 00 00 03 00 18 00 00        |@...... ........|

Note:

    00003C38 00 00 00 3F 00 00 00 00 00 00 00 00 00 00 00 00        |...?............|
    0.5 in float -----^
    (this is a uniform)

It's the vertex-uniform upload command. Format:

    2208NNNN <N*FLOAT32>

[opcodes](http://nv-tegra.nvidia.com/gitweb/?p=linux-2.6.git;a=blob;f=drivers/video/tegra/host/nvhost_hardware.h;h=f69f467dd64e3ca2058fb2ab36efff1234b8f4eb;hb=e5bc8c86174f909e5323167bbe9605c667d31b1a#l182)
[registers?](http://nv-tegra.nvidia.com/gitweb/?p=linux-2.6.git;a=blob;f=drivers/video/tegra/host/3d_common.h;hb=3a68384b995b98781ef7f743b2b1bd98186aa6f0)