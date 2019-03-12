The state estimation user options should be defined using variable *estimate*, in the following form:
  1. **estimate.grid**: name of the mat-file that contains power system and measurement data
      * example: estimate.grid = 'ieee300_411';
  2. **estimate.module**: non-linear, PMU or DC state estimation
      * flow.module = 1 - non-linear state estimation
      * flow.module = 2 - state estimation only with PMUs (still in progress)
      * flow.module = 3 - DC state estimation      
  3. **estimate.flat** or **estimate.warm** or **estimate.random**: initialize the Gauss-Newton method (for the non-linear state estimation, see figure with options i1, i2, i3)
      * example: estimate.flat = [0 1] -  same initial values for voltage angles (degree) and magnitudes (p.u.) 
      * flow.warm = 1 - initial point is defined as the one applied in the AC power flow 
      * flow.warm = 2 - initial point is defined using exact values (if exist) 
      * example: estimate.random = [-0.5 0.5 0.95 1.05] - initial point is defined using random perturbation between minimum and maximum values of the voltage angles (degree), and minimum and maximum values of the voltage magnitudes (p.u.)     
  4. **estimate.bus**, **estimate.branch**, **estimate.estimation** and **estimate.evaluation**: display
      * estimate.bus = 1 - on      
      * estimate.branch = 1 - on
      * estimate.estimation = 1 - on      
      * estimate.evaluation = 1 - on       
   5. **estimate.save**: write display data to a text file
      * flow.save = 1 - on 
   6. **estimate.linear**: export the system model (matrix and vectors) for the linear state estimation problems in the variable *data.extras*
      * estimate.linear = 1 - on       

<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/state_estimation_chart.png" width="95%" height="95%">
</p>


Note that currently phasor measurements are integrated using polar coordinates resulting in the more accurate state estimates in comparison to the rectangular measurement representation, but it requires larger computing time and causes possible ill-conditioned. 