# Mathematics Exploration for Sustainable Resilience

A domain-neutral research foundation for differential geometry, dynamical systems, resilience mathematics and reproducible scientific visualization.

## Current research status

Release 0.4.0 is a research-platform foundation. The application domain, system boundary, hazard and engineering demonstrator are not selected. Coupled urban infrastructure under flooding is one candidate, not an established research system.

## Mathematical and computational experiments

- Unit-sphere geodesic exponential/logarithmic-map consistency.
- Linear autonomous flow and stereographic projection in the [scientific visual suite](art/visual_suite/README.md).
- [Sphere-inversion WebGL2 laboratory](art/shaders/inversion_lab/README.md): internally tested geometric transformation; independent browser validation remains open.
- [Randomness laboratory](art/shaders/randomness_lab/README.md): seven educational WebGL2 modes, fixed-seed reference functions, Node.js property tests and an SVG fallback; GPU rendering is not independently validated.

The visual suite remains proposed for review. These mathematical fixtures are not observed infrastructure behavior or calibrated service-recovery results.

## Reproduce the reference experiment

Python 3.11 or later is required.

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -e '.[dev]'
make verify
make experiment
```

Run `make visualsuite` for SVG reproduction and `make webtest` with Node.js 22 for mathematical browser-kernel tests.

## Research and evidence

The Phase-0 evidence review maps 12 application families and 60 subscopes. The first case study has reached main-paper review; artifact inventory, execution and reproduction remain open.

[Scope review](literature_review/application_selection/scope_review_01/SCOPE_REVIEW_01.md) · [Selection status](literature_review/application_selection/DECISION_STATUS.yaml) · [Case study](literature_review/case_studies/MSR-CS-001_design-for-descent/CASE_STUDY_01.md).

## Repository navigation

| Location | Content |
|---|---|
| [mathematics/](mathematics/) | Definitions, derivations and models |
| [src/msr/](src/msr/) | Reference implementations |
| [tests/](tests/) | Mathematical and numerical tests |
| [experiments/](experiments/) | Experiment records |
| [literature_review/](literature_review/) | Evidence and application selection |
| [art/](art/) and [figures/](figures/) | Mathematical graphics |
| [docs/](docs/) | Research methods and technical documentation |
| [reproducibility/](reproducibility/) | Environments and integrity records |

Detailed [research methods](docs/SCIENTIFIC_RESEARCH_LIFECYCLE.md), [architecture](docs/REPOSITORY_ARCHITECTURE.md), [application-selection protocol](literature_review/protocol/APPLICATION_DOMAIN_SELECTION.md) and [mathematical rendering audit](docs/audits/math-surfaces/END_TO_END_DEMO.md) remain available.

## Limitations and reuse

A verified mathematical model does not establish empirical validity, implementability, sustainability or equitable outcomes. The application-selection decision remains open.

[Contributing](CONTRIBUTING.md) · [Research integrity](docs/RESEARCH_INTEGRITY.md) · [Citation](CITATION.cff) · [Reuse permissions](LICENSES/README.md).
