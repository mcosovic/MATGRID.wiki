The input data are located in the *data_power_grid* directory, as the mat-file with the struct variable *data*. The state estimation module, except measurement data, requires quantities that describes the physical structure of the power system, and those are located in variable *data.system*. Measurement data is given in variables *data.legacy* and *data.pmu*, with variables *flow*, *current*, *injection*, *voltage* for legacy measurements, and *current*, *voltage* for phasor measurement units (PMUs). 

The minimum amount of information with each instance of the data structure to run the module requires one of the types of measurements (e.g., *data.legacy.flow*). 

First, we describe the structure of the variable *data.legacy*.
  - **data.legacy.flow** with columns: (1) from bus number; (2) to bus number; (3) active power flow measurement; (4) active power flow variance; (5) on/off status; (6) reactive power flow measurement; (7) reactive power flow variance; (8) on/off status; (9) active power flow exact value (optional); (10) reactive power flow exact value (optional) 
  - **data.legacy.current** with columns: (1) from bus number; (2) to bus number; (3) line current magnitude measurement; (4) line current magnitude variance; (5) on/off status; (6) line current magnitude exact value (optional)
  - **data.legacy.injection** with columns: (1) bus number; (2) active power injection measurement; (3) active power injection variance; (4) on/off status; (5) reactive power injection measurement; (6) reactive power injection variance; (7) on/off status; (8) active power injection exact value (optional); (9) reactive power injection exact value (optional)   
  - **data.legacy.voltage** with columns: (1) bus number; (2) bus voltage magnitude measurement; (3) bus voltage magnitude variance; (4) on/off status; (6) bus voltage magnitude exact value (optional) 

In the following, we describe the structure of the variable *data.pmu*.
  - **data.pmu.current** with columns: (1) from bus number; (2) to bus number; (3) line current magnitude measurement; (4) line current magnitude variance; (5) on/off status; (6) line current angle measurement; (7) line current angle variance; (8) on/off status; (9) line current magnitude exact value (optional); (10) line current angle exact value (optional)
  - **data.pmu.voltage** with columns: (1) bus number; (2) bus voltage magnitude measurement; (3) bus voltage magnitude variance; (4) on/off status; (5) bus voltage angle measurement; (6) bus voltage angle variance; (7) on/off status; (8) bus voltage magnitude exact value (optional); (9) bus voltage angle exact value (optional).
  
Note that all quantities should be given in (p.u.) or (radian). 