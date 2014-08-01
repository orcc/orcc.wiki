# Compile RVC-CAL program using the HLS BACKEND
<dl>
  <dd>As for video decoder programming, Actor1 and Actor 2 import data and Actor3 prints the results. 
</dl>
## Run your network as...

* Run > Run Configurations 
* In Compilation settings > Backend, select HLS (Experimental).
* Specify an output folder: D:\addOrcc for example. A folder named HLSBackend will be created automatically.
* In Options > compile XDF network, set the XDF name as org.ietr.addorcc.AddOrcc (The subnetwork):
![](http://i.imgur.com/TYpaRq5.png?1)
<dl>
  <dd> If Orcc generation of the HLS Backend succeded, the compilation console shows the following:</dd> 
</dl>
![](http://i.imgur.com/0z0Cqua.png?1)
<dl>
  <dd>Check the output folder "HLSBackend" and see what has been generated:</dd> 
</dl>
![](http://i.imgur.com/eAq1FCi.png?1)
* Batch Command Folder:
1. Command.bat to generate HDL files for the Whole network.
2. Command_Actor.bat to generate HDL files for one actor individually.
* Actor.cpp: c code of the actor
* 
<dl>
  <dd> We will explain in what stage each file will be useful in the following steps. </dd> 
</dl>                                             


                                            