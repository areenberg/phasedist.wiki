PhaseDist contains the following main classes, which are all available upon import of PhaseDist. The main classes fit and evaluate phase-type distributions, and cover most work with PhaseDist.

The individual steps that the main classes are assembled from, such as the E-step and the M-step of the EM algorithm, are documented separately under [building blocks](3 Building-blocks).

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

### `getexitprob`

Returns the exit-phase probabilities. The i'th element is the probability that the process is absorbed from phase i. The elements sum to one.

```python
getexitprob() -> np.array
```
No arguments needed.

### `getexitprobmatrix`

Returns the matrix of exit-phase probabilities conditional on the starting phase. Element i,j is the probability that the process is absorbed from phase j given that it starts in phase i. Each row sums to one.

```python
getexitprobmatrix() -> np.array
```
No arguments needed.

### `getphasetime`

Returns the expected time spent in each phase. The i'th element is the expected time the process spends in phase i before absorption, measured in steps if the distribution is discrete. The elements sum to the mean of the distribution.

```python
getphasetime() -> np.array
```
No arguments needed.

### `getphasetimematrix`

Returns the matrix of expected phase times conditional on the starting phase, also known as the Green matrix. Element i,j is the expected time the process spends in phase j given that it starts in phase i, which in the discrete case is also the expected number of visits to phase j. Each row sums to the expected time until absorption from the phase starting the row.

```python
getphasetimematrix() -> np.array
```
No arguments needed.

### `getembeddedchain`

Returns the parameters of the embedded Markov chain of a continuous PH distribution, as the tuple (initial distribution, phase-type generator, exit-rate vector). Returns `None` if the distribution is discrete, which has no embedded chain, or if a phase has no rate out of it.

```python
getembeddedchain() -> tuple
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
getrandom(size: int = 1, method: str = "direct") -> int | float
```

* `size (int, default=1)`: The sample size.
* `method (str, default="direct")`: The sampling method. Simulating every transition of the underlying Markov process (`"direct"`), or inverting the quantile function (`"quantile"`). Only `"direct"` is available for a discrete PH distribution.

### `countParameters`

Counts the number of independent model parameters. A phase contributes one parameter for every transition it can make, counting the transition to absorption, minus one because the transitions of a phase are constrained to each other. The initial distribution contributes one parameter for every phase the process can start in, minus one for the same reason.

```python
countParameters() -> int
```
No arguments needed.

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

This class provides an interface for estimating the parameters of continuous or discrete PH distributions using Expectation-Maximization (EM) algorithms. The `fit` class employs the EM algorithm from Bladt and Nielsen, p. 675 (2017) when the PH distribution is discrete, and the EM algorithm from Bladt and Nielsen, p. 678 (2017) when the PH distribution is continuous. Convergence is assessed by Aitken acceleration, see McLachlan and Krishnan (2008), Section 4.9. Users may specify initial parameters, employ random initialization, and impose special case distributions (e.g. Coxian).

The fitted distribution can be returned as a `dist` object that supports evaluation of densities, CDFs, quantiles, and random sampling (see the documentation on the `dist` class above).

Note: The constructor of the `fit` class invokes the EM algorithm when the object is created. Input validation is performed automatically. If validation fails, the program terminates.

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
        itermax: int = 100000,
        fixediter: int = None,
        verbose: bool = False,
        censoring: np.array = None,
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

* `itermax (int, default=100000)`: Maximum number of iterations. A warning is issued if the algorithm stops here rather than converging.

* `fixediter (int, optional)`: Run the EM algorithm for a fixed number of iterations, ignoring `tolerance` and `itermax`. Useful for inspecting the fit at a given stage of the algorithm.

* `verbose (bool, default=False)`: If True, prints progress output during fitting.

* `censoring (np.array, optional)`: An array of dimension (number of observations x 2) marking how each observation is censored. A row of `[nan,nan]` is an uncensored observation, `[nan,t]` is right-censored at t, `[s,nan]` is left-censored at s, and `[s,t]` is interval-censored between s and t. The value held in `obs` is ignored for a censored observation.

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

If any observation is censored, the empirical CDF is left out, the values held in `obs` being placeholders rather than data. Only the fitted CDF is then drawn, over the range spanned by the uncensored observations and the censoring limits, and a warning says so.

```python
    plot(
        confint: bool = False,
        confidence: float = 0.95,
        xlabel: str = "x",
        ylabel: str = "CDF",
        title: str = "Empirical and Fitted CDFs",
        labelfitted: str = "Fitted CDF",
        labelempirical: str = "Empirical CDF",
        filename: str = "CDFcheck.png"
    ) -> None
```

* `confint (bool, default=False)`: If `True`, includes confidence intervals for the empirical CDF. The confidence intervals are computed using the Clopper-Pearson method.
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

The target distribution is discretised onto a grid, and the expectation step is evaluated in closed form by the block identity of Van Loan (1978). Convergence is assessed by Aitken acceleration, see McLachlan and Krishnan (2008), Section 4.9, and the algorithm itself is accelerated by SQUAREM, see Varadhan and Roland (2008).

```python
    fitcph2dist(
        nphases: int = 2,
        dtype: str = "general",
        initdist: np.array = None,
        initphgen: np.array = None,
        initexitrates: np.array = None,
        randominit: bool = True,
        seed: int = None,
        tolerance: float = 1e-5,
        truncation: float = 0.99,
        steps: int = 50,
        itermax: int = 100000,
        accelerate: bool = True,
        restarts: int = 3,
        verbose: bool = False,
    )
```

* `nphases (int)`: Number of phases.

* `dtype (str)`: Type of the fitted PH distribution (not the target distribution). Available types: General (`"general"`), Generalized Erlang (`"generlang"`), Hyperexponential (`"hyperexp"`), Coxian (`"coxian"`), Generalized Coxian (`"gencoxian"`), Custom structure (`"custom"`). The custom structure is specificed by using the `initdist`, `initphgen`, and `initexitrates` arguments. Specify the custom structure by setting non-zero elements to `1`, and elements that should remain zero to `0`. Random starting values will be generated for the custom structure by setting the argument `randominit=True`. If `randominit=False`, the values provided by the `initdist`, `initphgen`, and `initexitrates` arguments need to be feasible.
            
* `initdist (np.array)`: Initial distribution vector.

* `initphgen (np.array)`: Initial PH generator matrix.

* `initexitrates (np.array)`: Initial exit rate vector.

* `randominit (bool)`: If `True`, will randomly initialize parameters. If `False`, the program will use the initial parameters provided by the `initdist`, `initphgen`, and `initexitrates` arguments, in which case, the provided parameters need to be feasible.

* `seed (int)`: Random seed.

* `tolerance (float, default=1e-5)`: Convergence tolerance. The algorithm stops when the Aitken-accelerated estimate of the remaining gain in log-likelihood falls below the tolerance.

* `truncation (float)`: Truncation level. The target distribution is discretised over the interval holding this share of its probability mass.

* `steps (int)`: Number of cells the truncated target is discretised into.

* `itermax (int, default=100000)`: Maximum number of iterations. A warning is issued if the algorithm stops here rather than converging.

* `accelerate (bool, default=True)`: Whether to accelerate the EM algorithm by SQUAREM. The accelerated algorithm reaches the same optimum in fewer iterations, and falls back to a plain EM step whenever an accelerated step would not improve the log-likelihood.

* `restarts (int, default=3)`: Number of random starting points to screen before the best of them is fitted properly. The EM algorithm converges to a local optimum, so screening several starts makes a poor one less costly. Ignored when a starting point is supplied, i.e. when `randominit=False`.

* `verbose (bool)`: If True, prints progress output during fitting.

## Methods

### `lognorm`

Sets target distribution to a log-normal distribution.

```python
lognorm(mu: float = None, sigma: float = None, mean: float = None, var: float = None) -> None
```

* `mu (float)`: Mean of the underlying normal distribution.
* `sigma (float)`: Standard deviation of the underlying normal distribution.
* `mean (float)`: Mean of the log-normal distribution.
* `var (float)`: Variance of the log-normal distribution.

### `norm`

Sets target distribution to a truncated normal distribution.

```python
norm(mu: float = None, sigma: float = None) -> None
```

* `mu (float)`: Mean of the normal distribution.
* `sigma (float)`: Standard deviation of the normal distribution.

### `gamma`

Sets target distribution to a gamma distribution.

```python
gamma(shape: float = None, scale: float = None, rate: float = None) -> None
```

* `shape (float)`: Shape parameter.
* `scale (float)`: Scale parameter.
* `rate (float)`: Rate parameter.

### `chisq`

Sets target distribution to a chi-squared distribution.

```python
chisq(df: int = None) -> None
```

* `df (int)`: Degrees of freedom.

### `weibull`

Sets target distribution to the Weibull distribution.

```python
weibull(shape: float = None, scale: float = None) -> None
```

* `shape (float)`: Shape parameter.
* `scale (float)`: Scale parameter.

### `phasedist`

Sets target distribution to another phase-type distribution.

```python
phasedist(initdist: np.array, phgen: np.array) -> None
```

* `initdist (np.array)`: Initial distribution vector.
* `phgen (np.array)`: PH generator matrix.

### `percentiles`

Uses (empirical) cumulative probabilities as the target distribution.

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

McLachlan, G. J., & Krishnan, T. (2008). The EM Algorithm and Extensions (2nd ed.). Wiley. https://doi.org/10.1002/9780470191613

Van Loan, C. (1978). Computing integrals involving the matrix exponential. IEEE Transactions on Automatic Control, 23(3), 395-404. https://doi.org/10.1109/TAC.1978.1101743

Varadhan, R., & Roland, C. (2008). Simple and Globally Convergent Methods for Accelerating the Convergence of Any EM Algorithm. Scandinavian Journal of Statistics, 35(2), 335-353. https://doi.org/10.1111/j.1467-9469.2007.00585.x