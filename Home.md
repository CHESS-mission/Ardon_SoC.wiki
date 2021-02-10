![](https://github.com/CHESS-mission/Ardon_SoC/blob/main/wiki/Chess_Soc.png)

# Resources
* [SpinalHDL Documentation](https://spinalhdl.github.io/SpinalDoc-RTD/) 
* [SpinalHDL Workshop (useful examples & UART)](https://github.com/SpinalHDL/SpinalWorkshop)

# Stuff that didn't work
This section describes things I tried to do but didn't manage to do (to avoid you a lot of frustration)
* I couldn't get SpinalHDLs simulator to run on windows. The problem is probably with the needed version/branch of verilator not being available. Everything works fine in Linux.
* I tried to connect the SpinalHDL AXI-APB-bridge with APB-components to a Xilinx Zedboard (Zynq SoC). I couldn't connect the AXI. This might be because of the AXI-shared used in SpinalHDL.