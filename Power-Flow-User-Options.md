The power flow user options should be defined using variable *flow*, in the following form:
  1. **flow.grid**: name of the mat-file that contains power system data
      * example: flow.grid = 'ieee300_411';
  2. **flow.module**: AC or DC power flow
      * flow.module = 1 - AC power flow
      * flow.module = 2 - DC power flow
  3. **flow.reactive** and **flow.voltage**: forces reactive power and voltage magnitude constraints
      * flow.reactive = 1 - on
      * flow.voltage = 1 - on      
  4. **flow.bus** and **flow.branch**: display
      * flow.bus = 1 - on      
      * flow.branch = 1 - on        
   5. **flow.save**: write display data to a text file
      * flow.save = 1 - on     

<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.png" width="90%" height="90%">
</p>
