## PowerMarieEdu

The software package provides the solution of the AC and DC power flow, the non-linear and DC state estimation, as well as the state estimation with PMUs, with built-in measurements generator.

Note that the state estimation only with PMUs is still in progress.

### Modules

There are three main modules:
1. **Power Flow** - using the executive m-file *power_flow.m* runs the AC and DC power flow analysis,

2. **State Estimation** - using the executive m-file *state_estimation.m* runs the non-linear, DC and PMU state estimation,
   
3. **State Estimation with Built-in Measurements Generator** - using the executive m-file *power_estimation.m* runs the AC power flow analysis, generates a set of measurements and immediately proceeds with one of the state estimation routines.