**Orcc Guide**

This guide introduces basics of RVC-CAL code that is written in Orcc. This is a record for the work done by Tzu-Yin Tai from May 6th, 2014 to June 28th, 2014. The operating system used to run Orcc is Mageia (Linux operating system).

**Table of Contents**

1. [Introduction](#1)

2. [Dataflow Network and XDF File](#2)

3. [Actors and Tokens](#3)

  3.1 [Type Declaration](#3.1)

  3.2 [Declaring Variables and Constants](#3.2)

  3.3 [Data File](#3.3)

4. [Actions](#4)

  4.1 [Using Variables in an Action](#4.1)

  4.2 [Input/Outputting a List in an Action](#4.2)

  4.3 [Activation Conditions of an Action](#4.3)

  4.4 [Guard Expression](#4.4)

  4.5 [Action Tags](#4.5)

  4.6 [Priority Block](#4.6)

  4.7 [Action Schedule - Finite State Machine Schedule](#4.7)

  4.8 [Initialization Action](#4.8)

  4.9 [Non-deterministic Actor](#4.9)

  4.10 [Statements](#4.10)

  4.11 [Procedures](#4.11)

5. [Simulation](#5)

6. [Compilation](#6)

7. [Native Fuction/Procedure](#7)

    7.1 [Inputting Data from External File](#7.1)

8. [Profile Information](#8)

9. [Mapping on Multicores](#9)

10. [Other Resources](#10)



<a name="1"/>
**1. Introduction**

  CAL is a high-level programming language used to write dataflow actors. It is a dataflow language that is mainly used for parallel implementation. In a usual sequential programming language (e.g. C, Python, Java), it is difficult to parallelize the code. Hence, when come to executing program on multi-core, CAL allows programmer to write simple and understandable code for parallel implementation.
  Open RVC-CAL Compiler (Orcc) is a plugin in Eclipse that supports RVC-CAL code, where RVC-CAL is a subset of CAL that is standardized along MPEG. Orcc can compile RVC-CAL code into various platforms, such as C, Jade, TTA, and Xronos Verilog. To install Orcc, please follow the instruction in http://orcc.sourceforge.net/getting-started/install-orcc/. 
  Before introducing the basics of RVC-CAL code, first try out the simple tutorials: http://orcc.sourceforge.net/tutorials/hello-orcc/ and http://orcc.sourceforge.net/tutorials/a-very-simple-network/, which will give you a basic understanding of how projects in Orcc work. In these two tutorials, C-backend is used to compile RVC-CAL code into C code. Then, CMake is used to generate Makefile in the output folder (outputs from Orcc compilation). Finally, using command “make” will generate the executable of your program. More details on simulation and compilation will be shown later in this guide.


<a name="2"/>
**2. Dataflow Network and XDF File**

  A dataflow network is constructed so the data can flow from one actor to another. In Orcc, this can be done through creating a `.xdf` file. Below shows a picture of a dataflow network created in Orcc:
 ![Capture.PNG](http://user-image.logdown.io/user/8539/blog/8443/post/207201/WJXbFXmFRg2H8dgl6Ddk_Capture.PNG)

In the above pictures, each block represents an instance in the network. Each instance must be pointed to an actor. Between actors, there is a FIFO (first in, first out) channel, where tokens will line up before they are passed from an actor's output port to another actor's input port. Previous tutorials have already shown how to create a dataflow network in Orcc. Basically, to select an actor for an instance, right click on the block, then choose `Set/Update refinement > any actor`. Then, simple drag lines between input/output ports to direct the flow of data. Note that multiple instances can be pointed toward the same actors. Also, the size of FIFO channel can be set under Simulation/Compilation Options. The previous picture is shown through the graphic editor provided by Orcc. However, if we open the `.xdf` file using text editor, something similar to below will show up:
```
<?xml version="1.0" encoding="UTF-8"?>
<XDF name="TopAddOrcc">
    <Instance id="Actor1">
        <Class name="org.ietr.addorcc.Actor1"/>
    </Instance>
    <Instance id="Actor2">
        <Class name="org.ietr.addorcc.Actor2"/>
    </Instance>
    <Instance id="Add">
        <Class name="org.ietr.addorcc.Add"/>
    </Instance>
    <Instance id="Printer">
        <Class name="org.ietr.addorcc.Actor3"/>
    </Instance>
    <Connection dst="Add" dst-port="Input1" src="Actor1" src-port="source1"/>
    <Connection dst="Add" dst-port="Input2" src="Actor2" src-port="source2"/>
    <Connection dst="Printer" dst-port="result" src="Add" src-port="Output"/>
</XDF>
```
As you can see, `.xdf` file is actually derived from `.xml` format, and it is also possible to not use graphic editor but text editor to create a '.xdf' file.

<a name="3"/>
**3. Actors and Tokens**

  Now we take a closer look into the structure of an actor. In actor language, data flow from actors to actors, and each individual value going into and leaving the actor is called a token. The basic structure of an actor includes input/output ports and actions. Within an action, it will take in some tokens from input ports, then modify some values/data, and finally output some tokens through output ports. In Orcc, each `.cal` file represents an actor, and below is a piece of code that shows the basic structure of an actor file:
```
package org.ietr.addorcc;				 // this is the package name
import org.ietr.addorcc.Data.SRC1; 		// import the value of "SRC1" that is in Data.cal to this actor

// This line declare the input/output ports of this actor
actor Actor1 () ==> int(size=8) source1, int source2:
    int i := 0;
    int f := 0;
	  
    // first action
    init: action ==> source1: [Out1]
    guard
      f < 1
    var
      uint(size=8) Out1
    do      
      Out1 := 1;
      f := f+1;
    end
	  
    // second action
    run: action ==> source2: [Out2]
    guard
      i < 5
    var
      uint(size=8) Out2,
      uint(size8) c
    do
      Out2 := SRC1[i]+ c;
      i := i+1;
    end
	  
    // action schedule (finite state machine schedule)
    schedule fsm s_init:
      s_init ( init ) --> s_init;
      s_init ( run ) --> s_init; 
    end
	  
    // priority block
    priority
      init > run;
    end

end
```
More detailed explanation on each block of code will be introduced in the later sections. This code is just for showing the layout of an actor file as well as the syntax of it. The actor starts with the line of code `actor Actor1 () ==> int(size=8) source1, int source2:`. Here, the name of the actor (in this case called `Actor1`) must be the same as the name of the `.cal` file. Inside the `()`, there can be parameters. `==>` separates between input and output ports; ports before `==>` are input ports and ports after `==>` are output ports. At the very bottom of the code, keyword `end` indicates the end of the actor. You will notice that there are multiple `end` being used. Basically, each action ends with `end`, `priority` block and `schedule fsm` also ends with `end`. An important thing to note: the order of each block of code matters. The package name and the required `.cal` files must be specified at the beginning, before defining the actor. Then, within the actor, all actions must go before `schedule fsm`, and `priority` must go after `schedule fsm`. However, neither `schedule fsm` nor `priority` is mandatory in an actor.  Finally, within an action, `guard` must go before `var`, and `var` must go before `do`. Again, `guard`, `var`, and `do` block are not mandatory for an action.

<a name="3.1"/>
**3.1 Type Declaration**

  Not all tool chain related to CAL requires type declaration, but in Orcc, type must be declared. Types supported by Orcc are: `int`,`uint`, `String`, `bool`, `float`, and `half`. The size of them can also be specified; if not specified, the default size will be 32 bits. Example code:
```
int (size=8) c := 1;  	     // integer with size = 8 bits
uint c1 := 2;			    // unsigned intger
float d := 1.5;				// floating point
bool e := true;				// boolean
bool f := false;			// boolean
String g := "m"; 			// string
half h := 1; 				// half precision floating point
```

<a name="3.2"/>
**3.2 Declaring Variables and Constants**

  Variables and constants are declared differently:
```
int c := 1;  // variable declaration
int f = 1;   // constant declaration
```
  As you can see, when declaring a constant, simply use `=`. On the other hand, when declaring a variable, must use `:=`. In an actor, values are usually declared as variables. Meanwhile, all constants are usually declared in a special kind of .cal file that stores data, which will be mentioned in the next section.

<a name="3.3"/>
**3.3 Data File**

  There is a special kind of `.cal` file where constants can be defined and be used by all other `.cal` files. This kind of file is usually named as `data.cal` since it can store all the inputting data of other actors. An example of data file:
```
package sw;

unit data:
    int a = 11;
    int b = 8;
    int c = 3;	
    String n[a] = ["C", "G", "T", "G", "A", "A", "T", "T", "C", "A", "T"];
    String m[b] = ["G", "A", "C", "T", "T", "A", "C","T"];
    int SRC2[c] = [1, 2,  3,  4,  5];
end
```
As shown above, this data file uses a special keyword `unit`. Again, the name of this file must be the same as the name after `unit`, which in this case is `data`. In this data file, there are also lists. More information about list will be introduced later. Now, if other actor files want to use the values in this file, we simply import the data file at the top of the actor file:
```
import qr_mgs.data.*;
```
In this line of code, `qr_mgs` is the package name, `data` is the `.cal` file name, and `*` indicates the program to import all values in `data.cal` file. If only wants to import a single value:
```
import qr_mgs.data.n;
```
Here, only the value of n is imported.

<a name="4"/>
**4. Actions**

  Within an actor, there are actions. Each action can use tokens from the actor’s input ports to perform different operations, and hence outputting different tokens to different ports. An action doesn't need to use all the input/output ports:
```
actor actor1 () int input1 ==> int source1, int source2:
    int i := 0
    
    first: action input1: [In1] ==> source1: [Out1]
    guard
      i < 3
    var
      uint(size=8) Out1
    do
      Out1 := In1;
      i := i+1;
    end
	  
    second: action intput1: [In1] ==> source2: [Out2]
    guard
      i >= 3
    var
      uint(size=8) Out2
    do
      Out2 := In1;
      i := i+1;
    end
    
end
```
In the above code, there are two actions, and each action only uses parts of the input/output ports. Looking at the line of code `first: action input1: [In1] ==> source1: [Out1]`, this action takes in token from input port `input1`. Tokens from `input1` is given another name to refer to, which is `In1`. `In1` itself is a scalar, so it represent one token at a time. As as result, every time a token is passed in, its value is used in the assignment `Out1 := In1`. `Out1` itself represents the output token's value.
Note that only one action can be activated at a given time, and the activation conditions of an action will be mentioned later. The body of an action starts with the keyword `do`. Between `do` and `end`, there will be assignments/statements/expressions that modify values, and finally result in output tokens.

<a name="4.1"/>
**4.1 Using Variables in an Action**

  To use a variable in an action, it must be declared somewhere. There are two places to declare/initialize a variable. First, it can be declared outside of actions but within the actor:
```
actor test1 () float in1, float in2 ==> float out1, float out2:
    int var1 := 0;
	
    action in1: [a], in1: [b] ==>  out1: [c], out2: [d]
      ...
      ...
      ...
    end
    
end
```
As shown above, the value of `i` is set to 1. Such statement indicates that when the program starts running and the actor is initialized, `i` will be initialize to 1. This initialization only happens once, so afterward even if an action is triggered more than once, `i` will not be initialized to 1 every time an action is triggered.
Second, variables can be defined within an action:
```
actor test1 () float in1, float in2 ==> float out1, float out2:

    action in1: [a], in1: [b] ==>  out1: [c], out2: [d]
    var
      float abs_value, 
      int i := 3,
      float temp3 := 0,
      float x := 0,
      float c,			// c and d are the outputting tokens
      float d
    end

end
```
In the above code, lots of variables are defined within an action using `var`, the variable declaration marker. These variables are declared/initialized every time the action is triggered, so they are local variables that can only be accessed within the action. Another thing to note is that, usually output tokens are variables as well. Also note that unless you let an output token’s value directly equal to some combination of input tokens, you usually assign a variable’s value to an output token. An example for directly use input tokens to acquire output tokens will be:
```
actor test1 () float in1, float in2 ==> float out1, float out2:

    action in1: [a], in2: [b] ==>  out1: [a+b], out2: [a*b]
    end	

end
```
Here, output tokens' values are directly equal to `a+b` or `a*b`, where the values of `a` and `b` is the value of each individual input token from input ports `in1` and `in2`.

<a name="4.2"/>
**4.2 Input/Outputting a List in an Action** 

  In Orcc, you can define a list, a list of list, and so on. Below shows example of lists defined in the `var` section of an action:
```
List (type:float,size = n*m) list1,
List (type:List(type:int,size = n), size = m) list2
```
Here, `list1` is a list of size `m*n`, and all elements within the list must be of `float` type. `list2` is a list of list of size m*n, and all elements within it must be of `int` type. For this list of list, you can see it as a 2d-array, where `m` is its number of rows, and `n` is its number of columns. To access a value in a list/list of list:
```
list1[1];
list2[1][1];
```
  
  You might have noticed, we are defining a list/list of list in the so far in the `var` section, but not in the actor definition. When defining an actor's input/output ports, they should always scalar type. That is, a single value of `int`, `uint`, `String`, `bool`, `float`, or `half` type. If you tried to make the input/output port a list, for instance:
```
actor test1 () List (type:List(type:int,size = n), size = m) in1, ==> :
```
The Orcc text editor will not show an error when you write it in this way, but this is actually illegal. So far, Orcc only supports scalar type when defining an actor's input/output ports. However, it is still possible to output a list:
```
actor test1 ()  ==> float Qout:
	
	action  ==>  Qout: [Q2] repeat m*n 
    var
	    List (type:float,size = m*n) Q2
        ...
        ...
end
```
Here, in the actor definition you still define a scalar, but in the action definition, a keyword `repeat` is used. Using `repeat` will concatenate the output tokens into a list. Here, `repeat m*n` will concatenate `m*n` output tokens. Therefore, `Q2` now becomes a list, where you can assign each of its element's value (just treat `Q2` as a normal list). One very important thing to note is that, if you use `repeat`, you must ensure the FIFO size is greater than the largest number of concatenatation you have in your whole dataflow network (not just a single actor/instance). This is because output tokens are concatenated within the FIFO channel. Another important thing to note is that,the value after `repeat`, in this case `m*n`, must be predefined. That is , both `m` and `n` are predefined before run-time. While it's not possible to output a list of list/list of list of list, you can always treat tham as a flatten list. For instance, if you want a list of list of size `m*n`, you can construct a list of size `m*n`, then assign the values in this way:
```
list2[1*n+1];
```
Here, list of list is like a 2-d array, then `n` becomes the number of columns. `[1*n+1]` will then represent `[1][1]`.

<a name="4.3"/>
**4.3 Activation Conditions of an Action**

  Action will only be executed/fired when all activation conditions are met:
1)	All required input tokens are available.
2)	Guard expression evaluates to true.
3)	There is no other action that has higher priority can be activated at this time.
4)	According to the action schedule, this action can be fired.

The first condition is quite obvious; if there isn’t enough tokens, action doesn’t have all the values needed for operations within the action. As for the second to fourth conditions, these are conditions that exist only when specified in the code. They will be mentioned one by one in the later section.

<a name="4.4"/>
**4.4 Guard Expression**

  Each action can have its own `guard` expression, which basically indicates an extra activation condition:
```
actor Actor1 () ==> int(size=8) source1, int source2:
    int i := 0;

    init: action ==> source1: [Out1]
    guard
      i < 100
    var
      uint(size=8) Out1
    do
      Out1 := 1;
      i := f+1;
    end
    
end
```
In the above code, the action will only be triggered when variable `i` is smaller than 100. That is, the action will only be triggered if the guard expression evaluates to true. The initial value of `i` is defined as 0 when the actor first being initialized. Then, in the above example, the value of `i` is changed every time the actions is fired (`i` will increase by 1 every time since `i := i +1`). When the value of `i` turns to 100, this action will no longer be triggered anymore since the guard expression is no longer met. In total, this action will be fired 100 times.

<a name="4.5"/>
**4.5 Action Tags**

  Before introducing the third and fourth activation conditions, action tags must be introduced first. Priority and actions schedule only happens when there is more than one action within an actor. In such case, differentiation between each action becomes important. This can be done by give each action a name, which is an action tag. Action tag is written in the beginning of the action:
```
actor actor1 () int input1 ==> int source1, int source2:

    init: action input1: [In1] ==> source1: [In1]
    end
	  
    run: action intput1: [In1] ==> source2: [In1]
    end
	  
end
```
In the above code, the first action is given an action tag called `init`, and the second action is given an action tag called `run`. Note that action tag is not mandatory, but it becomes useful when you want to schedule actions in an actor.

<a name="4.6"/>
**4.6 Priority Block**

  The most basic use of action tag will be the priority block, which indicates which action has the higher priority to be fired:
```  
actor actor1 () int input1 ==> int source1, int source2:

    init: action input1: [In1] ==> source1: [In1]
      ...
      ...
    end
	  
    run: action intput1: [In1] ==> source2: [In1]
      ...
      ...
    end

    priority
      init > run;
    end
    
end
```
In the above code, init and run are action tags, indicating `init` has a higher priority than `run`. With such priority block, if both `run` and `init` meet all other activation conditions, `init` will always be fired instead of `run`.

<a name="4.7"/>
**4.7 Action Schedule - Finite State Machine Schedule**

  If there is more than one action in an actor, and you want these actions to be fired in a specific order, you can use finite state machine (fsm) to schedule these actions. An example code that uses fsm:
```
actor actor1 () int input1 ==> int source1, int source2:

    first: action input1: [In1] ==> source1: [Out1]
    var
      uint(size=8) Out1
    do
      Out1 := In1;
    end
	  
    second: action intput1: [In1] ==> source2: [Out2]
    var
      uint(size=8) Out2
    do
      Out2 := In1;
    end
	  
    schedule fsm s_first:
      s_first ( first ) --> s_second;
      s_second ( second ) --> s_first; 
    end

end
```
Looking at the line of code `schedule fsm s_first:`, `schedule` indicates the start of an action schedule, `fsm` indicates that this action schedule is a finite state machine, and `s_first` indicates the initial state of this fsm. `s_first` and `s_second` are two different states. In `s_first`, action `first` will be fired. Once `first` is fired, fsm goes to the next state, which is indicated after `-->`. In this case the next state is `s_second`. Basically, this fsm alternatively fires action `first` and `second`.

<a name="4.8"/>
**4.8 Initialization Action**

  There is a special kind of action, initialization action. Such action will only be run once at the very beginning of an actor execution, where no input is available. Hence, an initialization action has no input, but it may produce output. Since this action will run no matter what, it doesn't need to be put into fsm or priority block. An example of initialization action:
```
actor actor1 () int input1 ==> int source1, int source2:

    init: initialize ==> source1: [Out1]
    var
      uint(size=8) Out1
    do
      Out1 := 1;
    end
	  
    run: action intput1: [In1] ==> source2: [Out2]
    var
      uint(size=8) Out2
    do
      Out2 := In1;
    end

end
```
Here, the initilization action (called `init`) starts with the keyword `initialize`. After this action is run once, it will then be the action `run` that keeps on running.

<a name="4.9"/>
**4.9 Non-deterministic Actor**

  Without properly indicating activation conditions for each action, there will be occasions where more than one action can be fired at the same time. An example of such situation will be:
```
actor actor1 () int input1 ==> int source1, int source2:

    init: initialize [In1] ==> source1: [In1]
    end
	  
    run: action intput1: [In1] ==> source2: [In1]
    end

end
```
In the above situation, both `init` and `run` satisfy all the activation conditions. Since there is no priority block, we do not know which action will be fired. Hence, the output of this actor is non-deterministic.

<a name="4.10"/>
**4.10 Statements**

  There are multiple statements that can be used to perform operation on values.
1) If-Statement. The syntax for if-statement is:
```
if i < n
then 
    ...
    ...
else if i > n
then
    ...
    ...
else
    ...
    ...
end
end
```
Here `i < n` and `i > n` are the boolean conditions, according to which one of them is evaluated to `true`, the program will be executing different code. In the case where both `i < n` and `i > n` are not `true`, the program will enter `else` statement.

2) While-Statement. The syntax for while-statement is:
```
while i < n
do
    ...
    ...
    ...
end
```
Here `i < n` is the boolean expression, while it's `true`, the while-loop will keep on running. The body of the code will be written between keyword `do` and `end`.

3) Foreach-Statement. The syntax for foreach-statement is:
```
foreach int s in 1 .. n
do
    ...
    ...
    ...
end
```
Here integer `s` is a local variable that can be accessed only within the foreach-loop. Its value will increase from 0 to n, increasing `1` at a round. Meanwhile, code within `foreach` statement will be executed for a total of `n` times.

<a name="4.11"/>
**4.11 Procedures**  

  If you often use a same set of operation, it's also possible to define a procedure that runs through that set of operation. The syntax of a procedure:
```
procedure add1()
begin
    ...
    ...
    ...
    ...
end
```
A Procedure take in parameter in the `()`. To call a procedure, simply write `add1()`. Also, all procedures must be defined before any action is written.

<a name="5"/>
**5. Simulation**

  Orcc has a built-in simulator, as mentioned in the previous tutorial (http://orcc.sourceforge.net/tutorials/hello-orcc/). Basically, right click on a .xdf file in the project, then select (Run as > Orcc simulation). 
	Some Important things to note:
1) It does not support `float` and `half` type. Having float/half type in related `.cal` file will result in an error that is similar to below:
```
18:44:35 SEVERE : Runtime exception thrown by actor gmatrix
18:44:35 SEVERE : Visitor interpreter and debugger error (net.sf.orcc.OrccRuntimeException: unexpected type in set)
```

2) It doesn’t recognize native function. Native function can only be used in compilation, since native function is written in other programming language (depending on the backend being used). If a native function is included in related `.cal` file, an error that is similar to below will show up:
```
18:39:39 SEVERE : Runtime exception thrown by actor channel1
18:39:39 SEVERE : Visitor interpreter and debugger error (net.sf.orcc.OrccRuntimeException: Native produre call Exception for prob_flip)
```

3) If values in `data.cal` file (the one with unit keyword) are changed and saved, but all other `.cal` files that use these values are not resaved, then running simulation might result in errors. This is because in the simulation, in all other `.cal` files these values are not updated. To avoid this, either resave all the files, or reopen Eclipse. However, only simulation has this problem, and compilation works fine.

4) Even if the output results during the simulation are correct, this doesn’t mean the output results using each backend to compile will be correct. Each backend has its own condition/bugs/limit, which sometimes cause errors that are not shown during simulation. Some situations that are related to C-backend will be mentioned in the next section.

<a name="6"/>
**6. Compilation**

  Here I will only talk about compilation using C-backend since it’s the main backend of Orcc, which means that it has the least bugs and the most functionality. For C-backend, from the RVC-CAL code to a final executable, it actually goes through two compilations. First, RVC-CAL code is compiled into C code, then C code is compiled into an executable. In the beginning of this guide, the tutorials have already shown you the whole process of compilation. Basically, after you use `Run As > Orcc Compilation` to compile a `.xdf` file, lots of file will be generated in the output folder. Under `output_folder > src`, there will be the `.c` file that represents each actor you've written. In other folders, there will also be all kinds of header/linker files. Instead of trying to find out how does each of these files works, the quickest way will be to simply use CMake to generate Makefile, then run the command `make` under `output_folder > build`. After that, an executable will be generated in `output_folder > bin`. One thing to note is, if some contents of your code are changed and you want to regenerate the executable, run the command `make clean` first then run `make`.
  Beside from using CMake, it's also possible to compile the C code directly using command line. However, in order to do this, you will need to know all the related files you need to include in your compilation. Here is an example:
```
- headers:      <output_folder>/libs/orcc/include
                <output_folder>/libs/roxml/include
- source files: <orc-apps-folder>/Predistortion/lib/native/linux.c
				<output_folder>/libs/orcc/src/util.c 
				<output_folder>/libs/orcc/src/serialize.c 
				<output_folder>/libs/orcc/src/dataflow.c 
				<output_folder>/libs/orcc/src/scheduler.c 
				<output_folder>/libs/roxml/src/roxml.c 
				<output_folder>/libs/roxml/src/roxml-parse-engine.c
				<output_folder>/libs/roxml/src/roxml-internal.c
				<output_folder>/libs/orcc/src/mapping.c
- libraries:    pthread
```
And the corresponding compilation command is:
```
gcc -o bin/dpd src/*.c libs/orcc/src/util.c libs/orcc/src/serialize.c 
libs/orcc/src/dataflow.c -Ilibs/orcc/include -lpthread -I/usr/include/SDL 
libs/orcc/src/scheduler.c -I libs/roxml/include/ libs/roxml/src/roxml.c 
libs/roxml/src/roxml-parse-engine.c libs/roxml/src/roxml-internal.c
libs/orcc/src/mapping.c <orc-apps-folder>/Predistortion/lib/native/linux.c -O3
```
In this case gcc is used, but of course you can also use other compiler to compile the C code. This example is taken from an Orcc application that is available on Github repository: https://github.com/orcc/orc-apps, and the name of the application is `Predistortion`. In general, my suggestion will be to simply use CMake instead of command line.

  Now, I want to mention some problems I've encountered during compilation but not simulation in the case of C-backend:
1) In order to correctly to print an input/output port’s value, this port must be connected to another port. In simulation, this problem does not arise. For instance:

![WJXbFXmFRg2H8dgl6Ddk_Capture.PNG](http://user-image.logdown.io/user/8539/blog/8443/post/207201/HrBpq5KyTviSheKQTs38_WJXbFXmFRg2H8dgl6Ddk_Capture.PNG)
In this dataflow network, if I want to print out the values going through the output port on actor `Printer`, that `output` port must be connected to another port. This is true in this case, so I can correctly print out the values. Since input port should always be connected to a previous output port, this problem usually won't arise in input port. On the other hand, sometimes an output port won't be connected to anything, so this should be noted.

2) Sometimes, some names are not keywords in Orcc, but they might be keywords in C. For instance, when naming a variable in Orcc as `break`, there will not be an error. Also, simulation will work fine. However, when compiling into C code, `break` is actually a keyword in C. As a result, errors arise.

3) In a `.xdf` file, there will be multiple instances. The name of the `.xdf` file cannot be the same as the name of any of its instances. Else, errors will occur. Note, it's the name of the instances, not the name of the actors. 

4) The last print statement among the whole execution sometimes won’t be printed out. If the last print statement is within a loop, then the whole loop might not print anything. To solve this, you can add an extra line of print statement, such as `println();`. Or, simply add a native function that will terminate the program at the very end of the dataflow network (refer to next section).
5) Avoid naming the variable of an output port the same names those constants defined in `data.cal`. For instance: 
```
package qr_mgs;
import qr_mgs.data.*;

actor checkQ () ==> float Outputmatrix:
    int i := 0;
	
    action ==> Outputmatrix: [Q] repeat m*n
    guard	
      i < 1		
    var
      List (type:float,size = m*n) Q
    do
      Q := Q;
      i := i + 1;
    end
    
end
```
Looking at the line of code `Q := Q;`. Here, the first `Q` is referring to my output port's value. The second `Q` is referring to a list defined in `data.cal` that is also named `Q`. While the text editor will not indicate an error, `Q := Q;` will actually costs the compiled code to output an incorrect result.

<a name="7"/>
**7. Native Fuction/Procedure**

  Sometimes, you might want to use a block of code that is written in other language directly. This can be done in Orcc through the use of native fuction/prodecure. However, there is a restriction: it can only be the language you want to compile the RVL-CAL code into. For instance, if you are compiling your RVC-CAL code into C using Orcc, then you can use functions that are written in C. An example code that includes native function is as below:
```
package qr_mgs;
import qr_mgs.data.*;

actor final_out () float Rin, float Qin ==>:     
    @native procedure exit1() end
    int i := 0;
    
    action Rin: [R1], Qin: [Q1]  ==> 
    do 
      i := i+1;
      exit1();
    end
    
end
```
This actor doesn't really do anything except calling a native procedure named `exit1`. To do this, you need to include a line of code `@native procedure exit1() end` right after defining the actor. Then, within the action, you simply refer to this function/procedure just like you refer to other function/procedure that you write in Orcc. In Orcc there is a difference between procedure and function, where a procedure doesn't return anything but a function does. However, in C there is no such difference; they are both called a function. In the above example, this native procedure `exit1` is written in C, and all it does is to call the `exit()` function in C to end the program (since the program doesn't end by itself). Code for this native function is:
```
#include <stdio.h>
#include <stdlib.h>

void exit1()
{
	exit(0);
}
```
As you can see, the name of this function must be `exit1` to correspond to the code written in Orcc. Now, back to the line of code `@native procedure exit1() end`. The keyword here is `@native`, this indicates that it is native. Second, use `function` or `procedure` to indicate if it's a function or a procedure. Finally, give it a name, and its required parameters (indicate them in `()`), then end the declaration with keyword `end`. Differences between native function/procedure:
```
@native procedure example1(int i) end
@native function example2(int i) --> int(size=32) end
```
As you can see, for a native function it will return a value, and it's type is indicated after `-->`. In the case of function `example2`, it will return an `int`. To assign `example2`'s returned value to a variable:
```
i := example2(2);
```

  However, this is not the end yet. If you declared a native function/procedure in your code, then after you compile your RVC-CAL code into your targeted code through Orcc, you must somehow also include that extra native code into your second compilation (compile into an executable). In the case of C-backend, when you use CMake to generate Makefile, of course it will not include your extra C file. To solve this, there are basically two methods. First, you can choose to not use CMake, but to use command line to compile, just like the previous example:
```
gcc -o bin/dpd src/*.c libs/orcc/src/util.c libs/orcc/src/serialize.c 
libs/orcc/src/dataflow.c -Ilibs/orcc/include -lpthread -I/usr/include/SDL 
libs/orcc/src/scheduler.c -I libs/roxml/include/ libs/roxml/src/roxml.c 
libs/roxml/src/roxml-parse-engine.c libs/roxml/src/roxml-internal.c
libs/orcc/src/mapping.c <orc-apps-folder>/Predistortion/lib/native/linux.c -O3
```
In this command, `<orc-apps-folder>/Predistortion/lib/native/linux.c` is actually referring to the position of that extra C file which contains the required native function. In this case this file is called `linux.c` and is under a certain directory. However, this file can be in anywhere and can be in any name, as long as it includes the required native function and you correctly refer to its directory in your command. Second, if you want to use CMake, there's also a way to include an extra C file. For instance, if your native function is in a file called `example.c`, first you have to add this file into the following directory: `output_folder/libs/orcc-native/src`. Second, open the file `Output_folder/libs/orcc-native/CMakeLists.txt`, and you will see something like this:
```
# Orcc library files
set(orcc_native_sources
    src/access_file.c
    src/source.c
    src/writer.c
    src/native.c
    src/exit.c
    include/native.h
)
...
...
...
```
Now, add an extra line into it, so it becomes:
```
# Orcc library files
set(orcc_native_sources
    src/example.c
    src/access_file.c
    src/source.c
    src/writer.c
    src/native.c
    src/exit.c
    include/native.h
)
...
...
...
```
As you can see, `src/example.c` is added into the file. After doing this, you can then use CMake to generate Makefile, and finally compile it into executable.

<a name="7.1"/>
**7.1 Inputting Data from External File**

	Previously we've talked about writing data in `data.cal`. However, it is also possible to input values from an external file (such as a `.txt` file). To achieve this, native function is needed. Again, I will only be discussing in the case of C-backend. Suppose we have a `input.txt` file and we want to read the data in it. C code that will do the job is something like this:

```
void try_file_open(FILE **file, const char *name, const char *rw)
{
	if(file[0] == NULL)
	{
		file[0] = fopen(name, rw);

		if(file[0] == NULL)
		{
			printf("Unable to open file %s\nExit\n", name);
			close_all();
			exit(0);
		}
		else
			printf("Opened file %s\n", name);
	}
}

void source_init()
{
	count = 0;
	try_file_open(&input_i, "in_i.txt", "r");
	try_file_open(&input_q, "in_q.txt", "r");
}

float source_read(FILE *file)
{
	int ret_val;
	float sample = 0.0;

	if(file != NULL)
	{
		ret_val = fscanf(file, "%f\n", &sample);

		if(ret_val != 1)
		{
			close_all();
			exit(0);
		}
	}
	return sample;
}

float source_read_i()
{
	return source_read(input_i);
}
```
Now, we want to call these native functions in our RVC-CAL code:
```
actor datasource() ==> float i_out:
    @native procedure source_init() end
    @native function source_read_i() --> float end

    initialize ==> 
    do
      source_init();
    end

    action ==> i_out:[ source_read_i() ]
    end

end
```
Here, this actor first tries to open the file, then continues to read the values in the file and pass them out through the output port `i_out`.

<a name="8"/>
**8. Profile Information**

  Profile information is useful in many ways. To gather profile information for C code, there are different profilers available. Here we will talk about using GNU Gprof since it can compute the execution time of each function. When using CMake, it will not include the `-pg` flag. To include it, open the file `output_folder/CmakeLists.txt`, then add a line `set (CMAKE_C_FLAGS "-pg")` to it, resulting in something like this:
```
# Generated from 1round

cmake_minimum_required (VERSION 2.6)

project (1round)

# Configure ouput folder for generated binary
set(EXECUTABLE_OUTPUT_PATH ${CMAKE_SOURCE_DIR}/bin)

# Include -pg flag when compiling
set (CMAKE_C_FLAGS "-pg")

# Definitions configured and used in subdirectories
set(extra_definitions)
set(extra_includes)

# Runtime libraries inclusion
include_directories(libs/orcc-native/include)
include_directories(libs/orcc-runtime/include)

# Compile required libs
add_subdirectory(libs)

# Compile application
add_subdirectory(src)
```
After this, when you run the executable, you will notice that normally the program never terminates. This is because actors usually never terminate since they are continually checking if there are input tokens to run the actions. A requirement on using Gprof is that the program must exit normally in order to generate the `gmon.out` file. Hence, referring back to the Native Function section, a native function like `exit1` (which calls `exit()` in C) must be called somewhere at the end of the whole dataflow network. After doing this, `gmon.out` will be generated, and opening the file you will see something like this:
![圖片1.png](http://user-image.logdown.io/user/8539/blog/8443/post/207201/CitOoGxTyyJBhedgiEIG_%E5%9C%96%E7%89%871.png)
As you can see, those functions that cost the most time are having the same name. These functions are actually representing different actions (important, it's representing an action, not an actor). However, since I didn't give any of my action an action tag, they are all named as `Untagged_0_aligned` in C code. This can be solved by naming all the actions differently, which will result in something like this:

(insert pictures)

Please note that these are actions from all different actors, so all actions should have different names, instead of only actions in the same actor having different names. Beside from functions that represent actions, there are also other functions that are responsible for initializing actors, or functions that represent input/output ports. 
Since an actor is actually divided up into multiple functions, reading the profile information provided by Gprof might be messy. On the other hand, Orcc itself also provides profile information. To see this information, run the command: `./output1 -p profile1`. Here, `output1` is the executable, and `profile1` will be the file that stores profile information. An example of porfile information provided by Orcc:
![圖片2.png](http://user-image.logdown.io/user/8539/blog/8443/post/207201/5IKrCC54RCqnXNxOtL4l_%E5%9C%96%E7%89%872.png)
As you can see, it shows each actor's total workload. In fact, for C-backend, Orcc is able to provide even more profile information. When using Orcc to compile, enable the option `[Beta] Profile the application`. Then, after running `./output1 -p profile1`, the resulting profile information becomes something like this:
![圖片3.png](http://user-image.logdown.io/user/8539/blog/8443/post/207201/V0eB7d3NRJmniS41PFuY_%E5%9C%96%E7%89%873.png)
As you can see, it now shows the scheduler's workload, actor's workload, action's workload, and action's clockcycles. However, this is only for C-backend.

<a name="9"/>
**9. Mapping on Multicores**

  At the very start, dataflow programming has been used mainly for parallel implementation; basically, to run on multicores. Program written in RVC-CAL is consisted of actors. Now, the important things are to map different actors to different cores, such that all cores have about the same amount of workload. To do this, we can use the profile information provided by Orcc to see each actor's workload, and then map actors to different cores. In Orcc, `.xcf` file is used to store mapping information. Normally, the `.xcf` file generated by Orcc looks like this:
```
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
	<Partitioning>
		<Partition id="1">
			<Instance id="check"/>
			<Instance id="round1"/>
			<Instance id="round2"/>
			<Instance id="round3"/>
			<Instance id="final"/>
			<Instance id="sum"/>
			<Instance id="sortR"/>
			<Instance id="init_PR"/>
			<Instance id="pout"/>
			<Instance id="sortP"/>
		</Partition>
		<!-- Unmapped id="check" -->
		<!-- Unmapped id="gr" -->
		<!-- Unmapped id="final" -->
		<!-- Unmapped id="sum" -->
		<!-- Unmapped id="sortR" -->
		<!-- Unmapped id="init_GQP" -->
		<!-- Unmapped id="pout" -->
		<!-- Unmapped id="sortP" -->
	</Partitioning>
	
	<!-- Other useful informations related to any element of the instanciated model can be printed here -->
</Configuration>
```
Here, all actors are mapped to a single core. Now, we can modify this file:
```
<?xml version="1.0" encoding="UTF-8"?>
<Configuration>
	<Partitioning>
		<Partition id="1">
			<Instance id="initPR"/>
			<Instance id="sortP"/>
			<Instance id="round3"/>
		</Partition>
		<Partition id="2">
			<Instance id="sum"/>
			<Instance id="sortQ"/>
		</Partition>
		<Partition id="3">
			<Instance id="round1"/>
			<Instance id="finalout"/>
		</Partition>
		<Partition id="4">
			<Instance id="round2"/>
			<Instance id="pout"/>
			<Instance id="check"/>
		</Partition>
		<!-- Unmapped id="check" -->
		<!-- Unmapped id="initPR" -->
		<!-- Unmapped id="sum" -->
		<!-- Unmapped id="sortP" -->
		<!-- Unmapped id="sortQ" -->
		<!-- Unmapped id="finalout" -->
		<!-- Unmapped id="pout" -->
		<!-- Unmapped id="round2" -->
		<!-- Unmapped id="round1" -->
		<!-- Unmapped id="round3" -->
	</Partitioning>
	
	<!-- Other useful informations related to any element of the instanciated model can be printed here -->
</Configuration>
```
Each `Partition id` represents a different core. Since my CPU has four cores, I'm mapping actors to four cores according to their workload. To use this customized `.xcf` file we just wrote,use the command `./output1 -m ../../fourcores.xcf`. Here, `output1` is the executable, and `../../fourcores.xcf` is the directory of my modified `.xcf` file. When running on multicores, the program should be running faster compared with running on single core.

<a name="10"/>
**10. Other Resources**

- CAL Language Report: http://embedded.eecs.berkeley.edu/caltrop/docs/LanguageReport/
	- This report basically outlines the standard of CAL code. However, please note that RVC-CAL is actually a subset of CAL. Hence, reading this report may provide some sense of CAL language, but may not be useful for actually writing RVC-CAL code in Orcc.
- RVC-CAL Standard: https://www.iso.org/obp/ui/#iso:std:iso-iec:23001:-4:ed-2:v1:en
	- This article outlines the standard of RVC-CAL code. As mentioned previously, RVC-CAL code is standardized alone MPEG, and this article is actually a part of MPEG standard. However, this article is not free, so you will have to purchase it. Personally I didn't buy it, so I cannot tell whether or not the information provide by it will be useful.
- An Introduction to dataflow programming: http://sourceforge.net/p/opendf/code/HEAD/tree/trunk/doc/GentleIntro/
	- This is a quick guide that is quite useful in learning some RVC-CAL coding. However, this guide is written base Open Dataflow (http://sourceforge.net/projects/opendf/), another tool used to write RVC-CAL code. Hence, syntax will be different. In general, this guide is quite short, so it doesn't introduce as much content as this guide does.
- Issues associated with Orcc: https://github.com/orcc/orcc/issues
	- This is like a forum, where issues associated with Orcc are raised. There will mostly be the members of design teams that are raising issues they've found, but you can also write a thread to discuss a bug/problem here.
- Mailing List to Orcc team:  orcc-list@lists.sourceforge.net
	- If you have any question, or you would like to discuss with the design team of Orcc, you can always mail them through this address.
- Orcc Application: https://github.com/orcc/orc-apps
	- These are applications written in Orcc that have been uploaded to Github. Looking at them might help you understand more about the code.




