# residual-is-not-error

**PINNs vs. classical solvers on 2D incompressible Navier-Stokes: a comparison we aim to make fair.**

> Status: project getting started. No results yet.

## Motivation

*Physics-Informed Neural Networks* (PINNs) embed a partial differential equation into the loss function of a neural network. The idea is compelling, but how does it hold up against established numerical methods?

McGreivy and Hakim ([arXiv:2407.07218](https://arxiv.org/abs/2407.07218)) surveyed research applying machine learning to PDEs in fluid mechanics. Among papers claiming performance superior to a standard numerical method, **79% (60 out of 76) compared against a weak baseline**. The authors also highlight publication and result-selection biases that skew toward optimism.

In particular, they recommend:

1. comparing methods at equal accuracy or equal compute time;
2. comparing against a numerical method that is efficient for the problem at hand.

We adopt these two rules as our specification. Our goal is not to show that PINNs win, but to determine **when they are useful, at what cost, and why they fail**.

## Questions

1. On a forward problem, how does error evolve with compute time for a PINN versus a classical solver?
2. On an inverse problem (recovering viscosity and pressure from sparse, noisy velocity measurements), does a PINN provide an advantage?
3. What does a small residual guarantee about the actual error?

## Setup

We consider, on a bounded 2D domain:

$$
\partial_t u + (u \cdot \nabla)u = -\nabla p + \nu \Delta u, \qquad \nabla \cdot u = 0
$$

equipped with initial and boundary conditions.

The repository name sums up question 3: a low residual implies a low error only under stability assumptions, which we will seek to make explicit.

## Roadmap

- Heat and Burgers equations: setup, stability estimates
- Exact solutions: Taylor-Green, Kovasznay
- Lid-driven cavity
- Failure analysis: loss weighting, Fourier features, causality, optimizers
- Inverse problem

## Protocol

- Classical solver with verified order of convergence prior to any comparison
- Same hardware for compared methods (otherwise, difference documented)
- Training time included in the PINN's cost
- Multiple random seeds, reporting result spread
- Tuning effort documented for each method
- Publication of negative results
