PhaseDist contains the following public classes which are available upon invokation of `import phasedist` in Python.

# `dist`

Phase-type distribution class that creates a discrete or continuous phase-type (PH) distribution object based on a provided initial distribution vector and phase-type generator matrix. The object supports evaluation of density, cumulative distribution, quantiles, and random sampling.

Note: Input validation is performed automatically. If validation fails, the program execution terminates.

```python
    dist(
        discrete: bool = False,
        initdist: np.array = None,
        phgen: np.array = None,
        seed: int = None,
    )
```

* `discrete (bool, default=False)`: If `True`, the distribution is treated as a discrete phase-type (DPH) distribution. If `False`, it is treated as a continuous phase-type (CPH) distribution.

* `initdist (np.array)`: The initial distribution vector (row vector). Must have length equal to the number of phases.

* `phgen (np.array)`: The PH generator matrix. For CPH this must be a sub-intensity matrix; for DPH, a sub-transition matrix. Its dimension defines the number of phases.

* `seed (int)`: Random seed used for reproducible sampling.

## Methods

[More information goes here]




# `fit`

Fit continuous or discrete-time phase-type (PH) distributions to observed data.

This class provides an interface for estimating the parameters of continuous (CPH) or discrete (DPH) phase-type distributions using the Expectation-Maximization (EM) algorithm. Users may specify initial parameters, impose specific structural constraints (e.g., Coxian, hyper-exponential), and employ random initialization.

The fitted distribution can be returned as a `dist` object that supports evaluation of densities, CDFs, quantiles, and random sampling (see the documentation of the `dist` class above).

## Methods

[More information goes here]


# `fitcph2dist`

Fit a continuous phase-type distribution to a distribution with a continuous density using and EM algorithm.

## Methods

[More information goes here]
