PhaseDist contains the following public classes which are all available upon import of PhaseDist.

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
plot(type: str = "pdf",filename: str = "dist.png") -> None
```

* `type (str, default="pdf")`: The plotted function. Available types: PDF (`"pdf"`) and CDF (`"cdf"`).
* `filename (str, default="dist.png")`: Filename of the saved graph.

## Example

```python
#Define parameters
initdist = np.array([1.0,0.0])
phgen = np.array([[-2.0,0.0],[0.0,-2.0]])

#Create distribution object
d = dist(initdist=initdist,phgen=phgen)

#Compute the mean
print(d.getmean())
```

# `fit`

Fit continuous or discrete-time phase-type (PH) distributions to observed data.

This class provides an interface for estimating the parameters of continuous or discrete PH distributions using Expectation-Maximization (EM) algorithms. The `fit` class employs the EM algorithm from Bladt and Nielsen, p. 675 (2017) when the PH distribution is discrete, and the EM algorithm from Bladt and Nielsen, p. 678 (2017) when the PH distribution is continuous. Users may specify initial parameters, impose specific structural constraints (e.g., Coxian, hyper-exponential), and employ random initialization.

The fitted distribution can be returned as a `dist` object that supports evaluation of densities, CDFs, quantiles, and random sampling (see the documentation on the `dist` class above).

Note: The constructor of the `fit` class invokes the EM algorithm when the object is created. Input validation is performed automatically. If validation fails, the program execution terminates.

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
getquantile(p: float, tolerance: float = 1e-6) -> int | float
```

* `p (float)`: The cumulated probability.
* `tolerance (float, default=1e-6)`: Tolerance for the Newton-Raphson method.

### `getloglik`

Returns the log-likelihood of the fitted PH model.

```python
getloglik() -> float
```

No arguments needed.

### `getaic`

Computes Akaike's Information Criterion (AIC).

```python
getaic() -> float
```

No arguments needed.

### `getbic`

Computes the Bayesian Information Criterion (BIC).

```python
getbic() -> float
```

No arguments needed.

### `getdist`

Returns the fitted PH distribution as a `dist` object. See the documentation of the `dist` class above.

```python
getdist() -> dist
```

No arguments needed.

### `plot`

Compares the empirical and fitted cumulative distribution functions in a graph.

```python
    plot(
        confint: bool = True,
        confidence: float = 0.95,
        xlabel: str = "x",
        ylabel: str = "CDF",
        title: str = "Empirical and Fitted CDFs",
        labelfitted: str = "Fitted CDF",
        labelempirical: str = "Empirical CDF",
        filename: str = "CDFcheck.png"
    ) -> None
```

* `confint (bool, default=True)`: If `True`, includes confidence intervals for the empirical CDF. The confidence intervals are computed using the Wilson Score interval method.
* `confidence (float, default=0.95)`: Confidence level for the intervals.
* `xlabel (str, default="x")`: Label for the x-axis.
* `ylabel (str, default="CDF")`: Label for the y-axis.
* `title (str, default="Empirical and Fitted CDFs")`: Plot title.
* `labelfitted (str, default="Fitted CDF")`: Legend label for the fitted CDF.
* `labelempirical (str, default="Empirical CDF")`: Legend label for the empirical CDF.
* `filename (str, default="CDFcheck.png")`: Filename of the saved graph.

## Example

```python
#Create array of observed data
obs = np.array([1.48,1.13,0.66,0.61,0.88,1.10,0.14,2.12,1.73,0.98,1.48,1.97,2.56,1.58,1.27,2.77,1.42,0.46,1.93,2.50])

#Fit a general PH distribution
fit = ph.fit(obs=obs,
             nphases=2,
             dtype="general")

#Check the fitted distribution
fit.plot()

#Store the fitted distribution in a dist object
phdist = fit.getdist()
```

# `fitcph2dist`

Approximate another distribution using a continuous PH distribution with the EM algorithm described in Bladt and Nielsen, p. 681 (2017).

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

### `lognorm`

Configures approximation to a log-normal distribution.

```python
lognorm(mu: float = None, sigma: float = None, mean: float = None, var: float = None) -> None
```

* `mu (float)`: Mean of the underlying normal distribution.
* `sigma (float)`: Standard deviation of the underlying normal distribution.
* `mean (float)`: Mean of the log-normal distribution.
* `var (float)`: Variance of the log-normal distribution.

### `norm`

Configures approximation to a truncated normal distribution.

```python
norm(mu: float = None, sigma: float = None) -> None
```

* `mu (float)`: Mean of the normal distribution.
* `sigma (float)`: Standard deviation of the normal distribution.

### `gamma`

Configures approximation to a gamma distribution.

```python
gamma(shape: float = None, scale: float = None, rate: float = None) -> None
```

* `shape (float)`: Shape parameter.
* `scale (float)`: Scale parameter.
* `rate (float)`: Rate parameter.

### `chisq`

Configures approximation to a chi-squared distribution.

```python
chisq(df: int = None) -> None
```

* `df (int)`: Degrees of freedom.

### `weibull`

Configures approximation to the Weibull distribution.

```python
weibull(shape: float = None, scale: float = None) -> None
```

* `shape (float)`: Shape parameter.
* `scale (float)`: Scale parameter.

### `phasedist`

Configures approximation to another phase-type distribution.

```python
phasedist(initdist: np.array, phgen: np.array) -> None
```

* `initdist (np.array)`: Initial distribution vector.
* `phgen (np.array)`: PH generator matrix.

### `percentiles`

Configures approximation to (empirical) cumulative probabilities.

```python
percentiles(cumprobs: np.array = None, x: np.array = None) -> None
```

* `cumprobs (np.array)`: Cumulative probabilities.
* `x (np.array)`: Corresponding values.

### `fit`

Fits the PH distribution using the EM algorithm and returns a status code of `0` if successful; otherwise returns a status code of `1`. The `fit` method uses the EM algorithm described in Bladt and Nielsen, p. 681 (2017).

```python
fit() -> int
```

No arguments needed.

### `plot`

Plots the fitted distribution and target distribution.

```python
plot(filename: str = "compare.png") -> None
```

* `filename (str, default="compare.png")`: Filename of the saved graph.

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

Returns the x ensuring P(X<=x)=p, i.e. the quantile function of the PH distribution. The value of x is derived numerically using the Newton-Raphson method.

```python
getquantile(p: float, tolerance: float = 1e-9) -> float
```

* `p (float)`: The cumulated probability.
* `tolerance (float, default=1e-9)`: Tolerance for the Newton-Raphson method.

### `getdist`

Returns the fitted PH distribution as a `dist` object. See the documentation of the `dist` class above.

```python
getdist() -> dist
```

No arguments needed.

## Example

```python
#Create setup for a Coxian distribution containing 6 phases  
fitter = fitcph2dist(nphases = 6,dtype = "coxian")

#Set the target distribution
fitter.chisq(df = 3)

#Fit the PH distribution
fitter.fit()

#Compare the fitted distribution to the target distribution
fitter.plot()

#Get the fitted distribution
dist = fitter.getdist()
```

# References

Bladt, M., & Nielsen, B. F. (2017). Matrix-Exponential Distributions in Applied Probability. Springer. https://doi.org/10.1007/978-1-4939-7049-0