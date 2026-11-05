This guide shows the key features of PhaseDist through six examples. The full documentation of the classes used here is found under [[main classes](https://claude.ai/chat/2-Main-classes)](2-Main-classes).

All examples assume that PhaseDist, NumPy, and pandas have been imported:

```python
import phasedist as ph
import numpy as np
import pandas as pd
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


# Fitting uncensored data (`fitreg`)

The data used in this and the following example are the times, in days, until an infection recurred at the catheter insertion point of 38 kidney patients on portable dialysis, reported by McGilchrist and Aisbett (1991). Each patient contributes two times, and the age and sex of the patient are recorded with each time. For 18 of the 76 times, the catheter was removed for other reasons before an infection occurred, so these times are not known, only that they exceeded the time the catheter had been in place.

```python
#Days until the infection recurred, two times per patient
time = np.array([8,16,23,13,22,28,447,318,30,12,24,245,7,9,511,30,53,196,15,154,7,333,141,8,96,38,
                 149,70,536,25,17,4,185,177,292,114,22,159,15,108,152,562,402,24,13,66,39,46,12,40,
                 113,201,132,156,34,30,2,25,130,26,27,58,5,43,152,30,190,5,119,8,54,16,6,78,63,8])

#Whether the infection recurred, as opposed to the catheter being removed for other reasons
infected = np.array([1,1,1,0,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,1,0,1,1,0,0,1,0,1,0,1,1,1,1,0,0,
                     1,0,1,1,1,0,1,1,1,0,1,1,0,1,1,1,1,1,1,1,1,1,1,1,0,1,1,1,1,0,1,1,0,0,0,1,1,0])

#Age of the patient
age = np.array([28,28,48,48,32,32,31,32,10,10,16,17,51,51,55,56,69,69,51,52,44,44,34,34,35,35,
                42,42,17,17,60,60,60,60,43,44,53,53,44,44,46,47,30,30,62,63,42,43,43,43,57,58,
                10,10,52,52,53,53,54,54,56,56,50,51,57,57,44,45,22,22,42,42,52,52,60,60])

#Sex of the patient, 1 for male and 2 for female
sex = np.array([1,1,2,2,1,1,2,2,1,1,2,2,1,1,2,2,2,2,1,1,2,2,2,2,2,2,2,2,2,2,1,1,2,2,2,2,2,2,
                2,2,1,1,2,2,2,2,2,2,1,1,2,2,2,2,2,2,1,1,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,2,1,1])

#Collect the data in a DataFrame, with sex as a categorical variable and male as the reference level
data = pd.DataFrame({"time": time,
                     "age": age,
                     "sex": pd.Categorical(np.where(sex == 2,"female","male"),categories=["male","female"])})
```

This first example sets the 18 censored times aside and fits only the 58 uncensored times. The regression `time ~ age + sex` is fitted using the phase-type regression model of Bladt (2022), with a Coxian distribution containing 2 phases.

```python
#Keep the times that were observed in full
observed = data[infected == 1]

#Fit a phase-type regression with a Coxian distribution containing 2 phases
reg = ph.fitreg(formula="time ~ age + sex",
                data=observed,
                nphases=2,
                dtype="coxian",
                seed=1)

print(reg.getcoef())
#{'age': 0.007658, 'sex[female]': -1.361661}
```

A positive coefficient means shorter times, so the negative coefficient of `sex[female]` means that the infection recurs later for women than for men. Print a summary of the model, with a likelihood-ratio test of each effect, with the `summary` method.

```python
reg.summary()
#...
#Likelihood-ratio tests of the fixed effects:
#                LR stat    df  Pr(>Chi)
#age                0.71     1     0.400
#sex                6.62     1     0.010
#...
```

Store the fitted distribution of a woman aged 45 in a `dist` object with the `getdist` method, and compare the fit to the data with the `plot` method, which writes a PP plot to a file.

```python
#Store the fitted distribution of a woman aged 45 in a dist object
woman = reg.getdist(covariates={"age":45,"sex":"female"})

print(woman.getmean())
#175.331095

#Check the fit
reg.plot(filename="kidney.png")
```

# Fitting censored data (`fitreg`)

Omitting the 18 censored times left out the information that the time until an infection exceeded the time the catheter had been in place. As in the example on the `fit` class, these observations are *right-censored*.

In the `fitreg` class, censoring is indicated with the `censoring` argument, which names two columns of the data holding the lower and upper censoring limit of each observation. A limit is `np.nan` when there is no limit. Both limits are `np.nan` for an uncensored observation, only the lower limit is given for a right-censored observation, only the upper limit is given for a left-censored observation, and both limits are given for an interval-censored observation. The value held in the response is ignored for a censored observation.

Note that a right-censoring time is given as the lower limit, since the time is only known to exceed it. This differs from the `censoring` argument of the `fit` class, where a right-censoring time is given in the second column.

```python
#Mark the times without an infection as right-censored, with the censoring time as the lower limit
data["lower"] = np.where(infected == 0,time,np.nan)
data["upper"] = np.nan

print(np.sum(infected == 0))
#18

#Fit the same regression to all 76 observations
regcens = ph.fitreg(formula="time ~ age + sex",
                    data=data,
                    nphases=2,
                    dtype="coxian",
                    censoring=("lower","upper"),
                    seed=1)

#Store the fitted distribution of a woman aged 45 in a dist object
womancens = regcens.getdist(covariates={"age":45,"sex":"female"})

print(womancens.getmean())
#207.940909
```

Note that the mean time until an infection recurs for a woman aged 45 increases from **175 to 208 days** once the censored times are included.

Note also that each patient contributes two times, which may be correlated. A random intercept per patient can be included by adding a column of patient labels with the `category` dtype to the data, and `(1|patient)` to the formula, e.g. `time ~ age + sex + (1|patient)`.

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

Bladt, M. (2022). Phase-type distributions for claim severity regression modeling. ASTIN Bulletin, 52(2), 417-448. https://doi.org/10.1017/asb.2021.40

Bladt, M., & Nielsen, B. F. (2017). Matrix-Exponential Distributions in Applied Probability. Springer. https://doi.org/10.1007/978-1-4939-7049-0

McGilchrist, C. A., & Aisbett, C. W. (1991). Regression with frailty in survival analysis. Biometrics, 47(2), 461-466.

Miller, R. G. (1976). Least squares regression with censored data. Biometrika, 63(3), 449-464. https://doi.org/10.1093/biomet/63.3.449