The power flow user options should be defined using the struct variable *flow*, in the following form:
  1. **grid**: name of the mat-file that contains power system data
      * example: flow.grid = 'ieee300_411';
  2. **module**: AC or DC power flow
      * flow.module = 1 - AC power flow
      * flow.module = 2 - DC power flow
  3. **reactive** and **flow.voltage**: forces reactive power and voltage magnitude constraints
      * flow.reactive = 1 - on
      * flow.voltage = 1 - on      
  4. **bus** and **flow.branch**: display
      * flow.bus = 1 - on      
      * flow.branch = 1 - on        
   5. **save**: write display data to a text file
      * flow.save = 1 - on     

<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_flow_chart.svg"  width=100%>
</p>
