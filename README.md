# BaMFA: Aluminium

Bayesian material flow analysis of aluminium with multiple levels of disaggregation.

[BaMFAHub](https://bamfahub.github.io/) · [Releases](https://github.com/BaMFAHub/BaMFA-Aluminium/releases)

## Related publication

Wang, J., Ray, K., Brito-Parada, P., Plancherel, Y., Bide, T., Mankelow, J., Morley, J., Stegemann, J. A., & Myers, R. (2024). Bayesian material flow analysis for systems with multiple levels of disaggregation and high dimensional data. *Journal of Industrial Ecology, 28*(6), 1409–1421. https://doi.org/10.1111/jiec.13550

## Model documentation

This repository contains the aluminium model code used to produce the results in the paper by Wang et al. (2024).

### System requirements

The original notebook records Python 3.10.4 and uses PyMC3.

### Python dependencies

- `pymc3`
- `arviz`
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn` (posterior pair plots)

### Running the model

Open [`runaluminiummodel.ipynb`](aluminiummodel/runaluminiummodel.ipynb) in Jupyter Notebook with `aluminiummodel/` as the working directory. The [data directory](aluminiummodel/data/) contains the stock, flow, prior, and ratio input files.

The notebook uses `useratiodata = 0` for Scenario A and `useratiodata = 1` for Scenario B, which incorporates ratio data. The `sigmadeterministic` setting controls the treatment of noise variances: `0` assigns inverse gamma priors, and `1` uses plug-in estimates.

| File | Function |
| --- | --- |
| `preprocessingagg.py` | Prepare input data and construct design and ratio matrices. |
| `prior.py` | Construct prior means and variances. |
| `model.py` | Define the Bayesian model and sample the posterior. |
| `posteriorpredictive.py` | Produce posterior predictive plots and posterior interval summaries. |

The analysis cells use saved posterior predictive samples (`.pkl`) and posterior traces (`.nc`). Generate the relevant results before executing these cells, including both scenario traces for comparative plots. Create the output directories referenced by the plotting cells before saving figures.

## Source and licence

Original repository: [jwang727/BayesianMFAcode](https://github.com/jwang727/BayesianMFAcode).

Source commit: [`8be8474`](https://github.com/jwang727/BayesianMFAcode/commit/8be84747ed35812d0fe57dffbbdca4447e6e005b).

The aluminium implementation is maintained separately from the zinc implementation in the original repository. The original software is distributed under the [MIT License](LICENSE).
