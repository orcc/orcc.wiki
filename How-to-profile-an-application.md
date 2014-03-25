Profiling applications is very useful both to application developers to improve the performance of their descriptions. The C backend of Orcc provides easy profiling features for CAL programs that can be used as follows:

- Generate the application with the option "Profile the network" enabled. You can also enable the option "Profile the actions" if you want to get more detailed profiling information. Then, compile the generated code with your favorite C compiler.
- Run your application during a certain amount of time with the arguments `-p <fileName>.exdf`. After the execution, the profiling will be saved in the XML file `<fileName>.exdf`. 

```xml
<?xml version="1.0" encoding="UTF-8"?>
<XDF name="Top_SlowSimple">
 <Instance id="Source" workload="36" schedulerWorkload="26.786">
  <Action id="sendData" workload="8.230"/>
 </Instance>
 <Instance id="Process_Wait" workload="9965" schedulerWorkload="4796.812">
  <Action id="wait" workload="5090.858"/>
  <Action id="processing" workload="45.278"/>
  <Action id="flag" workload="32.036"/>
 </Instance>
 <Instance id="Target" workload="413" schedulerWorkload="100.345">
  <Action id="receive" workload="312.497"/>
 </Instance>
 <Connection src="Source" dst="Process_Wait" workload="1112"/>
 <Connection src="Process_Wait" dst="Target" workload="8889"/>
</XDF>
```

The profiling can be pretty printed in html format using a python script called `profilingAnalyse.py`. This script is available in the library that are automatically extracted by Orcc during the code generation (in `libs/orcc/common/`). To beautify this profiling results, simply execute the script on the XML files as follows `profilingAnalyse.py <fileName>.exdf`.