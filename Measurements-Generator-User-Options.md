The module combines the power flow and state estimation options, where additional options are used for measurements generator. 

Built-in measurements generator receives inputs for measurement variances as struct variables *legvariance* (legacy measurements) and *pmuvariance* (phasor measurements), and inputs for measurement sets as struct variables *legset* (legacy measurements) and *pmuset* (phasor measurements). 

First, we describe options for generating measurement variances.

  1. **unique**: applied the unique variance over all legacy or measurements from PMUs
      * example: legvariance.unique = 1e-06 
      * example: pmuvariance.unique = 1e-08   
  2. **random**: randomized variances within limits [min max] applied over all legacy or measurements from PMUs
	  * example: legvariance.random = [1e-05 1e-04]
	  * example: pmuvariance.random = [1e-08 1e-06]
  3. **type**: variances applied over the subset of legacy measurements [active flow], [reactive flow], [current magnitude], [active injection], [reactive injection], [voltage magnitude], or over the subset of measurements from PMUs [current magnitude], [current angle], [voltage magnitude], [voltage angle]
     * example: legvariance.type = [1e-06 1e-08 1e-08 1e-08 1e-06 1e-06]
     * example: pmuvariance.type = [1e-12 1e-10 1e-12 1e-10]

In the following, we describe options for generating measurement sets. 
  1. **redundancy**: randomized active (on status) legacy measurements or measurements from PMUs (magnitudes and angles) according to the redundancy
     * example: legset.redundancy = 2.5 
     * example: pmuset.redundancy = 1.5
  2. **device**: number of active (on status) measurement devices is defined over the subset of legacy devices [power flow], [current magnitude], [power injection], [voltage magnitude], over the PMUs
     * example: legset.device = [20 10 5 6]
     * example: pmuset.device = 10 
  3. **optimal**: optimal PMUs placement to make the entire system observable only by PMUs [1]
     * pmuset.optimal = 1 - on

<p align="center">
<img src="https://github.com/mcosovic/PowerMarieEdu/blob/master/doc/figures/power_estimation_chart.svg"  width=100%>
</p>

### References
B. Gou, “Optimal placement of PMUs by integer linear programming,” IEEE Trans. Power Syst., vol. 23, no. 3, pp. 1525–1526, Aug. 2008.