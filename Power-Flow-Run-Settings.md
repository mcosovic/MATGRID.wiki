The power flow settings should be given as input arguments of the `leeloo` function in the m-file `power_flow.m`. Although the syntax is given in a certain order, for methodological reasons, only ``DATA`` must appear as the first input argument, and the order of other inputs is arbitrary, as well as their appearance. 

###  Examples:
```
leeloo('data5_6', 'ac', 'main');
leeloo('data5_6', 'ac', 'reactive', 'main');
leeloo('data5_6', 'dc', 'main', 'branch' 'save'); 
```

### Syntax:
```
leeloo(DATA, METHOD);
leeloo(DATA, METHOD, LIMIT);
leeloo(DATA, METHOD, LIMIT, DISPLAY, EXPORT); 
```

### Description:
```
leeloo(DATA, METHOD) computes power flow problem
leeloo(DATA, METHOD, LIMIT) considering reactive power and voltage magnitude limits
leeloo(DATA, METHOD, LIMIT, DISPLAY, EXPORT) showing results and export models
```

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
  |`'ac'`| AC power flow analysis 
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
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.png">
</p>
<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.svg">
</p>

