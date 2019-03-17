The module runs the non-linear and DC state estimation, as well as the linear state estimation only with PMUs. The non-linear state estimation routine uses the Gauss-Newton method. 

The phasor measurement provided by PMU is formed by a magnitude, equal to the root mean square value of the signal, and phase angle, where measurement errors are also related with magnitude and angle of the phasor. Thus, the PMU outputs phasor measurement in polar coordinates. This representation is implemented in the nonlinear state estimation module.

The linear state estimation only with PMUs is based on the rectangular coordinates, where the covariance matrix is transformed from polar to rectangular coordinates.

