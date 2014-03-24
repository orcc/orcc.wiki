The traces of the FIFO channels correspond to the list of data that are transmitted by the actors on the FIFO channels during a given execution. Logging these data may be useful for debugging and profiling purpose. As an example, we use the FIFO traces to execute each actor in a standalone fashion, independantly from the rest of the network.

The traces of the FIFOs can be generated using the C backend as follows:

1. Generate your application with the option "enable trace" (you have to chose an output folder).
2. Compile the generated code with your favorite C compiler.
3. Run your application during a certain time (you can exit the execution using ctrl+c).

The trace files are then available in the given output folder.