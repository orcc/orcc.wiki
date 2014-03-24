Profiling applications is very useful both to application developers so as to .

1. Generate the application with the option "Profile the network" enabled. You can also enable the option "Profile the actions" if you want to get more detailed profiling information.
2. Compile the generated code with your favorite C compiler.
3. Run your application during a certain time (you can exit the execution using ctrl+c) with the arguments ``-p <fileName>.exdf``. After the execution, the profiling will be saved in the XML file ``<fileName>.exdf``.
4. 