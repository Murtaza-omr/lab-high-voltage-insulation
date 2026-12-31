# Contributing

المطور مرتضى / Developer Mortada welcomes issues and pull requests.

- Keep everything bilingual (Arabic RTL / English LTR) and in the single
  `index.html` with no external libraries/CDN.
- Every simplified/empirical model must stay labelled educational in both
  languages; never present results as insulation design, arrester or
  clearance certification, test procedures, or HV construction instructions.
- CSV rows must never be silently normalised; bad rows are rejected with
  reasons and synthetic data stays labelled SYNTHETIC wherever shown or
  exported.
- Validate inputs, never leak NaN/Infinity, KPIs show — on invalid input.
- Keep the HV safety warning prominent.
- Test formula changes headlessly and record them in `TEST_LOG.md`.
