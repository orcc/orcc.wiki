This user guide provides directions to obtain RTL descriptions from RVC-CAL descriptions using Orcc and Vivado HLS tools.
* Compile RVC-CAL network to C++ and VHDL code using Orcc's HLS backend.
* Compile the C++ code to VHDL with Vivado HLS.
* Synthesise the VHDL from Orcc and Vivado HLS to an FPGA using Xilinx ISE.
 
 
This compilation sequence is supported by the following software tools:
* Eclipse (with Orcc installed)
* Xilinx ISE Design toolset
* Xilinx Vivado HLS

# Write a very simple Network
## Setup a new Orcc projet
<dl>
  <dd>First of all you need to create a new Orcc project in Eclipse (File > New > Other...). You can name it AddOrcc (for example):</dd>
</dl>
![](http://i.imgur.com/dO9ctBN.png?1)![](http://i.imgur.com/nVL4auB.png?1)
<dl>
  <dd>Then you can make a new package (File > New > Package):</dd>
</dl>
![](http://i.imgur.com/sFNxvnJ.png?1)
## Implements actors
<dl>
  <dd>You should implement each actor using RVC-CAL language. For each actor, you have to create a standard file. For example, the first actor to implement have to be written in the file Add.cal and so on:</dd>
</dl>
<dl>
<dt>Add.cal source:</dt>
</dl>
![](http://i.imgur.com/28Dneoe.png?1)
<dl>
<dt>Data.cal source:</dt>
</dl>
![](http://i.imgur.com/c908Yia.png?1)
<dl>
<dt>Actor1.cal source:</dt>
</dl>
![](http://i.imgur.com/oLD9R7V.png?1)
<dl>
<dt>Actor2.cal source:</dt>
</dl>
![](http://i.imgur.com/Irg2hTx.png?1)
<dl>
<dt>Actor3.cal source:</dt>
</dl>
![](http://i.imgur.com/HkrZFwq.png?1)
## Build the Orcc network
<dl>
  <dd>You have to create a new Orcc Network (File > New > Other...) and a new Orcc Subnetwork. Name the top Network TopAddOrcc.xdf and the subnetwork AddOrcc.xdf:</dd>
</dl>
![](http://i.imgur.com/eAVt9Sk.png?1)
![](http://i.imgur.com/7evbWTT.png?1)![](http://i.imgur.com/IFwr4WO.png?1)
<dl>
  <dd>Try to reproduce the following top network and the subnetwork using the palette on the right of the network editor:</dd> 
</dl>
* Instance Actor1 is associated to the actor Actor1.cal
* Instance Actor2 is associated to the actor Actor2.cal
* Instance Actor3 is associated to the actor Actor3.cal
* Instance AddOrcc is associated to the subnetwork AddOrcc.xdf
![](http://i.imgur.com/W5xL4fF.png?1)
![](http://i.imgur.com/1ZYxHjD.png?1)
<dl>
# Compile the HLS BACKEND
<dl>
  <dd>As for video decoder programming, Actor1 and Actor 2 import data files and Actor3 prints the results. In the C Backend you should use the Top Network (TopAddOrcc.xdf) to recuperate data as TXT files. However, in the HLS Backend, you should use the subNetwork (AddOrcc.xdf) and then simulate it using the TXT files.</dd> 
</dl>