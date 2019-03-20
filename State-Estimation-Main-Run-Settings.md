The state estimation settings should be given as input arguments of the `leeloo` function in the m-file `state_estimation.m`. Here, we are given the main settings to run the module, and we draw your attention to the additional options, where measurement values and sets can be changed.

Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance. 

### Examples:
```
leeloo('data5_6', 'nonlinear', 'bus');
leeloo('data5_6', 'nonlinear', 'warm', 'bad', [3 5] 'main', 'flow');
leeloo('data5_6', 'pmu', 'pmuOptimal', 'estimate');
leeloo('data5_6', 'dc', 'bus', 'save');
```

### Syntax:
```
leeloo(DATA, METHOD)
leeloo(DATA, METHOD, START)
leeloo(DATA, METHOD, START, BAD)
leeloo(DATA, METHOD, START, BAD, DISPLAY, EXPORT) 
```
### Description:
 - leeloo(DATA, METHOD) computes the state estimation problem
 - leeloo(DATA, METHOD, START) initialize the Gauss-Newton Method
 - leeloo(DATA, METHOD, START, BAD) bad data detection and identification
 - leeloo(DATA, METHOD, START, BBAD, DISPLAY, EXPORT) allows to show results and export models

### Input Arguments:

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

  | Command | Description
  | --- | --- |
  |`'warm'`| the initial point is defined as the one applied in AC power flow  
  |`'exact'`| the initial point is defined from the exact values, if those exist
  |`'flat',value`| `value = [x y]`, unique initial values for voltage angles (x) in degree and magnitude (y) in per-unit, default setting: `value = [0 1]` 
  |`'random',value`| `value = [x y z v]`, random perturbation between the minimum (x) and maximum (z) values of voltage angles in degrees, and minimum (z) and maximum (v) values of voltage magnitudes in per-units, default setting: `value = [-0.5 0.5 0.95 1.05]` 

<br>
</br>
BAD

  | Command | Description
  | --- | --- |
  |`'bad',value`| `value = x`, bad data detection and identification according to the identification threshold (x), default setting: `value = 3`
  |`'bad',value`| `value = [x y]`, bad data detection and identification according to the identification threshold (x), with the maximum number of passes (y) throughout the state estimation algorithm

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
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/state_estimation_chart.svg"  width=99%>
</p>

### References
[1] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.