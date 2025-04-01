# Future Development List

We list here items for future development to extend the utility of the package, in order of priority:

## 1. Development of Classes for Particle MCMC algorithms

As a matter of priority, one needs to develop a framework for implementing Particle MCMC on both standard SSMs and CD-SSMs. The first attempt at this implementation should only use equidistant observations, to make things easier.

One should also write an mcmc worker function so that it is possible to run MCMC algorithms in parallel.

## 2. Improved Tests for the package

The current suite of tests for the filtering and the smoothing methods are very limited: 

For each of the 4 types of diffusion process (SDE, MvEllipticSDE, MvIntegratedSDE, MvTwiceIntegratedSDE), develop tests for both filtering and smoothing, where the benchmark is a Linear, Gaussian CD-SSM. 

Also, add some Github actions to automate the testing - this will make it better for when it is released.

## 3. Automated evaluation of the Predictive Distribution

Given fixed parameters for a State Space Model, one can estimate via Monte Carlo, the predictive distribution of the latent signal $X_{t+1} | Y_{1:t}=y_{1:t}$ and the predictive distribution of the future observation: $Y_{t+1} | Y_{1:t}=y_{1:t}$. This could be further extended, to K-step ahead prediction.

There are multiple issues with the current setup, as to why we can't use this approach:

## 4. Path dependent observation densities: for SV-CD-SSMs:

Currently, the observation densities in a CD-SSM must depend only on a function of the end point of the path. We would like to run experiments on SV-CD-SSMs, for which the observation density depends on a function of the full path. To do this, we need to change the API for CD-SSMs so that the observation density can be a function of the full path. This will be useful for the MSc projects.

The volatility in these processes may hit 0 when using numerical schemes. Have a think about how to resolve this. For the CIR process, exact simulation could be used, but it is expensive.

## Higher Order Numerical Schemes for Different Classes of SDEs

Currently, only the standard Euler scheme has been implemented for Multivariate schemes. It may be beneficial to use higher order schemes in the algorithms instead, to reduce discretisation bias.

## Collectors for Online Smoothing of Additive Functionals 

Add new algorithms that implement Online Smoothing for CD-SSMs. You have started this implementation already on the branch `dev-online-smth` in the file `collectors.py`.

## The Continuous-Discrete Smoother

The Continuous-Discrete filters and smoothers developed by Simo Sarkka and Arno Solin, naturally could be included within this package, analogously to the way in which the Kalman filter is implemented within the Particles package.

