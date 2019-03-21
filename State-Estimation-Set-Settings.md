The set settings represent an additional option of the state estimation module. It allows changing of active sets of measurements according to different settings.

Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance. 

### Examples:
```
leeloo('data5_6', 'nonlinear', 'legRedundancy', 4, 'main');
leeloo('data5_6', 'nonlinear', 'warm', 'bad', 'pmuDevice', 4, 'legRedundancy', 4, 'main');
leeloo('data5_6', 'pmu', 'bad', 'pmuOptimal', 'estimate');
leeloo('data5_6', 'dc', 'legDevice', [10 0 4 0], 'estimate', 'save');
```

### Syntax:
```
leeloo(DATA, METHOD, START, BAD, SET, DISPLAY, EXPORT) 
```

### Description:
```
leeloo(DATA, METHOD, START, BAD, SET, DISPLAY, EXPORT) defines measurment set
```

### Input Arguments:

</br>
SET

  | Command | Description 
  | --- | --- 
  |`'pmuOptimal'`| optimal PMU location to make the entire system completely observable only by phasor measurements [1]   
  |`'pmuRedundancy',value`| `value = x`, randomize phasor measurements according to redundancy (x), default setting: `maximum value of legacy redundancy`
  |`'pmuDevice',value`| `value = x`, enables phasor measurements according to number of measurement devices (x) placed on buses, default setting: `all PMUs are active`
  |`'legRedundancy',value`| `value = x`, randomize legacy measurements according to redundancy (x), default setting: `maximum value of phasor redundancy`
  |`'legDevice',value`| `value = [x y z v]`, enables legacy measurements according to device subsets [power flow], [current magnitude], [power injection], [voltage magnitude], default setting: `all legacy devices are active`

### References
[1] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.