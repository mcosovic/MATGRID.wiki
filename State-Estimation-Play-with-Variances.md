Play with variances represents an additional option of the state estimation module. It allows changing of measurement values according to defined settings for variances. To successfully execute the routine, exact values of electrical quantities must be known and given in the input [variables](https://github.com/mcosovic/PowerMarieEdu/wiki/State-Estimation-Input-Data). 

### Examples:
```
leeloo('data5_6', 'pmuUnique', 1e-12');
leeloo('data5_6', 'legUnique', 1e-4);
```

### Syntax:
```
leeloo(DATA, LIMITS, SET)
leeloo(DATA, LIMITS, SET, VARIANCE)

```
### Description:
  - leeloo(DATA, LIMITS, SET) defines measurment set, active and inactive measurments 
  - leeloo(DATA, LIMITS, SET, VARIANCE) defines measurment variances


### Input Arguments:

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

Note, except for the first input, the order of other inputs is arbitrary, as well as their appearance.
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_estimation_chart.svg"  width=100%>
</p>

### References
[1] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.