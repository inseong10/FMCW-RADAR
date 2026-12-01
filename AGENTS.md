# Repository scope

The board experiments are finished. This repository keeps only the final algorithm code
(window, FFT, CFAR; PS receiver and PL RTL), its reference models and portable tests.

- The full history (experiment scripts, board deployment tools, raw measurements, reports)
  is preserved at tag `archive/full-before-cleanup` (commit `0be66ce`). Recover files from
  there instead of recreating them.
- `docs/experiment_log.md` is the historical record. Do not rewrite past results; its links
  to `benchmarks/reports/...` and removed scripts resolve at the archive tag.
- When changing processing logic or numeric behaviour, keep the reference models
  (`native_core.c`, `cfar_reference.py`, `receiver_numpy.py`) and tests in agreement and
  note the change in `docs/experiment_log.md`. Never present a prediction as a measurement.
- Build outputs stay in ignored `build/`.
