This user guide provides directions to obtain RTL descriptions from RVC-CAL descriptions using Orcc and Vivado HLS tools.
 
# Write a very simple Network
## Setup a new Orcc projet
First of all you need to create a new Orcc project in Eclipse (File > New > Other...). You can name it AddOrcc (for example):
![](http://i.imgur.com/JDfLMwo.png?1)![](http://i.imgur.com/x4JUkz8.png?1)
Then you can make a new package (File > New > Package):
![](http://i.imgur.com/sFNxvnJ.png?1)


In this example, an actor "Add" has two inputs and produce a single output token. The output is the sum of the two inputs. Inputs are feeded by two actors and the output is send to an other actor that prints the result.