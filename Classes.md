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

### `getinitdist`

Returns the initial distribution.

```python
getinitdist() -> np.array
```
No arguments needed.

### `getphasegen`

Returns the phase-type generator.

```python
getphasegen() -> np.array
```
No arguments needed.

### `getexitrates`

Returns the exit rate vector.

```python
getexitrates() -> np.array
```
No arguments needed.

### `getmean`

Returns the mean.

```python
getmean() -> float
```
No arguments needed.

### `getvar`

Returns the variance.

```python
getvar() -> float
```
No arguments needed.

### `getdensity`

Returns the distribution's density.

```python
getdensity(x: float) -> float
```

* `x (float)`: The distribution's density will be computed at a value of x.

### `getcumprob`

Returns the cumulated probability, P(X<=x).

```python
getcumprob(x: float) -> float
```

* `x (float)`: The cumulated probability will be computed for the interval between 0 and x, i.e. P(X<=x).

### `getquantile`

Returns the x ensuring P(X<=x)=p, i.e. the quantile function of the PH distribution. The value of x is derived numerically, using the Newton-Raphson method, if the PH distribution is continuous.

```python
getquantile(p: float, tolerance: float = 1e-9) -> int | float
```

* `p (float)`: The cumulated probability.
* `tolerance (float, default=1e-9)`: Tolerance for the Newton-Raphson method.

### `getrandom`

Samples a pseudo-random number from the PH distribution.

```python
getrandom(size: int = 1) -> int | float
```

* `size (int, default=1)`: The sample size.

### `plot`

Plots the density or cumulated distribution function.

```python
plot(type: str = "pdf") -> None
```

* `type (str, default="pdf")`: The plotted function. Available types: PDF (`"pdf"`) and CDF (`"cdf"`).

## Examples

```python
#define parameters
initdist = np.array([1.0,0.0])
phgen = np.array([[-2.0,0.0],[0.0,-2.0]])

#create distribution object
d = dist(initdist=initdist,phgen=phgen)

#compute the mean
print(d.getmean())
```

# `fit`

Fit continuous or discrete-time phase-type (PH) distributions to observed data.

This class provides an interface for estimating the parameters of continuous (CPH) or discrete (DPH) phase-type distributions using the Expectation-Maximization (EM) algorithm. Users may specify initial parameters, impose specific structural constraints (e.g., Coxian, hyper-exponential), and employ random initialization.

The fitted distribution can be returned as a `dist` object that supports evaluation of densities, CDFs, quantiles, and random sampling (see the documentation of the `dist` class above).

Note: Input validation is performed automatically. If validation fails, the program execution terminates.

```python
    fit(
        obs: np.array = None,
        nphases: int = 2,
        dtype: str = "general",
        discrete: bool = False,
        initdist: np.array = None,
        initphgen: np.array = None,
        initexitrates: np.array = None,
        randominit: bool = True,
        seed: int = None,
        tolerance: float = 1e-6,
        itermax: int = 1000000,
        verbose: bool = False,
    )
```

* `obs (np.array)`: Array containing the observed data.

* `nphases (int, default=2)`: Number of phases in the PH distribution.

* `dtype (str, default="general")`: Distribution type. Available types: General (`"general"`), Generalized Erlang (`"generlang"`), Hyperexponential (`"hyperexp"`), Coxian (`"coxian"`), Generalized Coxian (`"gencoxian"`), Custom structure (`"custom"`). The custom structure is specificed by using the `initdist`, `initphgen`, and `initexitrates` arguments. Specify the custom structure by setting non-zero elements to `1`, and elements that should remain zero to `0`. Random starting values will be generated for the custom structure by setting the argument `randominit=True`. If `randominit=False`, the values provided by the `initdist`, `initphgen`, and `initexitrates` arguments need to be feasible.

* `discrete (bool, default=False)`: Whether a discrete PH distribution should be fitted.

* `initdist (np.array, optional)`: Initial distribution vector for custom structure or initialization.

* `initphgen (np.array, optional)`: Initial phase-type generator matrix for custom structure or initialization.

* `initexitrates (np.array, optional)`: Initial exit rate vector for custom structure or initialization.

* `randominit (bool, default=True)`: Whether to use random initialization instead of provided initial parameters. If `False`, the program will use the initial parameters provided by the `initdist`, `initphgen`, and `initexitrates` arguments, in which case, the provided parameters need to be feasible.  

* `seed (int, optional)`: Random seed.

* `tolerance (float, default=1e-6)`: Convergence tolerance for the EM algorithm. Evaluates convergence based on the log-likelihood.

* `itermax (int, default=1000000)`: Maximum number of iterations. Note that the algorithm can run a pre-specified fixed number of iterations by setting `tolerance=0` and `itermax` equal to the target number of iterations.

* `verbose (bool, default=False)`: If True, prints progress output during fitting.

## Methods

More information coming soon.

## Examples

More information coming soon.

# `fitcph2dist`

Approximate a non-PH distribution (with a continuous density) using a continuous PH distibution and the EM algorithm described in Bladt and Nielsen, p. 681 (2017).

```python
    fitcph2dist(
        nphases: int = 2,
        dtype: str = "general",
        initdist: np.array = None,
        initphgen: np.array = None,
        initexitrates: np.array = None,
        randominit: bool = True,
        seed: int = None,
        tolerance: float = 1e-3,
        truncation: float = 0.99,
        steps: int = 50,
        itermax: int = 1000000000,
        verbose: bool = False,
    )
```

* `nphases (int)`: Number of phases.

* `dtype (str)`: Type of the fitted PH distribution (not the approximated distribution). Available types: General (`"general"`), Generalized Erlang (`"generlang"`), Hyperexponential (`"hyperexp"`), Coxian (`"coxian"`), Generalized Coxian (`"gencoxian"`), Custom structure (`"custom"`). The custom structure is specificed by using the `initdist`, `initphgen`, and `initexitrates` arguments. Specify the custom structure by setting non-zero elements to `1`, and elements that should remain zero to `0`. Random starting values will be generated for the custom structure by setting the argument `randominit=True`. If `randominit=False`, the values provided by the `initdist`, `initphgen`, and `initexitrates` arguments need to be feasible.
            
* `initdist (np.array)`: Initial distribution vector.

* `initphgen (np.array)`: Initial PH generator matrix.

* `initexitrates (np.array)`: Initial exit rate vector.

* `randominit (bool)`: If `True`, will randomly initialize parameters. If `False`, the program will use the initial parameters provided by the `initdist`, `initphgen`, and `initexitrates` arguments, in which case, the provided parameters need to be feasible.

* `seed (int)`: Random seed.

* `tolerance (float)`: Convergence tolerance.

* `truncation (float)`: Truncation level.

* `steps (int)`: Number of integration steps.

* `itermax (int)`: Maximum number of iterations.

* `verbose (bool)`: If True, prints progress output during fitting.

## Methods

More information coming soon.

## Examples

More information coming soon.
