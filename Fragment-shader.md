The fragment shader seems to be split in several instruction streams:
* ALU (basic arithmetic)
* LUT/Complex unit (rcp, sqrt, log, exp, sin, cos etc)
* TEX (texture lookup) (?)

It seems the LUT unit can only get inputs from the ALU pipeline directly, and that the ALU pipe is the only one able to write outputs.