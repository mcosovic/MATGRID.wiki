PowerMarieEdu is intended as a simulation tool for researchers and educators that is easy-to-use MATLAB package, with source code released under MIT License. It allows a variety of display and manipulation options.

The software package provides the solution of the AC and DC power flow, the non-linear and DC state estimation, as well as the linear state estimation only with PMUs, with standalone measurement generator.

Besides the state estimation algorithms, we implemented the bad data detection and identification routine using the largest normalized residual test.

### Modules

There are three main modules:
1. **Power Flow** - using the executive m-file `power_flow.m` runs the AC and DC power flow analysis

2. **State Estimation** - using the executive m-file `state_estimation.m` runs the non-linear, DC and PMU state estimation, where measurement variances and sets can be changed
   
3. **Standalone Measurement Generator** - using the executive m-file `generator.m` generates a set of measurements according to the AC power flow analysis, feel free to play with the obtained measurements using the state estimation module