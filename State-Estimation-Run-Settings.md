The state estimation options should be given as input arguments of the `leeloo` function in the m-file `state_estimation.m`.

### Examples:
```
leeloo('data5_6', 'nonlinear', 'bus');
leeloo('data5_6', 'nonlinear', 'warm', 'bus', 'branch');
leeloo('data5_6', 'pmu', 'pmuOptimal', 'save');
leeloo('data5_6', 'dc', 'bus');
leeloo('data5_6', 'dc', 'legRedundancy', 4, 'branch');  
```

### Syntax:
```
leeloo(DATA, METHOD)
leeloo(DATA, METHOD, START)
leeloo(DATA, METHOD, START, SET)
leeloo(DATA, METHOD, START, SET, DISPLAY, EXPORT) 
```
### Description:
 - leeloo(DATA, METHOD) computes the state estimation problem
 - leeloo(DATA, METHOD, START) initialize the Gauss-Newton Method
 - leeloo(DATA, METHOD, START, SET) defines measurement set, active and inactive measurements
 - leeloo(DATA, METHOD, START, SET, DISPLAY, EXPORT) allows to show results and export models

#### Input Arguments:

</br>
DATA

  | Example| Description 
  | --- | --- |
  |`'ieee30_41'`| first input argument in the `leeloo` function

<br>
</br>
METHOD

  | Command | Description 
  | --- | --- |
  |`'nonlinear'`| non-linear state estimation 
  |`'pmu'`| linear state estimation only with PMUs
  |`'dc'`| DC state estimation 

<br>
</br>
START

  | Command | Description | Default 
  | --- | --- | ---
  |`'warm'`| the initial point is defined as the one applied in AC power flow | 
  |`'exact'`| the initial point is defined from the exact values, if those exist|
  |`'flat',value`| `value = [x y]`, unique initial values for voltage angles (x) in  degree and magnitude (y) in per-unit |  x = 0, y = 1
  |`'random',value`| `value = [x y z v]`, random perturbation between the minimum (x) and maximum (z) values of voltage angles in degrees, and minimum (z) and maximum (v) values of voltage magnitudes in per-units | x = -0.5, y = 0.5, z = 0.95, v = 1.05

<br>
</br>
SET

  | Command <img width=450/> | Description | Default<img width=150/>
  | --- | --- | ---
  |`'pmuOptimal'`| optimal PMU location to make the entire system completely observable only by phasor measurements [1] |  
  |`'pmuRedundancy',value`| `value = x`, randomize phasor measurements according to redundancy x| maximum value of legacy redundancy
  |`'pmuDevice',value`| `value = x`, enables phasor measurements according to number of measurement devices x placed on buses |  all PMUs are active
  |`'legRedundancy',value`| randomize legacy measurements according to redundancy x | maximum value of phasor redundancy
  |`'legDevice',value`| `value = [x y z v]`, enables legacy measurements according to device subsets [power flow], [current magnitude], [power injection], [voltage magnitude]| all legacy devices are active

<br>
</br>
DISPLAY

  | Command | Description 
  | --- | --- |
  |`'bus'`| bus data display 
  |`'branch'`| branch data display
  |`'estimate'`| estimation data display 
  |`'error'`| evaluation data display

<br>
</br>
EXPORT

  | Command <img width=100/> | Description 
  | --- | --- |
  |`'save'`| save display data 
  |`'export'`| export the system model without slack bus (for linear state estimation problems, exports in data.extras)
  |`'exportSlack'`| export the system model with slack bus (for linear state estimation problems, exports in data.extras) 

Note, except for the first input, the order of other inputs is arbitrary, as well as their appearance.


<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/state_estimation_chart.svg"  width=100%>
</p>

### References
[1] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.