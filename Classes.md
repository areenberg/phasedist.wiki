PhaseDist contains the following public classes which are available upon invokation of `import phasedist` in Python.

# Class: `dist`

Phase-type distribution class that creates a discrete or continuous phase-type (PH) distribution object based on a provided initial distribution vector and phase-type generator matrix. The object supports evaluation of density, cumulative distribution, quantiles, and random sampling.

[More information goes here]

# Class: `fit`

Fit continuous or discrete-time phase-type (PH) distributions to observed data.

This class provides an interface for estimating the parameters of continuous (CPH) or discrete (DPH) phase-type distributions using the Expectation-Maximization (EM) algorithm. Users may specify initial parameters, impose specific structural constraints (e.g., Coxian, hyper-exponential), and employ random initialization.

The fitted distribution can be returned as a `dist` object that supports evaluation of densities, CDFs, quantiles, and random sampling (see the documentation of the `dist` class above).

[More information goes here]


# Class: `fitcph2dist`

Fit a continuous phase-type distribution to a distribution with a continuous density using and EM algorithm.

[More information goes here]
