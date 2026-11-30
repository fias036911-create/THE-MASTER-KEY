# THE-MASTER-KEY

## Overview

THE-MASTER-KEY explores the phase-rate quantity

\[
R = \frac{\Delta \phi}{\Delta t}
\]

across physical, biological, and computational scales. The supplied Scale Ladder
analysis turns established observables into phase rates where appropriate, checks
numerical examples, and audits which proposed connections are identities, bounds,
relationships, different observables, design choices, or currently unsupported claims.

The project is an exploratory computational demonstration—not a new physical theory
and not evidence that every quantity with units of inverse seconds is the same
observable.

## Scope of the Scale Ladder

The supplied `FIAS_scale_ladder.py` module is organized into thirteen sections:

| Section | Topic | What it examines |
| --- | --- | --- |
| S1 | Metrology | Cesium and strontium clock frequencies and the SI second |
| S2 | Matter | Compton phase rates and proper-time dependence |
| S3 | Special relativity | Phase invariance and Doppler-shifted rates |
| S4 | General relativity | Clock-rate comparisons, GPS, Pound–Rebka, and Schwarzschild redshift |
| S5 | Gravitational waves | Inspiral phase rate and recovery of chirp mass |
| S6 | Cosmology | Redshift, CMB spectrum, and the distinction between expansion and phase rates |
| S7 | Black holes and acceleration | Hawking and Unruh temperatures and information-rate bounds |
| S8 | Planck scale | Comparison of Compton and gravitational rates |
| S9 | Neural signals | Synthetic phase-coupling pipeline and a real-CSV analysis hook |
| S10 | Computation | Mandelstam–Tamm and Margolus–Levitin quantum speed limits |
| S11 | Chaos | Rössler phase rates, Lyapunov rate, and coupled-oscillator locking |
| S12 | Scale ladder | Characteristic rates across a wide range of scales and a chart |
| S13 | Claim audit | Classification and evidence notes for the proposed connections |

## Repository contents and availability

The supplied source snapshot describes `FIAS_scale_ladder.py`, which imports
`FIAS_resonance_root` and uses the project's phase, propagation, and synchronization
helpers. It also states that three earlier project files are required. Those source
modules are not included in this repository checkout, which currently contains this
README only. Consequently, the analysis cannot be run from this checkout as-is.

To make the documented analysis executable, add the supplied scale-ladder module and
its required FIAS modules to the project, preserving the importable module names.

## Requirements

The scale-ladder module requires:

- Python 3.x, with a version compatible with the installed NumPy and Matplotlib releases.
- NumPy.
- Matplotlib for the optional scale-ladder chart.
- The FIAS project modules providing `FIAS_resonance_root` and the referenced helpers.

Install the third-party packages in an isolated environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install numpy matplotlib
```

The FIAS modules are project code, not packages installed by the command above.

## Running the analysis

Once the scale-ladder module and its FIAS dependencies are present in the same
directory, run:

```bash
python3 FIAS_scale_ladder.py
```

The program runs S1 through S13 in sequence and writes these files beside the
script:

- `fias_scale_ladder_results.json` — computed values and audit results.
- `fias_scale_ladder.png` — logarithmic rate chart, when Matplotlib is available.

The chart-generation block reports a skipped chart if plotting is unavailable; the
JSON results are written after the analysis completes.

## Neural-signal interface

S9 includes a deterministic synthetic demonstration and a helper for comma-separated
real recordings. `analyze_eeg_csv(path, fs, band=(8.0, 13.0))` expects a CSV with
one channel per column and a sampling frequency `fs` in samples per second. It
returns the same phase-pipeline readings used by the synthetic example.

The processing steps are:

1. Apply an FFT-domain band-pass filter.
2. Obtain analytic phase for each channel using the FIAS phase helper.
3. Estimate phase rate and mean phase coherence.
4. Compute pairwise phase-locking values (PLV).
5. Compare synchrony against phase-randomized surrogate signals in the synthetic
   demonstration.

This is a measurement pipeline only. It does not establish a relationship between
neural synchrony and consciousness.

## Interpreting the claim audit

S13 assigns each stated connection one of the following labels:

- **IDENTITY** — follows from a definition or theorem, allowing stated conversion
  factors such as \(2\pi\) or \(\hbar\).
- **BOUND** — constrains a quantity through an inequality.
- **RELATED** — connected through physical constants or a model, but not identical.
- **DIFFERENT QUANTITY** — may share units with \(R\), but describes a different
  observable.
- **DESIGN CHOICE** — a normative or engineering rule rather than a physics result.
- **NO ESTABLISHED MAPPING** — no accepted formula establishes the proposed mapping.
- **NOT ACHIEVED** — the demonstrated shared variable does not itself deliver the
  claimed unification.

In particular, matching dimensions is not proof of physical identity. The script's
own audit treats the Hubble expansion rate and Lyapunov exponent as different
observables from phase rate, and explicitly notes that a shared rate variable does
not unify general relativity and quantum mechanics.

## Scientific and numerical caveats

- The calculations are illustrative numerical checks using the assumptions and
  approximations stated in the module; they are not a substitute for a full
  experimental or theoretical analysis.
- Constants and reference values are defined in the source module. Some values,
  such as the Hubble constant, are inputs rather than quantities derived by the
  analysis.
- The neural demonstration is synthetic. Applying the CSV helper to recordings does
  not by itself establish clinical, cognitive, or consciousness-related findings.
- The Planck-scale comparison identifies where two rates become comparable; it does
  not provide a theory of quantum gravity.
- Results and chart files are generated outputs and may vary if the source,
  dependencies, or numerical environment changes.

## Reproducibility

The supplied module uses fixed NumPy random seeds for its randomized examples.
Record the Python and dependency versions alongside results when comparing runs
across environments. Keep generated data and plots distinct from source code.

## License

No license information was supplied with this repository. Add a license before
redistributing or reusing the project.
