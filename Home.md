# STEPPS-Prediction Wiki

This repository contains the needed to run the stepps-prediction model, a Bayesian hierarchical spatio-temporal model used to predict past vegetation composition from fossil pollen records. Parameters are estimates using the No-U-Turn sampler as implement in Stan, however due to the cumbersome nature of auto-differentiation for complex models such as this one, we manually hard coded our gradient to be more efficient. This also allows us to use openMP to parallelize over for loops.

Note that the model input files (`r/dump`) and (`output`) are larger than `github` can handle and are therefore version controlled using `git-fat`. This means that if you clone the repo, the nodes will be created but the files will not be downloaded (unless you email me for access to the server that stores the `fat` files and then do a `git fat pull`). You don't need them though, you can just make them yourself.

Here, I describe how to create input files, run the code, and process the output. 

