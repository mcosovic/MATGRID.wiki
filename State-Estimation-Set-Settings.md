The set settings represent an additional option of the state estimation module. It allows changing of active sets of measurements according to the different settings.

Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance. 

### Syntax:
```
runse(..., SET) 
```

### Description:
```
runse(..., SET) defines the measurement set (active and inactive measurements)
```

### Examples:
```
runse('ieee14_20', 'nonlinear', 'warm', 'legRedundancy', 4, 'main');
runse('ieee14_20', 'nonlinear', 'bad', 'pmuDevice', 4, 'legRedundancy', 4, 'main');
runse('ieee14_20', 'pmu', 'bad', 'pmuOptimal', 'estimate');
runse('ieee14_20', 'dc', 'legDevice', [10 0 4 0], 'estimate', 'save');
```

### Input Arguments:

</br>
SET

  | Command | Description 
  | --- | --- 
  |`'pmuOptimal'`| optimal PMU location to make the entire system completely observable only by phasor measurements   
  |`'pmuRedundancy',value`| random selection of phasor measurements (angles and magnitudes) according to redundancy [x] <br> `value = x, default setting: maximum redundancy`
  |`'pmuDevice',value`| `value = x`, enables phasor measurements according to the number of measurement devices (x) placed on buses, default setting: `all PMUs are active`
  |`'legRedundancy',value`| `value = x`, random selection of legacy measurements according to redundancy (x), default setting: `maximum value of phasor redundancy`
  |`'legDevice',value`| `value = [x y z v]`, enables legacy measurements according to device subsets [power flow], [current magnitude], [power injection], [voltage magnitude], default setting: `all legacy devices are active`