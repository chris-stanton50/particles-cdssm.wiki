# Library Tests

We outline here the tests that are implemented to check that the particle-based methods implemented in the library are performing as expected:

## Filtering

### Introduction

The goal of the filtering problem is to approximate, online for each $t \in 0, \dots, T$, the following quantities:

- $\log(p(y_{0:t}))$ estimators of the normalising contant
- $P_t[X_t \in dx_t| Y_{0:t}=y_{0:t}]$ the filtering distributions

It is well-known that for a particle filter, the estimator: $\hat{p}(y_{0:t})$ is unbiased. 

The aim of the forward and backward proposals, is to propose particles more efficiently, so that the variance of the importance weights is reduced, thus resulting in estimators of the target distribution that have e.g lower variance. This should be the case for any model, but the effect will be more pronouned when the observations are informative. 

To test whether the filtering CDSSM-SMC algorithms are working correctly, we implement the following test:

### Test Outline:

We construct a Linear CD-SSM, using an SDE from each of the 4 main classes. A linear CD-SSM, is one where the latent SDE is a Linear SDE, and the observation density is Linear, Gaussian. This case is chosen, because the true values of the quantities that we are estimating using particle filters, are known: they can be found using a standard Kalman Filter: 

- SDE
- MvEllipticSDE
- IntegratedSDE
- TwiceIntegratedSDE

We choose the observation density of the chosen CD-SSM, such that it is informative - the std of the noise is chosen such that it is 10% of the noise in the signal.

Having chosen an appropriate SDE from the above classes, we generate all the possible FK models that can be generated to represent the sequence of target distribution that emerge from the CD-SSM. We use `particles.core.multiSMC` and `particles_cdssm.core.multiCDSSM_SMC` to run particle filters in parallel. We store estimators of $\log(p(y_{0:t}))$ and $E[X_{t,d}|Y_{0:t}=y_{0:t}]$ $Var[X_{t,d}|Y_{0:t}=y_{0:t}]$ for each dimension $d$, for each $t \in \{0, \dots, T\}$.

We also run fk models constructed using the true transition density of the signal process.
We also run the Kalman filter on the chosen Linear CD-SSM, so that the true values are obtained. 

In the current version of the tests, we only evaluate the performance of estimation of the quantity $
\log(p(y_{0:t}))$. Pilot runs show that it is challenging to distinguish performance of estimation of moments of the filtering distributions from a small number of runs.

We rank the performanace of estimation of the log-likelihood for each of the FK models by estimating the MAE of the estimator. We check that one estimator of the MAE is statistically significantly better than another, by checking the 95% confidence intervals of the MAE estimators, assuming the normality results of the CLT. We would assume that we would obtain the following results:

- The worst performing methods will be Bootstrap and variants of the bootstrap method.
- All methods based on Forward and Backward proposals should outperform the boostrap methods.
- The best performing methods will be backward methods where the choice of proposal for the diffusion bridge, corresponds to the true diffusion bridge. In these cases, the data-augmented particle filtering approach reduces to a standard particle filtering approach without data augmentation.

## Smoothing

### Introduction 

The goal of the (offline) smoothing problem, is to approximate the distribution $X_{0:T}|Y_{0:T}=y_{0:T}$. The output of a particle filter immediately implies an approximation of the above target distribution, via genealogy tracking. However, when $T$ is large, such algorithms suffer from path degeneracy: the resampling at each timestep gradually eliminates possible particle ancestors until an estimate of $X_t|Y_{0:T}=y_{0:T}$ for $t <<T$  consists of only a single particle. 

Alternative FFBS (Forward Filtering, Backward Sampling) algorithms that are based on simulation of the smoothing skeleton have been proposed. These algorithms resample the ancestors on the backward pass to mitgate the path degeneracy effect.  

### Test Outline

To test whether the smoothing algorithms are implemented correctly, we test for each of the 3 transformed Feynamn-Kac models: the `BootstrapReparameterisedDA`, the `ForwardReparametersedDA` and the `BackwardReparameterisedDA`, whether the ancestors are changing, and whether the methods that change ancestors result in estimation of the correct new target distribution. This can be evaluated through a single run of the particle smoother, for a large number of particles.

The tests for the filtering problem evaluate whether the pathspace likelihoods for the diffusion bridge proposals and the pathspace likelihoods constructed using Girsanov's formula are implemented correctly. This test only evaluates whether the `logpt` function, constructed for each of the reparameterised Feynman-Kac models, is implemented correctly.   

