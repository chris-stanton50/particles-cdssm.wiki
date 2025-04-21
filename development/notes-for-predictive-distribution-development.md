# Predictive Distribution Development ($X_{t+1} | Y_{1:t}$/$Y_{t+1} | Y_{1:t}$)

Assume that we are fitting a State Space model to the data, and the goal is prediction: it is possible to obtain empirical estimators of the 1-step ahead predictive distribution of the latent signal $X_{t+1} | Y_{1:t}=y_{1:t}$ and of the one step ahead predictive distribution of the next observation $Y_{t+1} | Y_{1:t}=y_{1:t}$ for each $t \leq T$, from the output of the particle filter. In the 1-step ahead case, this is possible with minimal addition simulation/weight evaluation. However, currently there is no method within the particles package that automatically implements these approaches. The goal of this development item, is to implement functions that automate the process of evaluating the 1-step ahead predictive distribution of both the latent signal and the next observation.

**Remark:** It is possible to obtain estimates for the more general K-step ahead case for $K>1$, however, this approach is more computationally costly, and in practical use cases, it is generally less useful than the standard 1-step ahead prediction.

There are examples in practical problems where the predictive distribution of the latent signal is of interest, and examples where the predictive distribution of the observations are of interest. For example: in target tracking applications, the latent signal is the position/velocity/acceleration of the particle and the observations are noisy measure measurements of distance/angular momentum/bearing etc. In this example, clearly the predictive distribution of the latent signal is of greater interest. However, in stochastic volatility models, the latent signal is the volatility process, and the observations are the returns. In these models, the latent volatility is just used to define a model that is more representative of the returns process. Therefore, 

We stick with the notation of the book of Chopin for this exposition:

## The predictive distribution of the latent signal: $X_{t}, X_{t+1} | Y_{1:t}$

### Methodology:

Assume that we have constructed a Feynman-Kac formalism of a state space model in the usual way: the predictive distribution of $X_{t}, X_{t+1} | Y_{1:t}$ is given by:

$$\mathbb{Q}_t[dx_t] \otimes P_{t+1}[x_{t}, dx_{t+1}] = \frac{dP_{t+1}[x_{t}, \cdot]}{dM_{t+1}[x_{t}, \cdot]}(x_{t+1})\mathbb{Q}_t[dx_t] \otimes M_{t+1}[x_{t}, dx_{t+1}]$$

The particle filtering algorithm will produce an estimate of the measure $\mathbb{Q}_t[dx_t] \otimes M_{t+1}[x_{t}, dx_{t+1}]$. The relationship defined in the equation above shows how this distribution and the predictive distribution of the SSM are related. We can use this relation to construct particle estimates of the predictive distribution, from the particle filter output. Notably, in the special case of the bootstrap filter, we have that $M_{t+1}[x_{t}, dx_{t+1}] \equiv P_{t+1}[x_{t}, dx_{t+1}]$. In this case, the Radon-Nikodym derivative appearing in the above expression is equal to 1, and we already have an estimate of the predictive distribution, without having to make any alteration to the particle filter output. For other cases (e.g a Guided formalism) we will need to pass through a weight that is given by the Radon-Nikodyn derivatives within the expression above.

### Implementation

The SMC class in the particles package works in the following way: 

1. Initialise the `SMC` object. We set `smc.A`, `smc.X`, `smc.Xp` to `None`, and we set `smc.rs_flag` to False. We set `smc.wgts` to an empty `rs.Weights` object.
2. One the first iteration, we generate particles stored in `smc.X`. We then reweight the particles by generating weights through evaluating `logG` for each particle `X`.
3. We then compute the summaries, then update the ParticleHistory and then collect using the collectors.

We are at time $t$, we have self.Xp, self.X and self.W and self.rs_flag. We will do the following:

If we have a bootstrap Feynman-Kac:
    - If self.rs_flag = True, then we resampled at the previous time step. Thus, in this case, we should have equal weights on our particles.
    - Otherwise, we can take the weights from the previous time step. These will be available from the `ParticlesHistory`.
        - If we don't have a particles history, we could 'back out' self.logG(self.t, self.Xp, self.X) from self.wgts.lw

If we have a general Feynman-Kac:
    - If self.rs_flag = False, 

- Build a collector that stores the weighted mean and covariance of the predictive distribution $X_{t+1}|Y_{1:t}=y_{1:t}$. If $X_{t+1}|Y_{1:t}=y_{1:t}$, then

## The predictive distribution of the next observation: $Y_{t+1} | Y_{1:t}=y_{1:t}$

### Methodology

### Implementation