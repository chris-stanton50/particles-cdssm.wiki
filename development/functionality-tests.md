# Library Tests

We outline here the tests that are implemented to check that the particle-based methods implemented in the library are performing as expected:

## Filtering

### Introduction

The goal of the filtering problem is to approximate, online for each $t \in 0, \dots, T$, the following quantities:

- $\log(p(y_{0:t}))$ estimator of the logarithm of the normalising contant (log-marginal likelihood)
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

Having chosen an appropriate SDE from the above classes, we consider all the possible FK models that can be produced using the objects in the package to represent the sequence of target distributions that emerge from the CD-SSM. Then, for each of the possible FK-models, we run the particle filter multiple times. We use `particles_cdssm.core.multiCDSSM_SMC` to run particle filters in parallel. We store estimators of $\log(p(y_{0:t}))$ and $E[X_{t,d}|Y_{0:t}=y_{0:t}]$ $Var[X_{t,d}|Y_{0:t}=y_{0:t}]$ for each dimension $d$, for each $t \in \{0, \dots, T\}$ for each individual particle filter run.

We also run fk models constructed using the true transition density of the signal process. We use `particles.core.multiSMC` to run these 'standard' SMC algorithms. We also run the Kalman filter on the chosen Linear CD-SSM, so that the true values are obtained.

In the current version of the tests, we only evaluate the performance of estimation of the quantity $
\log(p(y_{0:t}))$. Pilot runs show that it is challenging to distinguish performance of estimation of moments of the filtering distributions from a small number of runs.

We rank the performanace of estimation of the log-likelihood for each of the FK models by estimating the MAE of the estimator. We check that one estimator of the MAE is statistically significantly better than another, by checking the 95% confidence intervals of the MAE estimators, assuming the normality results of the CLT. We would assume that we would obtain the following results:

- The worst performing methods will be Bootstrap and variants of the bootstrap method.
- All methods based on Forward and Backward proposals should outperform the bootstrap methods.
- The best performing methods will be backward methods where the choice of proposal for the diffusion bridge, corresponds to the true diffusion bridge. In these cases, the data-augmented particle filtering approach reduces to a standard particle filtering approach without data augmentation.

## Smoothing

### Introduction 

The goal of the (offline) smoothing problem, is to approximate the distribution $X_{0:T}|Y_{0:T}=y_{0:T}$. The output of a particle filter immediately implies an approximation of the above target distribution, via genealogy tracking. However, when $T$ is large, such algorithms suffer from path degeneracy: the resampling at each timestep gradually eliminates possible particle ancestors until an estimate of $X_t|Y_{0:T}=y_{0:T}$ for $t<<T$ consists of only a single particle. 

Alternative FFBS (Forward Filtering, Backward Sampling) algorithms that are based on simulation of the smoothing skeleton, have been proposed. These algorithms resample the ancestors on the backward pass to mitgate the path degeneracy effect. There are 2 approaches: the standard $\mathcal{O}(N^2)$ approach, and an MCMC variant that introduces independent Hastings-Metropolis steps into the selection of ancestors: this approach has linear cost $\mathcal{O}(N)$.

The goal of this test is to determine whether these FFBS algorithms have been correctly. Put another way, we test whether for each of the `ReparameterisedDA` Feynman-Kac classes, the `logpt` function has been implemented correctly. We now outline the tests that we have implemented for evaluating estimation of the smoothing distribution:

### Test Outline

Again, we construct a Linear CD-SSM, using an SDE from each of the 4 main classes, so that we can use the RTS smoother to obtain the true smoothing distribution: the 4 main classes are:

- SDE
- MvEllipticSDE
- IntegratedSDE
- TwiceIntegratedSDE

In parameterising each CD-SSM, we select the model in a way that means that the smoothing distribution is materially different from the filtering distribution. For a given marginal $X_{t, d} | Y_{1:T}$ of the joint smoothing distribution, we say that the smoothing distribution is materially diffrerent from the filtering distribution, if the filtering mean is at least $k$ times the standard deviation of the smoothing distribution away from the smoothing mean.

We require that in our choice of CD-SSM, some of the marginals, ideally for $t << T$ are materially different from the smoothing distribution. This is necessary, as it is difficult to determine that the smoothing algorithms are target the smoothing distribution as opposed to the filtering distribution, if there are no materially different marginals.

Having selected the CD-SSMs that we will use for the tests, to determine whether the smoothing algorithms are implemented correctly, we generate all possible `ReparameterisedDA` Feynman-Kac models for each choice of `CD-SSM`. For `SDE` and `MvEllipticSDE`, this will include `BootstrapReparameterisedDA`, the `ForwardReparametersedDA` and the `BackwardReparameterisedDA`. However, for the `IntegratedSDE` and `TwiceIntegratedSDE` classes, this will just be `BackwardReparameterisedDA`.

For each of the generated Feynman-Kac models, we test that the FFBS smoothing algorithm recovers the true smoothing distribution, by running the $\mathcal{O}(N)$ MCMC variant of the algorithm once, using a reasonably large number of particles. We store the estimators of the first $E[X_{t,d}|Y_{1:T}]$ and second $E[X^2_{t, d}|Y_{1:T}]$ moments for each of the smoothing marginals. We then say that for a given Feynman-Kac model, that the algorithm is running correctly, if for each of the materially different smoothing marginals, that the estimator of the smoothing mean is closer to the true smoothing mean, than it is to the true filtering mean.

The stringency of the test can be increased by decreasing the value of $k$, which will make a greater number of marginals of the joint smoothing distribution be considered as 'materially different'. 

## Smoothing MCMC

Instead of using the FFBS approaches discussed in the previous section to evaluate the smoothing distribuion, one can instead use Particle Markov Chain Monte Carlo methods (PMCMC). In particular, the PIMH, the iCSMC and iCSMC-BS Markov kernels are invariant with respect to the smoothing distribution. We use the concept of 'invariant distributions' from the previous section to come with tests that check that these PMCMC algorithms are implemented correctly: