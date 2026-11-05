This guide shows the key features of PhaseDist through four examples. The full documentation of the classes used here is found under [main classes](2-Main-classes).

All examples assume that PhaseDist and NumPy have been imported:

```python
import phasedist as ph
import numpy as np
```

The examples set the `seed` argument so that they reproduce exactly.

# Fitting uncensored data (`fit`)

The data used in this and the following example are the survival times, in days, of 69 patients after heart transplant surgery, reported by Miller (1976). The study ended while 24 of the patients were still alive, so their survival times are not known, only that they exceeded the time each patient had been observed for.

```python
#Days of survival after the transplant
survival = np.array([15,3,624,46,127,64,1350,280,23,10,1024,39,730,136,1775,1,836,60,
                     1536,1549,54,47,1,51,1367,1264,44,994,51,1106,897,253,147,51,875,
                     322,838,65,815,551,66,228,65,660,25,589,592,63,12,499,305,29,456,
                     439,48,297,389,50,339,68,26,30,237,161,14,167,110,13,1])

#Whether the patient died during the study, as opposed to still being alive when it ended
died = np.array([1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,1,1,0,0,1,1,1,1,0,0,1,1,1,0,1,1,1,1,
                 0,1,0,1,0,1,1,1,1,0,1,0,0,1,1,0,0,1,0,0,1,1,0,1,0,1,1,0,0,1,1,0,0,0,0])
```

This first example sets the 24 censored patients aside and fits only the 45 uncensored patients. A hyper-exponential distribution with 2 phases is used.

```python
#Keep the survival times that were observed in full
observed = survival[died == 1]

#Fit a hyper-exponential distribution with 2 phases
fit = ph.fit(obs=observed,
             nphases=2,
             dtype="hyperexp",
             seed=1)

print(fit.getmean())
#223.288889
```

Compare the fit to the data with the `plot` method, which writes the empirical and fitted CDFs to a file.

```python
fit.plot(filename="transplant.png")
```

# Fitting censored data (`fit`)

Omitting the 24 censored patients left out the information that the patient’s survival time exceeded the period over which that patient was observed. Observations of this kind are so-called *right-censored*.

In PhaseDist, censoring can be indicated with the `censoring` argument, an array with dimensions (number of observations x 2) with one row per observation. A row of `[np.nan,np.nan]` is an uncensored observation, `[np.nan,t]` is right-censored at t, `[s,np.nan]` is left-censored at s, and `[s,t]` is interval-censored between s and t. The value held in `obs` is ignored for a censored observation, so censored and uncensored observations are passed together in one array.

```python
#Mark the patients who were still alive as right-censored
censoring = np.full((survival.size,2),np.nan)
censoring[died == 0,1] = survival[died == 0]

print(np.sum(died == 0))
#24

#Fit the same distribution to all 69 observations
fitcens = ph.fit(obs=survival,
                 nphases=2,
                 dtype="hyperexp",
                 censoring=censoring,
                 seed=1)

print(fitcens.getmean())
#873.378036
```

Note that the mean survival time increases from **223 to 873 days** once the censored patients are included.


# Simulating observations

In PhaseDist, one can simulate observations from a phase-type distribution using the `dist` class.

```python
#Define the parameters
initdist = np.array([1.0,0.0,0.0])
phgen = np.array([[-3.0,3.0,0.0],
                  [0.0,-3.0,3.0],
                  [0.0,0.0,-3.0]])

#Create the distribution object
phdist = ph.dist(initdist=initdist,
                 phgen=phgen,
                 seed=42)

#Simulate 1000 observations
sample = phdist.getrandom(size=1000)
```

Note that the exit rates can be derived from the generator (`phgen`), so only `initdist` and `phgen` are needed to define the distribution.

# Approximating another distribution

The `fitcph2dist` class approximates a known distribution, rather than data, with a continuous PH distribution. The target distribution is set with one of the configuration methods, here `lognorm`, and the approximation is then computed using the method `fit`.

```python
#Set up a Coxian distribution with 6 phases
fitter = ph.fitcph2dist(nphases=6,
                        dtype="coxian",
                        seed=1)

#Set log-normal as the target distribution
fitter.lognorm(mean=2.0,var=1.0)

#Compute the approximation
fitter.fit()

print(fitter.getmean())
#2.0

print(fitter.getvar())
#0.970437
```

Compare the approximation to the target with the `plot` method, and return it as a `dist` object with `getdist`.

```python
#Compare the approximation to the target distribution
fitter.plot(filename="lognormal.png")

#Return the approximation as a dist object
approx = fitter.getdist()

print(approx.getquantile(p=0.95))
#3.86699789
```

# References

Bladt, M., & Nielsen, B. F. (2017). Matrix-Exponential Distributions in Applied Probability. Springer. https://doi.org/10.1007/978-1-4939-7049-0

Miller, R. G. (1976). Least squares regression with censored data. Biometrika, 63(3), 449-464. https://doi.org/10.1093/biomet/63.3.449
