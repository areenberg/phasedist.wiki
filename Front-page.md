<h1 align="center">
<img src="https://github.com/areenberg/phasedist/blob/main/images/PhaseDist_logo.png" width="300">
</h1><br>

PhaseDist (`phasedist`) is a Python package for fitting continuous and discrete phase-type (PH) distributions. This wiki includes the documentation of PhaseDist, including installation instructions and requirements.

# Overview

* Fit discrete and continuous phase-type distributions using the Expectation-Maximization (EM) algorithms described in Bladt and Nielsen, p. 675 and 678 (2017).
* Fit to uncensored and censored observations.
* Impose a special case on the fitted distribution, such as Coxian, generalized Erlang, or hyper-exponential.
* Use built-in methods to compare the fitted PH distribution to the observed data.
* Evaluate metrics of the fitted PH distribution, such as the mean, density, quantile function, and more.
* Simulate observations from a PH distribution.
* Approximate non-PH distributions (with continuous density) using a continuous PH distibution and the EM algorithm described in Bladt and Nielsen, p. 681 (2017).

# How to install

Install from PyPI with:

```
pip install phasedist
```

## Dependencies

PhaseDist depends on the following packages which will be automatically installed upon installation of PhaseDist using `pip`.

* NumPy
* SciPy
* MatPlotLib

Running the test suite additionally requires StatsModels, which is installed with:

```
pip install phasedist[test]
```

# Requirements

* Python: 3.10 or later.
* Operating system: OS independent. Every release is tested on Linux, macOS, and Windows.

# References

Bladt, M., & Nielsen, B. F. (2017). Matrix-Exponential Distributions in Applied Probability. Springer. https://doi.org/10.1007/978-1-4939-7049-0
