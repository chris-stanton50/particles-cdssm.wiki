Focus now on what needs to be done to finish the paper!

## High Priority

- Finish getting your nice plot to work.

### IOU Model

- Debug and run the 'IBM' model in the filtering case.
- Check that the 'guided' and 'reparameterised' outputs are the same.

### IBM Model

- Debug and run the 'IBM' model in the filtering case.
- Check that the 'guided' and 'reparameterised' outputs are the same.

### FHN (Fitzhugh-Nagumo) Model

- Look at the paper and come up with a parameterisation
- Implement the standard and integrated forms of the Fitzhugh-Nagumo model. We can use numerical simulation to check whether the derivation is correct. 
- Implement some simulation schemes for hypoelliptic diffusions (e.g the locally Gaussian scheme).
- Come up with a Time Varying CDSSM so that you can test the smoothing in the hypoelliptic case.
- Run the inference algorithm on the FitzHugh-Nagumo model with real data, using Ito's Formula to transform into an integrated diffusion.
- In the elliptic case, run an example of a long time series with high observation noise. In this example, offline smoothing methods will perform well, and when extended to the parameter, the PGBS will outperform PG and standard PMMH.   

## Medium Priority

### Linear SDE proxies for a non-linear dynamical system

- When a system is highly non-linear, the approach of taking the 0/1st order approximation of the drift coefficient and taking the 0th order approximation of the diffusion coefficient is likely to fail. To come up with a good proposal in these cases, we propose a simulation-based approach: if our observations are in a similar position, then we can simply propagate the signal process a few times to come up with a good proposal. Think about this for the FHN model...!
- When locally linearising an SDE to find an appropriate Linear SDE, if the drift coefficient is a constant (so `db` is 0), then if one has chosen an OU proposal (forward, end_pt or aux_bridge), then the algorithm will break.
- Assuming that the compute cost remains constant, we would assume that performance would be better from linearising the drift coefficient (i.e using an OU). Thus, default behaviour in the package should be set to use a diagonal OU Linear SDE.




# Jobs for this week:

- E-mail Paola asking for a teaching statement, and saying that you have been paid. (**Monday am**)
- Look back at the results that you generated before the weekend. Attempt to run and generate some results for the hypoelliptic case to show to Alex in this meeting. Have the elliptic results to show as a backup.

## PhD stuff

- 





