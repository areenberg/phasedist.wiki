PhaseDist contains the following building blocks, which are all available upon import of PhaseDist. The building blocks are the individual steps that the main classes are assembled from (see the documentation on the [main classes](2-Main-classes)). Use them to build an estimation procedure of your own, for instance an EM algorithm with a modified M-step, or to generate random phase-type distributions for a simulation study.

# `ecph`

Performs the E-step of the EM algorithm for a continuous-time phase-type (CPH) distribution, as described in Bladt and Nielsen, p. 678 (2017). The E-step evaluates the expected values of the sufficient statistics of the underlying Markov jump process, conditional on the observations and the current parameters.

```python
    ecph(
        nphases: int
    )
```

* `nphases (int)`: Number of phases in the CPH distribution.

## Methods

### `run`

Performs the calculations of the E-step and returns the expected sufficient statistics.

Censored observations are specified with the `censoring` argument, an array of dimension (number of observations x 2) where each row corresponds to an observation. A row of `[np.nan,np.nan]` is an uncensored observation, `[np.nan,t]` is right-censored at t, `[s,np.nan]` is left-censored at s, and `[s,t]` is interval-censored between s and t. The value held in `obs` is ignored for a censored observation.

```python
    run(
        obs: np.array,
        initdist: np.array,
        phgen: np.array,
        exitrates: np.array,
        censoring: np.array = None
    ) -> tuple
```

* `obs (np.array)`: Array containing the observed data.
* `initdist (np.array)`: The initial distribution vector.
* `phgen (np.array)`: The phase-type generator matrix.
* `exitrates (np.array)`: The exit rate vector.
* `censoring (np.array, optional)`: Specifies the censored observations.

Returns the four statistics, in order:

* `bi (np.array)`: Expected number of processes that initiated in phase i.
* `zi (np.array)`: Expected total time spent in phase i.
* `ni (np.array)`: Expected number of processes that exited to the absorbing state from phase i.
* `nij (np.array)`: Expected number of processes that jumped from phase i to phase j.

## Example

```python
#Create array of observed data
obs = np.array([1.48,1.13,0.66,0.61,0.88,1.10,0.14,2.12,1.73,0.98])

#Define the current parameters
initdist = np.array([0.6,0.4])
phgen = np.array([[-2.0,1.0],[0.0,-3.0]])
exitrates = np.array([1.0,3.0])

#Create the E-step object and evaluate the statistics
estep = ph.ecph(nphases=2)
bi,zi,ni,nij = estep.run(obs=obs,
                         initdist=initdist,
                         phgen=phgen,
                         exitrates=exitrates)

print(zi)
```

# `edph`

Performs the E-step of the EM algorithm for a discrete-time phase-type (DPH) distribution, as described in Bladt and Nielsen, p. 675 (2017). The E-step evaluates the expected values of the sufficient statistics of the underlying Markov chain, conditional on the observations and the current parameters.

```python
    edph(
        nphases: int
    )
```

* `nphases (int)`: Number of phases in the DPH distribution.

## Methods

### `run`

Performs the calculations of the E-step and returns the expected sufficient statistics. Censored observations are specified with the `censoring` argument, read exactly as in the `ecph` class above.

```python
    run(
        obs: np.array,
        initdist: np.array,
        phgen: np.array,
        exitrates: np.array,
        censoring: np.array = None
    ) -> tuple
```

* `obs (np.array)`: Array containing the observed data.
* `initdist (np.array)`: The initial distribution vector.
* `phgen (np.array)`: The phase-type generator matrix.
* `exitrates (np.array)`: The exit probability vector.
* `censoring (np.array, optional)`: Specifies the censored observations.

Returns the three statistics, in order:

* `bi (np.array)`: Expected number of processes that initiated in phase i.
* `ni (np.array)`: Expected number of processes that exited to the absorbing state from phase i.
* `nij (np.array)`: Expected number of processes that jumped from phase i to phase j.

Note that the discrete E-step returns no `zi`, time being counted in steps rather than measured.

## Example

```python
#Create array of observed data
obs = np.array([2,4,1,3,2,5,1,2,3,2])

#Define the current parameters
initdist = np.array([0.7,0.3])
phgen = np.array([[0.4,0.3],[0.0,0.5]])
exitrates = np.array([0.3,0.5])

#Create the E-step object and evaluate the statistics
estep = ph.edph(nphases=2)
bi,ni,nij = estep.run(obs=obs,
                      initdist=initdist,
                      phgen=phgen,
                      exitrates=exitrates)

print(bi)
```

# `mcph`

Performs the M-step of the EM algorithm for a continuous-time phase-type (CPH) distribution, as described in Bladt and Nielsen, p. 678 (2017). The M-step maximizes the likelihood over the parameters, given the sufficient statistics returned by the E-step.

```python
    mcph(
        nphases: int,
        nobs: int
    )
```

* `nphases (int)`: Number of phases in the CPH distribution.
* `nobs (int)`: Number of observations.

## Methods

### `run`

Performs the calculations of the M-step and returns the maximizing parameters.

```python
    run(
        bi: np.array,
        zi: np.array,
        ni: np.array,
        nij: np.array
    ) -> tuple
```

* `bi (np.array)`: Expected number of processes initiating in phase i.
* `zi (np.array)`: Expected total time spent in phase i.
* `ni (np.array)`: Expected number of processes exiting to the absorbing state from phase i.
* `nij (np.array)`: Expected number of processes jumping from phase i to phase j.

Returns the three parameters, in order:

* `initdist (np.array)`: The initial distribution vector.
* `phgen (np.array)`: The phase-type generator matrix.
* `exitrates (np.array)`: The exit rate vector.

## Example

```python
#Create array of observed data
obs = np.array([1.48,1.13,0.66,0.61,0.88,1.10,0.14,2.12,1.73,0.98])

#Define the starting parameters
initdist = np.array([0.6,0.4])
phgen = np.array([[-2.0,1.0],[0.0,-3.0]])
exitrates = np.array([1.0,3.0])

#Create the E-step and M-step objects
estep = ph.ecph(nphases=2)
mstep = ph.mcph(nphases=2,nobs=obs.size)

#Run ten iterations of the EM algorithm
for iteration in range(10):
    bi,zi,ni,nij = estep.run(obs=obs,
                             initdist=initdist,
                             phgen=phgen,
                             exitrates=exitrates)
    initdist,phgen,exitrates = mstep.run(bi=bi,zi=zi,ni=ni,nij=nij)

print(initdist)
```

# `mdph`

Performs the M-step of the EM algorithm for a discrete-time phase-type (DPH) distribution, as described in Bladt and Nielsen, p. 675 (2017). The M-step maximizes the likelihood over the parameters, given the sufficient statistics returned by the E-step.

```python
    mdph(
        nphases: int,
        nobs: int
    )
```

* `nphases (int)`: Number of phases in the DPH distribution.
* `nobs (int)`: Number of observations.

## Methods

### `run`

Performs the calculations of the M-step and returns the maximizing parameters.

```python
    run(
        bi: np.array,
        ni: np.array,
        nij: np.array
    ) -> tuple
```

* `bi (np.array)`: Expected number of processes initiating in phase i.
* `ni (np.array)`: Expected number of processes exiting to the absorbing state from phase i.
* `nij (np.array)`: Expected number of processes jumping from phase i to phase j.

Returns the three parameters, in order:

* `initdist (np.array)`: The initial distribution vector.
* `phgen (np.array)`: The phase-type generator matrix.
* `exitrates (np.array)`: The exit probability vector.

## Example

```python
#Create array of observed data
obs = np.array([2,4,1,3,2,5,1,2,3,2])

#Define the starting parameters
initdist = np.array([0.7,0.3])
phgen = np.array([[0.4,0.3],[0.0,0.5]])
exitrates = np.array([0.3,0.5])

#Create the E-step and M-step objects
estep = ph.edph(nphases=2)
mstep = ph.mdph(nphases=2,nobs=obs.size)

#Run ten iterations of the EM algorithm
for iteration in range(10):
    bi,ni,nij = estep.run(obs=obs,
                          initdist=initdist,
                          phgen=phgen,
                          exitrates=exitrates)
    initdist,phgen,exitrates = mstep.run(bi=bi,ni=ni,nij=nij)

print(initdist)
```

# `rndcph`

Generates a random continuous-time phase-type (CPH) distribution with a specified structure. The structure is imposed by setting the elements intended to be zero to zero in the input parameters, and the elements intended to be non-zero to any non-zero value. Only the structure is read, so a generator can be passed as it stands, negative diagonal and all. The diagonal of the generator is discarded and recomputed from the generated rates.

```python
    rndcph(
        nphases: int,
        initdist: np.array,
        phgen: np.array,
        exitrates: np.array
    )
```

* `nphases (int)`: Number of phases in the CPH distribution.
* `initdist (np.array)`: Specifies the structure of the initial distribution vector.
* `phgen (np.array)`: Specifies the structure of the phase-type generator matrix.
* `exitrates (np.array)`: Specifies the structure of the exit rate vector.

## Methods

### `run`

Generates the parameters of the CPH distribution. The generated initial distribution is normalized over its non-zero elements.

```python
    run() -> tuple
```
No arguments needed.

Returns the three parameters, in order:

* `initdist (np.array)`: The generated initial distribution vector.
* `phgen (np.array)`: The generated phase-type generator matrix.
* `exitrates (np.array)`: The generated exit rate vector.

## Example

```python
#Specify the structure of a three-phase hyper-exponential distribution
initdist = np.array([1,1,1])
phgen = np.array([[1,0,0],[0,1,0],[0,0,1]])
exitrates = np.array([1,1,1])

#Generate the random distribution
generator = ph.rndcph(nphases=3,
                      initdist=initdist,
                      phgen=phgen,
                      exitrates=exitrates)

initdist,phgen,exitrates = generator.run()

#Store the result in a dist object
phdist = ph.dist(initdist=initdist,phgen=phgen)

print(phdist.getmean())
```

# `rnddph`

Generates a random discrete-time phase-type (DPH) distribution with a specified structure. The structure is specified exactly as in the `rndcph` class above.

```python
    rnddph(
        nphases: int,
        initdist: np.array,
        phgen: np.array,
        exitrates: np.array
    )
```

* `nphases (int)`: Number of phases in the DPH distribution.
* `initdist (np.array)`: Specifies the structure of the initial distribution vector.
* `phgen (np.array)`: Specifies the structure of the phase-type generator matrix.
* `exitrates (np.array)`: Specifies the structure of the exit probability vector.

## Methods

### `run`

Generates the parameters of the DPH distribution. The generated initial distribution is normalized over its non-zero elements, and each row of the generated generator is normalized together with its exit probability.

```python
    run() -> tuple
```
No arguments needed.

Returns the three parameters, in order:

* `initdist (np.array)`: The generated initial distribution vector.
* `phgen (np.array)`: The generated phase-type generator matrix.
* `exitrates (np.array)`: The generated exit probability vector.

## Example

```python
#Specify the structure of a three-phase discrete Coxian distribution
initdist = np.array([1,0,0])
phgen = np.array([[1,1,0],[0,1,1],[0,0,1]])
exitrates = np.array([1,1,1])

#Generate the random distribution
generator = ph.rnddph(nphases=3,
                      initdist=initdist,
                      phgen=phgen,
                      exitrates=exitrates)

initdist,phgen,exitrates = generator.run()

#Store the result in a dist object
phdist = ph.dist(discrete=True,initdist=initdist,phgen=phgen)

print(phdist.getmean())
```

# References

Bladt, M., & Nielsen, B. F. (2017). Matrix-Exponential Distributions in Applied Probability. Springer. https://doi.org/10.1007/978-1-4939-7049-0
