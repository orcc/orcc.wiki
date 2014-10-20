Papify is an option included inside ORCC (C backend) that helps determine the performance of applications modeled with the CAL language.

## Set up
Papify uses the [Performance API (PAPI)](http://icl.cs.utk.edu/papi/) library for collecting low level performance metrics, e.g., number of instructions, cache accesses, cache misses, etc. That means that PAPI must be properly installed in the target system where the application is going to be ran.  You can compile PAPI from source following the instructions available in the PAPI root directory (file [INSTALL.txt](http://icl.cs.utk.edu/trac/papi/browser/INSTALL.txt)).

## How to use
It is quite simple to profile your application with Papify:

1. First, you need to add the @papify annotation above of the actors you need to profile and include with that as many attributes as PAPI events you want to add to the profiling. You can check available events for your platform using the command _papi_avail_.

2. You need to add the @papify annotation (with no other attributes) on top of the actions you need to profile inside the previously annotated actor. [Steps 1 and 2 examplified here](https://raw.githubusercontent.com/Papify/papiplot/master/papiplot/readme/annotations_example.png)

3. Finally, activate the Papify option in the _Compilation settings tab_ inside the _Run Configurations_ screen.

![Run Configurations](https://raw.githubusercontent.com/Papify/papiplot/master/papiplot/readme/comp_settings.png)

## Observations
- Depending on the platform, you might have limited resources, meaning that for instance you might not be able to add many events or doing so might reduce precision in metrics due to multiplex of hardware counters.

## Output
Once your *papified* ORCC application has been excetued, a new directory called *papi-output* will be created in the current path. For every actor affected by Papify, a *csv* file will be created with several columns:

1. Actor name
2. Action name
3. Event 1
4. Event 2
5. ...

Being there as many columns as events plus two for actor name and action name.

Example of a piece of an actual output csv file:
```
Actor; Action; PAPI_TOT_INS;PAPI_L1_DCM;PAPI_TOT_CYC;
"PCA";"receive_data_PCA_aligned";"22633";"211";"199601"
"PCA";"receive_data_PCA_aligned";"22410";"564";"20121"
"PCA";"receive_data_PCA";"22632";"576";"31281"
"PCA";"receive_data_PCA_aligned";"22410";"564";"20109"
"PCA";"receive_data_PCA";"22638";"578";"39199"
"PCA";"receive_data_PCA_aligned";"22412";"555";"22463"
"PCA";"receive_data_PCA";"22631";"572";"24577"
"PCA";"receive_data_PCA_aligned";"22411";"556";"22274"
"PCA";"receive_data_PCA_aligned";"22410";"571";"29546"
```

Note that every line means one execution of the corresponding action.

##Data processing
From here on you can use the generated data in whatever way you want, but here are a couple of suggestions:

###1. PapiPlot
PapiPlot provides some basic processing and nice graphs for data generated with Papify. You can find it's repository [here on GitHub](https://github.com/Papify/papiplot)

Here's an example of a histogram generated with PapiPlot:
![Alt text](https://raw.githubusercontent.com/Papify/papiplot/master/papiplot/readme/papiplot_overall_.png?raw=true "Optional Title")

###2. Pivot tables with Excel
Excel 2013 comes with great, easy to use features to process data with pivot tables reading the data from csv files.

Previous versions of Excel also include pivot tables but it is not as simple to use as in the 2013 edition.
