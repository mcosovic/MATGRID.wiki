The module combines the power flow and state estimation options, where additional options are used for measurements generator. Built-in measurements generator receives inputs for measurement variances, and inputs for measurement sets, to produce measurement data. The settings should be given as input arguments of the `leeloo` function in the m-file `power_estimation.m`.

### Examples:
```
leeloo('data5_6', 'nonlinear', 'warm', 'bus');
leeloo('data5_6', 'pmu', 'pmuOptimal', 'pmuUnique', 1e-12, 'save');
leeloo('data5_6', 'dc', 'bus');
leeloo('data5_6', 'dc', 'legDevice', [10 0 4 0], 'branch');
leeloo('data5_6', 'dc', 'legUnique', 1e-4, 'branch');
```

### Syntax:
```
leeloo(DATA, LIMITS, METHOD)
leeloo(DATA, LIMITS, METHOD, START)
leeloo(DATA, LIMITS, METHOD, START, SET)
leeloo(DATA, LIMITS, METHOD, START, SET, VARIANCE)
leeloo(DATA, LIMITS, METHOD, START, SET, VARIANCE, DISPLAY, EXPORT)
```
### Description:
  - leeloo(DATA, LIMITS, METHOD) computes the AC power flow problem considering LIMITS (optional) and computes state estimation problem according to METHOD (sets and variances are defined by default settings)
  - leeloo(DATA, LIMITS, METHOD, START) initialize the Gauss-Newton Method
  - leeloo(DATA, LIMITS, METHOD, START, SET) defines measurment set, active and inactive measurments 
  - leeloo(DATA, LIMITS, METHOD, START, SET, VARIANCE) defines measurment variances
  - leeloo(DATA, LIMITS, METHOD, START, SET, VARIANCE, DISPLAY, EXPORT) allows to show results and export models


### Input Arguments:

</br>
DATA

  | Example| Description 
  | --- | --- |
  |`'ieee30_41'`| first input argument in the `leeloo` function

<br>
</br>
 LIMITS

  | Command | Description 
  | --- | --- |
  |`'reactive'`| forces reactive power constraints
  |`'voltage'`| forces voltage magnitude constraints 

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

  | Command | Description
  | --- | --- |
  |`'warm'`| the initial point is defined as the one applied in AC power flow  
  |`'exact'`| the initial point is defined from the exact values, if those exist
  |`'flat',value`| `value = [x y]`, unique initial values for voltage angles (x) in degree and magnitude (y) in per-unit, default setting: `value = [0 1]`
  |`'random',value`| `value = [x y z v]`, random perturbation between the minimum (x) and maximum (z) values of voltage angles in degrees, and minimum (z) and maximum (v) values of voltage magnitudes in per-units, default setting: `value = [-0.5 0.5 0.95 1.05]` 

<br>
</br>
SET

  | Command | Description 
  | --- | --- 
  |`'pmuOptimal'`| optimal PMU location to make the entire system completely observable only by phasor measurements [1]   
  |`'pmuRedundancy',value`| `value = x`, randomize phasor measurements according to redundancy (x), default setting: `maximum value of legacy redundancy`
  |`'pmuDevice',value`| `value = x`, enables phasor measurements according to number of measurement devices (x) placed on buses, default setting: `all PMUs are active`
  |`'legRedundancy',value`| `value = x`, randomize legacy measurements according to redundancy (x), default setting: `maximum value of phasor redundancy`
  |`'legDevice',value`| `value = [x y z v]`, enables legacy measurements according to device subsets [power flow], [current magnitude], [power injection], [voltage magnitude], default setting: `all legacy devices are active`

<br>
</br>
VARIANCE

  | Command | Description 
  | --- | --- 
  |`'pmuUnique',value`| `value = x`, applied unique variance (x) over all phasor measurements, default setting: `value = 1e-12`
  |`'pmuRandom',value`| `value = [x y]`, randomized variances within limits (x) and (y) applied over all phasor measurements, default setting: `value = [1e-12 1e-10]`
  |`'pmuType',value`| `value = [x y z v]`, defining variances over the subset of measurements from PMUs [current magnitude], [current angle], [voltage magnitude], [voltage angle], default setting: `value = [1e-10 1e-12 1e-10 1e-12]`  
  |`'legUnique',value`| `value = x`, applied unique variance (x) over all legacy measurements, default setting: `value = 1e-8`
 |`'legRandom',value`| `value = [x y]`, randomized variances within limits (x) and (y) applied over all legacy measurements, default setting: `value = [1e-9 1e-8]`
  |`'legType',value`| `value = [x y z v p q]`, defining variances over the subset of legacy measurements [active flow], [reactive flow], [current magnitude], [active injection], [reactive injection], [voltage magnitude], default setting `value = [1e-6 1e-8 1e-8 1e-6 1e-8 1e-8]`  

<br>
</br>
DISPLAY

  | Command | Description 
  | --- | --- |
  |`'main'`| main power flow bus data display
  |`'flow'`| power flow data display
  |`'bus'`| bus data display after state estimation 
  |`'branch'`| power flow data display after state estimation 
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
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_estimation_chart.svg"  width=100%>
</p>

### References
[1] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.