PowerMarieEdu is the simulation tool for researchers and educators that is easy-to-use MATLAB package, with source code released under MIT License. It allows a variety of display and manipulation options.

The software package, inter alia, includes:
 - AC power flow analysis,
 - DC power flow analysis,
 - non-linear state estimation,
 - linear DC state estimation,
 - linear state estimation only with PMUs,
 - least absolute value state estimation [1, Sec. 6.5], 
 - optimal PMU placement [2],
 - bad data processing [1, Sec. 5.7].

### Modules

There are three main modules:
 - **Power Flow** - using the executive m-file `power_flow.m` runs the AC and DC power flow analysis;

 - **State Estimation** - using the executive m-file `state_estimation.m` runs the non-linear, DC and PMU state estimation, where measurement variances and sets can be changed;
   
 - **Standalone Measurement Generator** - using the executive m-file `generator.m` generates a set of measurements according to the AC power flow analysis.

#### References
[1] A. Abur and A. Exposito, “Power System State Estimation: Theory and Implementation,” ser. Power Engineering. Taylor & Francis, 2004.

[2] B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.

