The state estimation options should be given as input arguments of the *leeloo* function in the m-file *state_estimation.m*.

#### Examples:
 - leeloo('data5_6', 'nonlinear', 'bus');
 - leeloo('data5_6', 'nonlinear', 'warm', 'bus', 'branch');
 - leeloo('data5_6', 'pmu', 'pmuOptimal', 'save');
 - leeloo('data5_6', 'dc', 'bus');
 - leeloo('data5_6', 'dc', 'legRedundancy', 4, 'branch');  

#### Syntax:
 - leeloo(DATA, METHOD)
 - leeloo(DATA, METHOD, START)
 - leeloo(DATA, METHOD, START, SET)
 - leeloo(DATA, METHOD, START, SET, DISPLAY, EXPORT) 

#### Description:
 - leeloo(DATA, METHOD) computes state estimation problem according to METHOD using power system and measurement DATA
 - leeloo(DATA, METHOD, START) initialize the Gauss-Newton Method
 - leeloo(DATA, METHOD, START, SET) defines measurement set, active and inactive measurements
 - leeloo(DATA, METHOD, START, SET, DISPLAY, EXPORT) allows to show results and export models

#### Input Arguments:
DATA: the first input argument in the leeloo function must contain a name of the mat-file that contains power system and measurement data

</br>
METHOD

  | Command | Description 
  | --- | --- |
  |`'nonlinear'`| non-linear state estimation 
  |`'pmu'`| linear state estimation only with PMUs
  |`'dc'`| DC state estimation 

</br>
START

  | Command <img width=550/> | Description | Default <img width=500/>
  | --- | --- | ---
  |`'warm'`| the initial point is defined as the one applied in AC power flow | - 
  |`'exact'`| the initial point is defined from the exact values, if those exist| -
  |`'flat', [X Y]`| unique initial values for voltage angles (X) in  degree and magnitude (Y) in per-unit |  [0 1]
  |`'random', [X Y Z V]`| random perturbation between the minimum (X) and maximum (Y) values of voltage angles in degrees, and minimum (Z) and maximum (V) values of voltage magnitudes in per-units | [-0.5 0.5 0.95 1.05]

</br>
SET

  | Command <img width=450/> | Description | Default<img width=150/>
  | --- | --- | ---
  |`'pmuOptimal'`| optimal PMU location to make the entire system completely observable only by phasor measurements | - 
  |`'pmuRedundancy', X`| randomize phasor measurements according to redundancy X| maximum value of legacy redundancy
  |`'pmuDevice', X`| enables phasor measurements according to number of measurement devices X placed on buses |  all PMUs are active
  |`'legRedundancy', X`| randomize legacy measurements according to redundancy X | maximum value of phasor redundancy
  |`'legDevice', [X Y Z V]`| enables legacy measurements according to device subsets [power flow], [current magnitude], [power injection], [voltage magnitude]| all legacy devices are active

</br>
DISPLAY

  | Command | Description 
  | --- | --- |
  |`'bus'`| bus data display 
  |`'branch'`| branch data display
  |`'estimate'`| estimation data display 
  |`'error'`| evaluation data display

</br>
EXPORT

  | Command <img width=150/> | Description 
  | --- | --- |
  |`'save'`| save display data 
  |`'export'`| export the system model without slack bus (for linear state estimation problems, exports in data.extras)
  |`'export slack'`| export the system model with slack bus (for linear state estimation problems, exports in data.extras) 

Note, except for the first input, the order of other inputs is arbitrary, as well as their appearance.


<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/state_estimation_chart.svg"  width=100%>
</p>