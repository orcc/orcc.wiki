This user guide provides directions to obtain RTL descriptions from RVC-CAL descriptions using Orcc and Vivado HLS tools.
 
# Write a very simple Network
## Setup a new Orcc projet
First of all you need to create a new Orcc project in Eclipse (File > New > Other...). You can name it AddOrcc (for example).
![](http://i.imgur.com/lqmalMt.png?1)![](http://i.imgur.com/KV2pJ4g.png?1)
***

In this example, an actor "Add" has two inputs and produce a single output token. The output is the sum of the two inputs. Inputs are feeded by two actors and the output is send to an other actor that prints the result.