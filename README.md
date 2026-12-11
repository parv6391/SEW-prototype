# SEW Prototype

SEW (Simulation of End of World) is a research-oriented simulation project
for exploring astronomical systems, chemical anomalies, technosignatures,
and competing explanations under uncertainty. This repository contains the
current browser prototype.

**Live prototype:** https://parv6391.github.io/SEW-prototype/

## Status

| Module | Status |
|---|---|
| Chemical technosignatures | Implemented (early prototype) |
| Planetary risk and exploration viability | Planned, not yet in the live prototype |
| Run archive and saving | In development |
| Authentication (GitHub / Google via Supabase) | Partially implemented |

Planned modules are research directions, not finished features.

## About the Prototype

The prototype is an early, deliberately small implementation of the
statistical and decision-making components being developed for SEW.

The current interactive module focuses on chemical technosignatures. It
demonstrates how synthetic observations can be compared under competing
natural and technological hypotheses, and how the result changes when the
underlying assumptions are changed.

The current implementation draws primarily on the statistical framework
developed in Paper III, while forming part of the broader SEW research
framework developed across Papers I–III.

## Planned Direction

SEW is intended to grow into a framework where the consequences of an event
on one planetary object can propagate to neighbouring objects and to the
system as a whole, so a system is not scored as a simple sum of independent
planetary values. This will be a module separate from the chemical
technosignature module. Its formulas will be documented and justified before
being added, and existing outputs will not change without a recorded reason.

## Design Principles

- False positives and false negatives are both treated as real possibilities.
- Uncertainty is shown, not hidden.
- Seeds are reproducible and never silently modified.
- Every formula, change, and assumption is documented.

## Research Foundation

SEW is developed alongside three research manuscripts. None has been accepted for publication. They are available as preprints.

- **Paper I:** *Beyond Kardashev: A Multidimensional Framework for Civilizational
  Advancement Integrating Energy, Information, Entropy with Adaptive SETI
  Applications.* Submitted to Pramana; editorial decline.
  https://doi.org/10.5281/zenodo.19862639
- **Paper II:** *Chemical Over-Optimization Hypothesis and the Chemical Anomaly
  Index (CAI).* Submitted to Pramana; rejected after external peer review.
  https://doi.org/10.5281/zenodo.21332939
- **Paper III:** *The Chemical Improbability Principle and the Silence Threshold:
  A Statistical Framework for Chemical Technosignatures.* Submitted to Pramana;
  rejected after external peer review.
  https://doi.org/10.5281/zenodo.22736105
  Index (CAI).* https://doi.org/10.5281/zenodo.21332939
- **Paper III:** *The Chemical Improbability Principle and the Silence Threshold:
  A Statistical Framework for Chemical Technosignatures.*
  https://doi.org/10.5281/zenodo.22736105
