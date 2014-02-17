Jani Boutellier
University of Oulu
13.01.2014
version 1.0

User guide for Orcc DAL backend

1. Overview
DAL (Distributed Application Layer) is a many-core –oriented programming framework developed at ETH Zürich. DAL applications are written in C but must heed the Kahn Process Networks (KPN) programming model. The DAL Backend for the Orcc compiler enables the designer to write applications in the RVC-CAL actor language and conveniently translate the programs into a DAL-compatible description. This user guide attempts to give an introduction on the DAL Backend and provide guidelines for using it.

2. What the backend does
The DAL backend is based on the C backend for Orcc, originally written by M. Wipliez, H. Yviquel and A. Lorence of INSA Rennes. Essentially the DAL backend translates the RVC-CAL actors to a format that provides the function access points assumed by DAL, as well as provides some specialized optimizations to improve the performance of the produced application descriptions.

2.1 Models of computation
From the programming perspective the DAL framework and the RVC-CAL language provide a good, but not a perfect match. The RVC-CAL language allows the application writer to design actors that are nondeterministic, which is not a supported feature in the Kahn Process Networks (KPN) computation model supported by DAL. Therefore it is generally not possible to directly take an existing RVC-CAL application, compile it and hope that it runs on DAL. However, with some minor redesign of actors it is usually possible to make existing applications run on DAL.
Related to the previous restriction, DAL does not allow an actor to test inputs for token availability, which is a standard procedure in the regular C backend of Orcc. On the contrary, DAL actors must blindly go ahead and read from a port without knowing if there are – or will be – tokens available. Evidently, this may lead to a deadlock.
To prevent the designer from accidentally writing applications that are incompatible with DAL, Orcc and the DAL backend provide automated analysis that tries to identify incompatible actors and warn the designer. The analysis method provided by Orcc is implemented in the actor classification feature that uses Satisfiability Modulo Theories in classifying actors to SDF (Synchronous data flow), KPN or other classes. On top of this classification, the DAL backend has a small analyzer of its own, which attempts to detect actor structures that could end up with a deadlock due to the inability to test data availability on actor inputs.

2.2 Multiprocessor and multi-application support
DAL has been designed for programming multiprocessor platforms and provides support for running a set of applications on one platform.
The DAL backend implements the regular Orcc processor mapping which enables the user to assign actors to processors in the Eclipse launch configuration. However, neither Orcc nor the DAL backend has support for considering multiple applications – this is left to the DAL framework.

3. Installing Orcc with DAL backend
The Orcc DAL backend is currently available as a Git branch1 of the ordinary Orcc compiler. The DAL backend branch is an extension to regular Orcc and has therefore all the features of Orcc. Installation of the DAL backend branch is identical to the installation procedure of the Orcc developer version2.
Applications for Orcc are available in a related Git repository. Out of these applications, at least "Predistortion" is directly compatible with the DAL backend.

4. Compiling an application with the DAL backend
Compiling an application for DAL follows the same procedure as most Orcc backends. Creating a new Eclipse launch configuration of the "Orcc compilation" type should bring up a window as in Figure 1. Here, the "Predistortion" application is used as an example.
In the Compilation settings tab the user should set the Project as "Predistortion" and the Backend as "DAL". We assume that the output folder for code generation is the subfolder "<dal_root>/examples/example0/app1", but this can be changed as needed.
The Options region enables the user to enable or disable some code optimization-related features of the DAL backend. Currently, the Classify actors, Input buffering and Output buffering are supported and are explained in detail in Section 5 of this document. Merge static actors together and Merge static actions together have not been tested in conjunction with the DAL backend and should therefore not be used at the moment.
Changing the tab to Compilation options enables the user to set the default FIFO size of the application. FIFO size can have a major impact on the application performance in DAL and should therefore be set to a sufficient size (>= 4096) if possible. If the user wants to fine-tune the size of individual FIFOs, this is done by . selecting and modifying properties of individual FIFOs in the application graph
Finally, the Mapping tab enables the user to specify the target processor for each actor in the application. If some actor is (or all are) left without a specified processor the default value "core_2" will be used for that actor in the generated "mapping1.xml" file. By default, the SingleLinux target of DAL is used.

5. Optimizations
The DAL backend has some DAL-specific optimizations that can be applied as needed. However, the optimizations are experimental in terms of maturity and should be applied carefully. Mostly, the optimizations are intended for improving application performance when modifying the RVC-CAL source code is not an option e.g. to maintain code portability across different backends. Normally the best way to get high throughput on the target platform would be rewriting the application with the target platform in mind.

5.1 SDF transformation
The SDF transformation is enabled, where applicable, by checking the classify actors option (see Figure 1). The SDF transformation relies on the Orcc actor classifier and automatically optimizes the performance of static actors.
Consider Figure 2, where actor "a" has two FIFO inputs and one FIFO output. The input FIFOs have size 512 and the output FIFO has size 1024. Actor "a" is a static actor (SDF) that has only one execution mode where it consumes 2 tokens from the first FIFO input, 3 tokens from the second FIFO input and produces one token to the output FIFO. The SDF transformation modifies the actor behavior such that upon every invocation the actor is repeated as many times as permitted by the FIFO size. E.g. for the actor in Figure 2, the maximum repeat ratio would be 512/3 = 170.
Code generation for actors that have undergone this transformation is done such that input FIFOs are read only once to acquire the tokens required for all iterations. For actor "a" this would mean that the actor fires as soon as the first FIFO input has 340 (2*170) tokens and the second FIFO input has 510 (3*170) tokens. Respectively, one such firing would produce 170 (1*170) tokens to the output.
The SDF transformation is very powerful for classic signal processing applications and for maximum performance, without compromising code portability, it is recommended to write RVC-CAL applications such that as many actors as possible would be of the SDF type and FIFO buffers would be as large as possible.

5.2 Input buffering
Unfortunately, it is not always possible to write applications such that they would have static behavior. For actors that have static input behavior, but non-static output behavior, the DAL backend offers input buffering. In its simplicity, the idea of input buffering is the same as that of the SDF transformation, except that outputs are not considered and the actor may have any number of operating modes (actions) as long as there is only one input pattern (on top of the empty input pattern). For example, consider the following actor:

The actor BlockExpand has three actions (start, last and run). Start has an empty input pattern, whereas last and run consume a token from each input port. This actor is eligible for input buffering. On the contrary, actor Foo below is not eligible, as its input patterns differ:

5.3 Output buffering
Similarly as input buffering, the DAL backend also offers an optimization for output ports of non-static actors, however the requirements for applying the transformation are less strict: it is sufficient that individual actor output ports have a static rate. For example, if action "x" outputs a token from port "s" and action "y" of the same actor outputs a token from port "t", the actor is eligible for output buffer even
though the output patterns of "x" and "y" are not identical. Essentially, output buffering aggregates a pre-defined number of tokens to a temporary buffer before calling DAL_write.

5.4 Adjusting optimizations
Although all the necessary code for these optimizations (Sections 5.1, 5.2 and 5.3) is generated automatically, the correct functionality of the optimizations cannot be guaranteed for RVC-CAL actor networks that have actors with varying data rates. The main reason behind this is that arbitrary RVC-CAL actor networks may have data-dependent functionality on the actor network level, which means that tokens may not always flow through the same path between the source and sink actors. Formal network-level analysis could probably solve this problem on behalf of the user, but no work into this direction has been done yet. For the moment the user is given the possibility to adjust the functionality of the optimizations with the following two preprocessor macros:
#define ITER_<actor> <rcount> // e.g. #define ITER_D_P_blkexp 8
#define BLOCKSZ_<actor>_<port> <bsize> // e.g. #define BLOCKSZ_D_P_blkexp_OUT 128
The first one defines the maximum number of iterations that an actor executes on one firing. Considering the example of Figure 2, default settings make the actor repeat 170 times. With this macro the user can override the default value and set the maximum iterations to less than 170 if the behavior of the network so requires. This macro also affects input buffering in the same fashion.
The second macro affects output buffering on a port basis. By setting the BLOCKSZ for a port that is affected by output buffering, the user can override the number of tokens aggregated before writing to that port. The example "#define BLOCKSZ_D_P_blkexp_OUT 128" would mean that the port OUT must have 128 written tokens buffered before DAL_write is actually invoked. If not overridden by the user, the default value of BLOCKSZ is the FIFO size (in samples) behind that port.

5.5 The effectiveness of optimizations
To get an idea on the impact of different optimizations, consider Table 1. The filter_dpd network (of Predistortion) was compiled with various optimization options and FIFO size 2048. In the filter_dpd network all actors have static behavior and input / output token rates of 1. This means that the various optimizations can buffer 2048 tokens between each DAL_read and DAL_write call. The other notable issue is that input buffering and output buffering have some run-time overhead that make them suboptimal when compared to the SDF transformation.

5.6 Miscellaneous performance issues
Actors that have not undergone the input buffering transformation have a for loop in their fire function, whose iteration count is controlled by the global ITERATIONS macro. This macro is usually defined in the native global.def file. Having ITERATIONS > 1 somewhat improves the performance of fine-grained actors at the expense of actor responsiveness to external events.

6. File I/O
In signal processing applications the data rates can become considerably high and therefore file I/O must also be handled appropriately not to cause a performance bottleneck. The MPEG4SP and Predistortion applications use block reads and block writes on files. By default, the block size is assumed to be the default FIFO size set in Orcc.
File I/O is implemented outside the RVC-CAL application in native function implementations that are found in .def source code files and C header files. The native source code files are inlined by the C preprocessor.
Actors that have file I/O have a special void *_io pointer in their _local_states DAL structure. All file I/O related variables and buffers are behind this pointer.