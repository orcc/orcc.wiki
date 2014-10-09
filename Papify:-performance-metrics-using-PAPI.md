Papify is an option included inside ORCC (C backend) that helps determine the performance of applications modeled with the CAL language.

## Set up
Papify uses the [Performance API (PAPI)](http://icl.cs.utk.edu/papi/) library for collecting low level performance metrics, e.g., number of instructions, cache accesses, cache misses, etc. That means that PAPI must be properly installed in the target system where the application is going to be ran.  You can compile PAPI from source following the instructions available in the PAPI root directory (file [INSTALL.txt](http://icl.cs.utk.edu/trac/papi/browser/INSTALL.txt)).

## How to use
It is quite simple to profile your application with Papify:

1. First, you need to add the @papify annotation above of the actors you need to profile and include with that as many attributes as PAPI events you want to add to the profiling. You can check available events for your platform using the command _papi_avail_.

2. You need to add the @papify annotation (with no other attributes) on top of the actions you need to profile inside the previously annotated actor.

[Steps 1 and 2 examplified here](http://i.imgur.com/EiIcTXO.png)

3. Finally, activate the Papify option in the _Compilation settings tab_ inside the _Run Configurations_ screen.

![Run Configurations](http://i.imgur.com/zMXgv3l.png)

## Observations
- Depending on the platform, you might have limited resources, meaning that for instance you might not be able to add many events or doing so might reduce precision in metrics due to multiplex of hardware counters.

## Output data and visualization