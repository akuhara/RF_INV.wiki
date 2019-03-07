# Reversible-Jump Markov-Chain Monte Carlo

At each iteration, one type of proposal is selected in the list below.
* Brith proposal: add a layer interface
* Death proposal: delete a layer interface
* Move proposal: Move a layer interface
* Perturbation proposal (Vs): Perturb Vs perturbation
* Perturbation proposal (Vp): Perturb Vp perturbation (optional)
* Perturbation proposal (sigma): Perturb data noise standard deviation
Each of these proposal type are selected with a certain propability given in the [input parameter file](). 