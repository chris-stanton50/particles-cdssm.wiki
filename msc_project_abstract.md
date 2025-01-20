## MSc Project Abstract

- **Title**: Online Asset Pricing, Risk Management and Portfolio Optimisation: A Bayesian forecasting approach via Sequential Monte Carlo (up to 3 students)
- **Supervisor**: Prof. Alexandros Beskos 
- **Suitability**: MSc Statistics, MSc Data Science 

### Description

The Bayesian approach to statistical learning holds great appeal in financial applications, due to the importance of probabiilistic forecasting (i.e with uncertainty quantification) for asset pricing, risk management and portfolio construction. The uptake of this approach in this area has been hindered by issues associated with the methods: typically Markov Chain Monte Carlo (MCMC) or Sequential Monte Carlo (SMC) - for conducting inference on the financial models: namely:

1. Computational cost and scalability in the length of the time series $T$ and higher dimensions $D$ (in this context, $T$ is the number of trading days under consideration and $D$ is the number of assets being modelled)
2. Understanding of advanced MCMC/SMC methodolgy

Issue (1.) has been tackled by the recent methodological developments in the reference below, enabling the use of SMC methods that improved scalability properties in both $T$ and $D$.

Issue (2) has been tackled through the recent development of a Python package: `particles_cdssm` which give non MCMC/SMC experts access to the powerful inference methodology.   

The project will involve the use of these methods, using the recently developed software to evaluate the performance of the Bayesian approach 

The project will be of interest to a student wishing to 



### Prerequisites

- **Essential**: Python: The package `particles_cdssm` that we will be 
- **Desireable**: Working knowledge of Git/Github for effective collaboration. 


