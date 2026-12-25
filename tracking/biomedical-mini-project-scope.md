# First biomedical-robotics mini-project — scope definition

Defined 25 Dec 2026 (Todoist: "Define the first biomedical-robotics mini-project"). Status: **scoped, not yet built.** Builds next in the roadmap cycle after the Stage 5A quick wins, unless reprioritised.

## Project: Gait Step Detector

**One-line goal:** Load walking accelerometer data, detect each step, and report step count, cadence, and stride regularity — with a chart a human can eyeball against the data.

Why this one: it reuses the signal-processing skills already built (Heart-Rate Signal Analyser: filtering, peak finding, synthetic-data testing) on a new biomedical signal (movement instead of heartbeat), it has ground truth we can generate ourselves, and gait metrics are a real rehabilitation/prosthetics quantity (cadence and asymmetry matter for walking aids and rehab progress). Small enough to finish: days, not weeks.

## Inputs

1. **Primary:** a CSV of accelerometer readings with columns:
   - `timestamp` (seconds, float)
   - `ax`, `ay`, `az` (acceleration in g, floats)
   - One row per sample (target ~50–100 Hz; the tool must state the sampling rate it inferred, not assume it)
2. **Synthetic generator (built as part of the project):** creates walking-like data with a known step count, cadence, and regularity, plus noise — so success is measurable without any real person's health data. **No real personal/medical data in the repo, ever.**
3. Optional later: a phone-export CSV in the same schema (drop-in replacement input; no code change).

## Processing pipeline (v1 scope)

1. Load CSV with pandas; validate columns and sampling interval; fail with a clear message on malformed input.
2. Compute signal magnitude `sqrt(ax² + ay² + az²)`.
3. Light smoothing (moving average or Butterworth via SciPy — reuse the Heart-Rate approach).
4. Peak detection (`scipy.signal.find_peaks` with prominence + minimum-distance derived from the inferred sampling rate).
5. Metrics:
   - Step count
   - Mean cadence (steps/minute)
   - Stride-interval regularity (coefficient of variation of step intervals)
   - Optional v1 stretch: left/right asymmetry proxy from alternating peak heights

## Outputs

- CLI summary printed to terminal (steps, cadence, regularity, sampling rate, duration)
- A chart (matplotlib PNG): magnitude signal with detected peaks marked
- README: what it does, how to run (fresh-clone tested), limitations, what I learned

## Success criteria (v1 is done when ALL hold)

1. On synthetic data with a known 100 steps: detector reports **95–105 steps**.
2. Reported cadence is within **5%** of the generator's true cadence.
3. At least one irregular synthetic case (variable intervals) is detected and its regularity metric is worse (higher CV) than the regular case.
4. Malformed CSV (missing column, empty file) exits with a clear error, not a traceback.
5. Automated tests cover: load/validation, peak counting on synthetic signals, cadence maths, and the malformed-input errors. Suite passes; `ruff check` clean.
6. Runs from a fresh clone on Linux Mint with only `numpy`, `scipy`, `pandas`, `matplotlib` (versions pinned in requirements).

## Non-goals (explicitly out of scope)

- Not a medical device; no diagnosis, no health claims, no clinical use (same rule as the prosthetic hand simulator).
- No real-time/live processing, no phone app, no ML classification in v1.
- No left/right foot identification beyond the optional asymmetry proxy; no distance/speed estimation.

## Stretch tasks (only after v1 success criteria pass)

- Asymmetry index from alternating peak heights, with a synthetic asymmetric case to validate against
- Accept a phone-export CSV format (second loader, same pipeline)
- Live-mode reading from a CSV tail (still not a phone app)

## Risks / open choices at build time

- Generator realism: synthetic walking must be plausible enough that the detector generalises (add noise, amplitude variation, a wobble in cadence — not a perfect sine).
- Sampling-rate handling: pick behaviour for irregular timestamps (resample vs warn) and document it; pick one, test it.
- Peak parameters suitable for 50–100 Hz must not be tuned only to the synthetic generator — include a second synthetic profile (different cadence/noise) in tests.
