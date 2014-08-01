# Compile the HLS BACKEND
<dl>
  <dd>As for video decoder programming, Actor1 and Actor 2 import data files and Actor3 prints the results. In the C Backend you should use the Top Network (TopAddOrcc.xdf) to recuperate data. However, in the HLS Backend, you should use the subNetwork with input and output ports(AddOrcc.xdf).</dd> 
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
  <dd>Check the output folder see what has been generated:</dd> 
</dl>
![](http://i.imgur.com/eAq1FCi.png?1)
                                               

                                            