The variance settings represent an additional option of the state estimation module. It allows changing of measurement values according to defined variances. To successfully execute the routine, exact values of electrical quantities must be known and given in the input [variables](https://github.com/mcosovic/PowerMarieEdu/wiki/State-Estimation-Input-Data). 

Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance. 

### Examples:
```
leeloo('data5_6', 'nonlinear', 'legRedundancy', 4, 'legUnique', 1e-4, 'main');
leeloo('data5_6', 'nonlinear', 'warm', 'bad', 'legRedundancy', 'legRandom', 'main');
leeloo('data5_6', 'pmu', 'bad', 'pmuOptimal', 'pmuType', 'estimate');
leeloo('data5_6', 'dc', 'legDevice', [10 0 4 0], 'legUnique', 'estimate', 'save');
```

### Syntax:
```
leeloo(DATA, METHOD, START, BAD, SET, VARIANCE, DISPLAY, EXPORT)
```
### Description:
```
leeloo(DATA, METHOD, START, BAD, SET, VARIANCE, DISPLAY, EXPORT) defines measurement values
```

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
