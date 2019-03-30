The power flow settings should be given as input arguments of the function `runpf`. Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance.

###  Examples:
```
runpf('ieee14_20', 'nr', 'main');
runpf('ieee14_20', 'fdnr', 'main');
runpf('ieee14_20', 'gs', 'reactive', 'main');
runpf('ieee14_20', 'dc', 'main', 'branch' 'save'); 
```

### Syntax:
```
runpf(DATA, METHOD);
runpf(DATA, METHOD, LIMIT);
runpf(DATA, METHOD, LIMIT, ATTACH);
runpf(DATA, METHOD, LIMIT, ATTACH, DISPLAY, EXPORT); 
```

### Description:
```
runpf(DATA, METHOD) computes power flow problem
runpf(DATA, METHOD, LIMIT) considering reactive power and voltage magnitude limits
runpf(DATA, METHOD, LIMIT, ATTACH) considering the maximum number of iterations
runpf(DATA, METHOD, LIMIT, ATTACH, DISPLAY, EXPORT) showing results and export models
```

### Input Arguments:

</br>
DATA

  | Example| Description 
  | --- | --- |
  |`'ieee30_41'`| first input argument in the `runpf` function 

<br>
</br>
METHOD

  | Command | Description 
  | --- | --- |
  |`'nr'`| AC power flow analysis using Newton-Raphson algorithm
  |`'gs'`| AC power flow analysis using Gauss-Seidel algorithm
  |`'dnr'`| AC power flow analysis using decoupled Newton-Raphson algorithm
  |`'fdnr'`| AC power flow analysis using fast decoupled Newton-Raphson algorithm 
  |`'dc'`| DC power flow analysis
 
<br>
</br>
 LIMITS

  | Command | Description 
  | --- | --- |
  |`'reactive'`| forces reactive power constraints
  |`'voltage'`| forces voltage magnitude constraints 

<br>
</br>
 ATTACH

  | Command | Description 
  | --- | --- |
  |`'maxIter',value`| AC power flow maximum number of iterations `x` <br>  `value = x, default setting: 400 (nr), 2000 (gs), 1500 (dnr), 1000 (fdnr)`


<br>
</br>
 DISPLAY

  | Command | Description 
  | --- | --- |
  |`'main'`| main bus data display
  |`'flow'`| power flow data display

<br>
</br>
 EXPORT

  | Command | Description 
  | --- | --- |
  |`'save'`| save data display


### Flowchart
The power flow flowchart depicts the algorithm process according to user settings.
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.svg">
</p>

