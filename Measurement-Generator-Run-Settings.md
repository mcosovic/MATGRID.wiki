The module uses the AC power flow analysis to generate measurement values. Standalone measurement generator receives inputs for measurement variances, and inputs for measurement sets, to produce measurement data. The settings should be given as input arguments of the function `rungen`.

Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance. 

### Syntax:
```
rungen(DATA, LIMIT, ATTACH, SET)
rungen(DATA, LIMIT, ATTACH, SET, VARIANCE)
```

### Description:
```
rungen(DATA, LIMIT, ATTACH, SET) defines the measurement set (active and inactive measurements)
rungen(DATA, LIMIT, ATTACH, SET, VARIANCE) defines measurement values according to a given predefined variances
```

### Output:
```
[data] = rungen(...) returns the power system and measurement data
```

### Examples:
```
rungen('ieee14_20', 'pmuOptimal', 'pmuUnique', 1e-12');
rungen('ieee14_20', 'legDevice', [10 0 4 0], 'legUnique', 1e-4);
```

### Input Arguments:

</br>
DATA

  | Example| Description 
  | --- | --- |
  |`'ieee30_41'`| loads the power system data <br> (first input argument in the `rungen` function) 

<br>
</br>
 LIMIT

  | Command | Description 
  | --- | --- |
  |`'reactive'`| forces reactive power constraints
  |`'voltage'`| forces voltage magnitude constraints 

<br>
</br>
 ATTACH

  | Command | Description 
  | --- | --- |
  |`'maxIter',value`| specifies the maximum number of iterations x for the Gauss-Newton algorithm <br> `value = x, default setting: 500`

<br>
</br>
SET

  | Command | Description 
  | --- | --- 
  |`'pmuOptimal'`| optimal PMU location to make the entire system completely observable by phasor measurements only [1]   
  |`'pmuRedundancy',value`| `value = x`, random selection of phasor measurements according to redundancy (x), default setting: `maximum value of legacy redundancy`
  |`'pmuDevice',value`| `value = x`, enables phasor measurements according to number of measurement devices (x) placed on buses, default setting: `all PMUs are active`
  |`'legRedundancy',value`| `value = x`, random selection of legacy measurements according to redundancy (x), default setting: `maximum value of phasor redundancy`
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

### Flowchart
The measurement generator flowchart depicts the algorithm process according to user settings.
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/generator_chart.svg">
</p>

### References
[1] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.