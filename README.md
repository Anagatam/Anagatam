![Anagatam — Open Source & Mathematical Optimization Infrastructure](assets/banner.png)

**Anagatam** builds deterministic mathematical optimization infrastructure, compiled numerical solvers, and open-source quantitative research software—spanning cloud APIs, Python/TypeScript SDKs, and domain-specific mathematical engines.

## Featured Open Source & Platform Ecosystem

| Project | Role | Stack & Verification |
|---|---|---|
| [**`conicfolio`**](https://github.com/Anagatam/conicfolio) | Official Python SDK, CLI & 1-line CVXPY/PuLP drop-in across **18 industries** (with specialized finance engine **`folioquant`**) | `Apache-2.0` · `95% Codecov` · `OpenSSF Scorecard` · `mypy` |
| [**`conicfolio-docs`**](https://github.com/Anagatam/conicfolio-docs) | Developer documentation, mathematical formulations, and institutional cookbooks ([docs.conicfolio.com](https://docs.conicfolio.com)) | `MkDocs` · `Docusaurus 3` · `KaTeX` |
| [**`Canopy`**](https://github.com/Anagatam/Canopy) | Hierarchical portfolio allocation (HRP, HERC, NCO), robust covariance & walk-forward backtesting in Python | `Open Source Python` |
| [**`Nexus`**](https://github.com/Anagatam/Nexus) | Portfolio tail-risk measurement engine (VaR, CVaR, Tail Gini, RLVaR) with CVXPY integration | `Open Source Python` |
| [**`Krama`**](https://github.com/Anagatam/Krama) | Time-series forecasting engine — trend decomposition, Fourier seasonality, PELT changepoints & audit trails | `Open Source Python` |
| [**`Quark`**](https://github.com/Anagatam/Quark) | Metaheuristic global optimization research engine for high-dimensional non-convex manifolds | `Open Source` |

---

## Live Verification & Quality Standards

[![PyPI version](https://img.shields.io/pypi/v/conicfolio.svg?logo=pypi&logoColor=white&color=0284C7&label=pypi)](https://pypi.org/project/conicfolio/)
[![PyPI Downloads](https://img.shields.io/pypi/dm/conicfolio.svg?logo=pypi&logoColor=white&color=059669&label=downloads)](https://pypi.org/project/conicfolio/)
[![Codecov](https://codecov.io/gh/Anagatam/conicfolio/graph/badge.svg)](https://codecov.io/gh/Anagatam/conicfolio)
[![OpenSSF Scorecard](https://api.securityscorecards.dev/projects/github.com/Anagatam/conicfolio/badge)](https://securityscorecards.dev/viewer/?uri=github.com/Anagatam/conicfolio)
[![Covered by Argos Visual Testing](https://argos-ci.com/badge.svg)](https://app.argos-ci.com/anagatam/conicfolio-platform/reference)

All open-source releases follow permissive licensing (**Apache-2.0 / MIT**, zero GPL/LGPL/AGPL dependencies in runtime solvers), deterministic verification (**Certify-KKT** & **Heal-IIS** diagnostics), and strict caller-supplied data boundaries.

---

## Get Involved & Explore

* **Platform & Interactive Sandbox:** [conicfolio.com](https://conicfolio.com)
* **Documentation & Cookbooks:** [docs.conicfolio.com](https://docs.conicfolio.com)
* **Python SDK Quickstart:** `pip install "conicfolio[cvxpy]"`
* **Security & Support:** Report vulnerabilities via `SECURITY.md` or open an issue directly inside the relevant project repository.
