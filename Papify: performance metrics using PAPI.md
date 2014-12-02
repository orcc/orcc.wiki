Papify is an option included inside ORCC (C backend) that helps determine the performance of applications modeled with the CAL language.

## Table of Contents
1. [Setup and requirements](#1)

2. [How to use](#2)

  2.1. [Profile full actors (including all actions beneath an actor)](#how1)

  2.2. [Choose specific actions in an actor to profile](#how2)

3. [Output](#3)

4. [Data processing](#4)

  4.1. [PapiPlot](#4.1)

  4.2. [Pivot tables with Excel](#4.2)

5. [Observations](#5)


<a name="1"/>
## 1. Setup and requirements
Papify uses the [Performance API (PAPI)](http://icl.cs.utk.edu/papi/) library for collecting low level performance metrics, e.g., number of instructions, cache accesses, cache misses, etc. That means that PAPI must be properly installed in the target system where the application is going to be ran.  You can compile PAPI from source following the instructions available in the PAPI root directory (file [INSTALL.txt](http://icl.cs.utk.edu/trac/papi/browser/INSTALL.txt)).

<a name="2"/>
## 2. How to use
There are two ways papify can be used:

2.1. [Profile full actors (including all actions beneath an actor)](#how1)

2.2. [Choose specific actions in an actor to profile](#how2)

<a name="how1"/>
### 2.1. Profile full actors (including all actions beneath an actor)
It is quite simple to profile an application with Papify:

**1.** A @papify annotation must be added above of the actors that need profiling. This annotation will include as many attributes as PAPI events required. To verify available events in the current platform the command [_papi_avail_](http://icl.cs.utk.edu/projects/papi/wiki/PAPIC:papi_avail.1) can be used. 

Example: 
```
@papify(SOME_EVENT, ANOTHER_EVENT)
actor SomeActor()
```

**2.** Check the Papify option in the _Compilation settings tab_ inside the _Run Configurations_ screen.

![Run Configurations](https://raw.githubusercontent.com/Papify/papiplot/master/papiplot/readme/comp_settings.png)

**WARNING:** Depending on the actor profiled, profiling a full actor can end up in high processing loads and a noticeable performance decline.

<a name="how2"/>
### 2.2. Choose specific actions in an actor to profile
It is quite simple to profile an application with Papify:

**1.** idem step 1 in [previous subsection](#how1)

**2.** A @papify annotation must be added on top of the actions that need to profile inside the previously annotated actor. In this case no further attributes will be added.

Example: 
```
@papify
someaAction: action ==>
```
[Steps 1 and 2 examplified here](https://raw.githubusercontent.com/Papify/papiplot/master/papiplot/readme/annotations_example.png)

**3.** idem step 2 in [previous subsection](#how1)

<a name="3"/>
## 3. Output
Once your *papified* ORCC application has been executed, a new directory called *papi-output* will be created in the current path. For every actor affected by Papify, a *csv* file will be created with several columns:

1. Actor name
2. Action name
3. Exec init time
4. Exec end time
5. Event 1
6. Event 2
5. ...

The first two columns depict the actor name and the action name. The following two depict the start and end times (in microseconds) of the specific execution of the corresponding action.
Every succeeding column depicts an event, being there one column per event configured in the actor's @papify annotation.

Example of a piece of an actual output csv file:

```
Actor; Action; tini; tend; PAPI_TOT_INS; PAPI_L1_DCM
"Source";"getFileSize";"1417536303468227";"1417536303468288";"2838";"111"
"Source";"readNBytes";"1417536303468366";"1417536303468392";"1356";"117"
"Source";"sendData_launch";"1417536303468404";"1417536303468417";"250";"21"
"Source";"sendData_launch";"1417536303468424";"1417536303468428";"250";"7"
"Source";"sendData_launch";"1417536303468434";"1417536303468437";"250";"7"
"Source";"sendData_launch";"1417536303468443";"1417536303468446";"250";"7"
"Source";"sendData_launch";"1417536303468452";"1417536303468455";"250";"8"
"Source";"sendData_launch";"1417536303468461";"1417536303468465";"250";"8"
"Source";"sendData_launch";"1417536303468470";"1417536303468473";"250";"6"
"Source";"sendData_launch";"1417536303468479";"1417536303468482";"250";"7"
```

Note that every line means one execution of the corresponding action.

<a name="4"/>
## 4. Data processing
From here on, generated data can be processed and used in whatever way is needed, but here are a couple of suggestions:

<a name="4.1"/>
### 4.1. PapiPlot
PapiPlot provides some basic processing and graphs for data generated with Papify. Its repository can be found [here on GitHub](https://github.com/Papify/papiplot).

Here's an example of a histogram generated with PapiPlot:
![Alt text](https://raw.githubusercontent.com/Papify/papiplot/master/papiplot/readme/papiplot_overall_.png?raw=true "Optional Title")

**Note: If Papiplot is going to be used, it is recommended that exactly the same events are added to all profiled actors to avoid some buggy functionality. Will be fixed soon.**

<a name="4.2"/>
### 4.2. Pivot tables with Excel
Excel 2013 comes with great, easy to use features to process data with pivot tables reading the data from csv files.

Previous versions of Excel also include pivot tables but it is not as simple to use as in the 2013 edition.

<a name="5"/>
## 5. Observations
- Depending on the platform, resources could be limited, meaning that for instance you might not be able to add many events, or doing so might reduce precision in metrics due to multiplex of hardware counters.