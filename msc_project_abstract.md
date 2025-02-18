## MSc Project Abstract

- **Title**: Online Asset Pricing, Risk Management and Portfolio Optimisation: A Bayesian forecasting approach via Sequential Monte Carlo
- **Supervisor**: Prof. Alexandros Beskos 
- **Suitability**: MSc Statistics, MSc Data Science 

### Description

The Bayesian approach to statistical learning holds great appeal in financial applications, due to the importance of probabiilistic forecasting (i.e with uncertainty quantification) for asset pricing, risk management and portfolio construction. The uptake of this approach in this area has been hindered by issues associated with the methods: typically Markov Chain Monte Carlo (MCMC) or Sequential Monte Carlo (SMC) - for conducting inference on the financial models: namely:

1. Computational cost and scalability in the length of the time series $T$ and higher dimensions $D$ (in this context, $T$ is the number of trading days under consideration and $D$ is the number of assets being modelled)
2. Understanding of advanced MCMC/SMC methodolgy

Issue (1.) has been tackled by the recent methodological developments in the reference below (B.), enabling the use of SMC methods that improved scalability properties in both $T$ and $D$.

Issue (2.) has been tackled through the recent development of a Python package: `particles_cdssm` which gives non MCMC/SMC experts access to the powerful inference methodology.

The project will involve the use of the recently developed software (2.) to apply these methods to probabilistic forecasting, asset pricing and portfolio construction and could explore different asset classes: (e.g equities, FX rates, crypto etc). The project will involve an industry collaboration, and would be of interest to a student looking to pursue a career in quantitiative finance, or to pursue research in this area. If there is high demand for this project, there is a possiblility of taking on more than one student, where each student focuses on a different application (e.g one works on Portfolio Optimisation, another works on Asset Pricing).

### Prerequisites

- **Essential**: Profiency in Python: The package used for the project is in Python, so a reasonable command of the language is essential.
- **Desireable**: Working knowledge of Git/Github for effective code collaboration, demonstrable interest in financial forecasting.  

Useful (elective) modules for this project would include e.g STAT-0010, STAT-0013/STAT-0018, STAT-0031, STAT-0044. 

**Please send an up to date CV to christopher.stanton.20@ucl.ac.uk, with CC to a.beskos@ucl.ac.uk if you submit this project as one of your preferences.**

### References

- A. [An Introduction to Sequential Monte Carlo](https://link.springer.com/book/10.1007/978-3-030-47845-2)
- B. [Particle based inference for Continuous-Discrete State Space Models](https://arxiv.org/abs/2407.15666v1#)
 