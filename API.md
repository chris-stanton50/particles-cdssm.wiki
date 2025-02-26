# API

This document contains a high level reference to all of the algorithms/methods implemented within this package.

# Algorithms for v0.1

## Online Filtering ($X_t | Y_{1:t}=y_{1:t}$)

### Standard SSMs

- Particle Filters (`particles_cdssm.FeynmanKac.SMC`) (new version with `genealogy tracking` included in the `ParticleHistory` object)

### CD-SSMs

- Particle Filters (`particles_cdssm.FeynmanKac.CDSSM_SMC`)
    - Bootstrap Particle Filter 
        - (`particles_cdssm.FeynmanKac.BootstrapDA`)
        - (`particles_cdssm.FeynmanKac.BootstrapReparameterisedDA`)
    - Guided Particle Filter (Forward Proposals)
        - (`particles_cdssm.FeynmanKac.ForwardGuidedDA`)
        - (`particles_cdssm.FeynmanKac.ForwardReparameterisedDA`)
    - Guided Particle Filter (Backward Proposals)
        - (`particles_cdssm.FeynmanKac.BackwardGuidedDA`)
        - (`particles_cdssm.FeynmanKac.BackwardReparameterisedDA`)

## Offline Smoothing ($X_{1:t} | Y_{1:t}=y_{1:t}$)

### Standard SSMs

- Particle-based smoothers 
    - Genealogy Tracking (`particles_cdssm.smoothing.backward_sampling_genealogy`)

### CD-SSMs

- Particle-based smoothers 
    - Genealogy Tracking (`particles_cdssm.smoothing.CDSSM_ParticleHistory.backward_sampling_genealogy`)
    - FFBS (`particles_cdssm.smoothing.CDSSM_ParticleHistory.backward_sampling_ON2`)
    - FFBS-MCMC (`particles_cdssm.smoothing.CDSSM_ParticleHistory.backward_sampling_mcmc`)
- Particle MCMC-based smoothers
    - PIMH (`particles_cdssm.mcmc.CDSSM_PIMH`)
    - iCMSC (`particles_cdssm.mcmc.CDSSM_ICSMC`)

## Joint Offline Smoothing ($X_{1:t}, \theta | Y_{1:t}=y_{1:t}$)

- Particle MCMC
    - Particle Marginal Metropolis Hastings (PMMH) (`particles_cdssm.mcmc.CDSSM_PMMH`)
    - Particle Gibbs (PG) (`particles_cdssm.mcmc.CDSSM_ParticleGibbs`) (`backward_step = False`)
    - Particle Gibbs with Backward Step (PGBS) (`particles_cdssm.mcmc.CDSSM_ParticleGibbs`)(`backward_step = True`)

# For future development

## Online Smoothing for Additive Functionals ($X_{1:t} | Y_{1:t}=y_{1:t}$)

- Forward Additive-$\mathcal{O}(N^2)$
- Forward Additive-MCMC

## Joint Online Smoothing ($X_{1:t}, \theta | Y_{1:t}=y_{1:t}$)

- $SMC^2$


Containers for `SMC`, `fk` and `MCMC`

We want to make the following changes:

1. Be able to define an initial distribution over the first state
2. A variable observation time schedule, as opposed to assuming equidistant points.
3. Different choices for the number of imputed points, depending on the distance between the observations.

Issue: 

If we attempt to do 2. above, then the `dtype` of the structured array that represents the paths at different times will be different. For the `SMC` algorithms and the `ParticleHistory` objects, this is not a problem, because the outputs are stored as lists of numpy arrays. 

However, this would be an issue for the the `MCMC` algorithms, as they generate a container of size (niter, T), that uses the same `dtype` to store all of the latent states.

Solution:

Implement the connection between `numerical_schemes.py`, `continuous_discrete_ssms.py`, `feynman_kac.py` and the end `particle_history.py` by using a flexible latent state representation. When you get to the MCMC algorithms, you will have to put some work into coming up with a new state container for the latent x process.

Implement 1. and 2., as 1. is important for testing the smoothing. 2. is important for showing the generality of the approaches over a discrete-discrete framework. 3. has less impact.

To save time, you could implement the MCMC in just the equidistant points case and save the non-equidistant point case for future development.

To do tomorrow: 

- Debug the `multiCDSSM_SMC` and the `modif_smoothing_worker` functions.
- Go through your files and ensure that imports are going to the correct place, since you have moved everything to `core.py`
- Go into the `parallel_filt_smth.py` file, and debug with the script with the updates you have made.
- Write some code that you could run on the cluster that conducts comprehensive tests. Look into Github actions.