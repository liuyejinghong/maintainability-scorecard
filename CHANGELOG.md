# Changelog

## 0.1.1 - 2026-12-09

- Split detailed per-metric rules, known approximations, and public quality-model references out of `SKILL.md` into `references/metrics-and-approximations.md`, bringing `SKILL.md` well below Antigravity's 24,000-byte load cap with zero specification loss.
- Fixed fail-closed validation in `scripts/scorecard_config.py` so falsy wrong-type values for `risk_tiers` / `hotspots` (e.g. `[]`, `false`, `null` in JSON configs) raise `ConfigError` instead of silently falling back to defaults.
- Clarified `module_index.fixed_file` absolute-path rule, `<skill-dir>/scripts/scorecard.py` invocation, and Antigravity installation instructions in `SKILL.md` and `README.md`.

## 0.1.0 - 2026-11-12

First public release.

- Snapshot measurement via `git archive` (never checks out the repository); standard library only, Python 3.11+.
- Metrics: scale, giant functions/files, approximate cyclomatic complexity, import-graph SCC in three views, cross-file private-name access proxy, broad exception handlers, compatibility-residue words, versioned contract strings, test-surface proxies, configurable shared-state / write-interface / custom counters.
- Optional views: module index checks (unassigned files, multi-leaf ownership, stale paths, per-leaf Ca/Ce/instability, dependency-direction violations counted per import statement including constant-string `importlib.import_module`), risk tiers by complexity / own lines / parameter count, Git change hotspots.
- Every metric carries ISO/IEC 25010 grouping, source type, source URL, threshold status, role and limitations. No total score, ranking or pass/fail gate (module contracts excepted).
