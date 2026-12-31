# LAB 73 — Test log

المطور مرتضى / Developer Mortada. Builder self-tests 2026-12-31 (local only,
not published). 20-agent test: parent stage, not run by builder.

## Passed (builder self-tests)
- `node --check` on all 3 extracted scripts — OK.
- Pure-logic Node run of defaults (extracted `/*PURE-START*/…/*PURE-END*/`):
  no errors; all 14 KPIs match an independent Python calculation
  (Emax 36.649263 kV/cm, η 0.462098, Paschen air 35.509333 kV peak,
  SF6 labelled 88.773333, protective margin 132.142857%, MCOV margin
  10.221415%, creepage 5,031.5 mm / margin 3.348902%, corona onset
  195.380857 kV RMS / ratio 2.563709, dielectric loss 1.963495 W,
  layer-1 field 10.086618 kV/mm with layer voltages summing to 76.21 kV,
  stored energy 46.464 J, CSV mean PD 451.785714 pC, regression slope
  17.979341 pC/kV, intercept −492.129670 pC, R² 0.915942) — exact values
  in PUBLISH_NOTES.md.
- Headless DOM simulation (390×844, DPR capped 1.5): 32/32 assertions
  PASS — 14 KPI cards with default values, module rows r1–r10, CSV table
  (14 rows) + SYNTHETIC label, event-log entry, hero+background canvas
  2,468 draw calls over 5 frames (Animation v2 living hero, no touch),
  reduced-motion run also renders KPIs.
- Invalid input (b<a coaxial): explicit bilingual error banner, KPIs show
  —, no NaN/Infinity; restored value recomputes. Geometry switch:
  parallel plate E=V/d=16.94 kV/cm; sphere-plane shows labelled
  approximation warning.
- Language toggle AR RTL → EN LTR (English KPI labels, inputs preserved)
  → back AR RTL; 52 data-ar / 52 data-en pairs in static HTML, dynamic
  fields/results/charts/Sabouna re-render per language.
- Sabouna panel logic: local live-KPI answer contains computed values
  (36.65), Paschen answer contains 35.51; general questions POST to the
  Sabouna assistant endpoint with {message, project, lang, history≤10}
  and honest {reply}/{error}/offline failure text (endpoint not called in
  sim; fetch stubbed offline). Eyes follow pointer; suggested questions
  present in both languages.
- Strict CSV: bad date (2026-13-01) and negative voltage rows rejected
  with line + reason in UI, valid row kept; SYNTHETIC sample restores;
  header must match exactly; no silent normalisation.
- CSV + JSON export generated in sim (exact KPI values, synthetic/stale
  flags, educational_only).
- Text checks: no API-key field/text (0 matches), no provider name
  (0 matches for Muse/Anthropic/OpenAI/Gemini), footer contact @hd34 +
  both tel: links present, prefers-reduced-motion CSS + JS present,
  single rAF loop, visibilitychange pause, HV safety warning prominent
  in hero area + Module 9 + footer, simplified/empirical models labelled
  in both languages in every module.

## Not tested
- Real iPhone/browser rendering, live Sabouna endpoint reply, GitHub Pages
  (not published by builder), 20-agent test (parent stage).

## 20-agent test + fixes (2026-12-31, parent stage)
Result: 2 PASS, 3 conditional PASS, 15 FAIL — mostly small/medium real
bugs. All 18 fix groups applied locally (not published):

1. Creepage basis corrected to phase-earth USCD-style: required
   (Um/√3)×specific, Um labelled line-line RMS, basis labelled AR+EN in
   fields/lead/equation/results/Sabouna/README/MODEL_NOTES. New default
   class c: 2,904.937879 mm, margin +79.005549% (provided 5,200 mm =
   62.11 mm/kV phase-earth).
2. #mzCanvas width/height 100%, cached canvas sizes (no clientWidth per
   frame), throttled resize, glow via transform, pointermove/touchmove
   throttled via rAF flag, hero paused off-screen (IntersectionObserver).
3. CSV strictness: strict decimal regex (empty/whitespace/padded fields,
   spaces, leading +, hex/binary, bare dot rejected), exact header after
   BOM/CRLF only, header mismatch refuses whole analysis, 10,000-record
   cap (paste + upload) + 2,000,000-char paste cap, loop max/min (no
   Math.max.apply anywhere), table capped at 200 rows + note, duplicate
   dates warned, empty/header-only explicit messages.
4. Paschen denominator ≤0: explicit bilingual domain error in w2 + KPI
   unit, near-singularity warning, export blocked (no silent null).
5. Sphere-plane η>1 explicit warning; gap defined surface-to-plane;
   geometry-specific validation (b>a/εr coaxial only).
6. Negative bars render below zero line in red (dashboard + modules).
7. Chart units fixed: chart7 both mW, chart9 voltages only + energy
   annotation, dashboard scaled bars labelled with real values + scaling
   disclosed on-chart.
8. CSV regression clipped at true axis crossings, ticks both axes,
   threshold line, slope/R² legend, Arabic axis arrow →, PD axis
   translated, degenerate-state note.
9. Real curves: Paschen Vb vs p·d (log-x, minimum + operating point),
   field profile E(r)/plate/sphere-approx; creepage chart all classes
   a–e + provided + clearance; corona chart loss annotation.
10. Sabouna: Arabic normalization (ال forms), safety before greeting,
    touchmove pupils, local Q/A excluded from remote history, 20 s
    AbortController timeout + send disabled while pending, tan/import/
    export/test word boundaries, bare "hi", honest unavailable on server
    error (no verbatim raw), live A/B/γ in Paschen answer,
    geometry-aware field answer.
11. Couplings disclosed AR+EN in-section; Module 6 got its own
    atmospheric-pressure field (default 101.325 kPa).
12. Module warnings: M3 vs user target + BIL<Up alert; M4 Uin<Up note,
    Uc/Ur≈0.8 reconciliation, MCOV kV RMS, tov_factor validated,
    max(0,…) + Ur formula on page; corona loss formula + fair-weather
    limit + D two-wire definition; M7 non-empty IEC 60270 caveat,
    tanδ/q plausibility flags, pulse energy peak basis q·√2·Vrms
    (14.142136 µJ, PD power 1.414214 mW); M8 Ebd RMS-equivalent, n>1 /
    thickness flags, AC capacitive vs DC resistive grading; M9 divider
    >50 V flag, scaled stored-energy wording.
13. Export complete CSV (bilingual section/key columns: metadata,
    inputs with ids, KPIs, details incl. clearance/corona loss/SF/
    headroom/TOV/Ur/Idis/energy, CSV stats incl. slope/intercept/R²/
    max/mean tanδ, header_ok, rejected line/reason list, duplicates)
    and JSON (timestamp, language, same completeness); blocked on
    Paschen null / invalid header / empty / too-many / zero valid rows
    with explicit status + log; csv_stale renamed
    edited_since_explicit_analysis with results_current=true; export
    status retranslates and clears on invalid; failures logged.
14. Event log: bilingual {ar,en,time} entries re-rendered on toggle,
    date+time stamps, role=log; debounced input-change and CSV-edit
    logs, invalid-input and export-failure logs (no per-keystroke spam).
15. Bilingual completeness: Sabouna placeholder at init, localized unit
    words, bilingual equation captions (64 data-ar / 64 data-en pairs),
    translated CSV rejection reasons, hero caption redraw on toggle
    under reduced motion, select direction/alignment in RTL, phone
    numbers in bdi dir=ltr, langBtn lang attribute, Arabic summary in
    MODEL_NOTES, SYNTHETIC tag on dashboard CSV KPI + Sabouna KPI answer.
16. Accessibility: keyboard-operable CSV upload button, Sabouna Escape
    closes + focus returns + focus input on open, aria-invalid +
    human-readable field names, w10 role=status, forced-colors solid
    text, main landmark + skip link, focus-visible styles, visible CSV
    textarea label, 16 px Sabouna/CSV inputs.
17. YouTube title shortened to 81 chars; CITATION.cff given/family
    names; CODE_OF_CONDUCT contact note added.
18. spec_* min >0, negative creepage margin warning, Peek-loss
    frequency validity note >~60 Hz, human bilingual error names.

## Retest evidence (after fixes, local only)
- `node --check` on all 3 extracted scripts + pure block — OK.
- Node pure-logic: defaults unchanged except creepage 2,904.937879 mm /
  +79.005549% and pulse energy 14.142136 µJ (PD power 1.414214 mW);
  15/15 assertions PASS (strict CSV empty/padded/+/hex/bare-dot
  rejection, duplicates, header refusal, BOM+CRLF accepted, empty,
  header-only, 10,000 cap, Paschen domain null+flag, sphere η=5,
  plate ignores b<a/εr, coaxial b<a error, exact creepage/pulse).
- Headless DOM simulation (390×844): 44/44 assertions PASS, normal and
  reduced-motion — KPI values incl. 2,904.9 / 79.01 / SYNTHETIC tag,
  mzCanvas width unchanged across frames despite clientWidth change
  (no growth leak), Sabouna Arabic quick questions, safety-vs-greeting,
  tan/import false positives gone, local Q/A not in remote history,
  Paschen domain error + export block + failure log, CSV strict/
  duplicate/header/empty UI messages, BIL<Up alert + negative dashboard
  bar, geometry-specific validation, η>1 warning, human error names +
  aria-invalid, complete CSV/JSON export contents, Sabouna
  open-focus/Escape-focus-return, language toggle with log/status
  retranslation, remote server error not shown verbatim, send
  disabled/re-enabled, remote-only history.
- Text checks: Math.max.apply/Math.min.apply 0, csv_stale 0, no API-key
  field/text, no provider name, footer @hd34 + both tel: links present.
- Not tested: real iPhone/browser, live Sabouna endpoint, GitHub Pages
  (still not published — parent publishes after verification).

## Residual fixes (2026-12-31, local only, not published)
1. CSV export: removed inner `csvCell(val)` double-quoting in `row()`;
   `details.creepage_required_all_classes_mm {a..e}` flattened into
   per-class rows `..._mm.a`–`.e` with unit `mm` (other objects would
   JSON-stringify, arrays too) — no `[object Object]`.
2. Invalid-input event log: field/module names now built as AR+EN pairs
   (`fieldLabelPair`/`moduleNamePair`), so the log entry fully
   retranslates on language toggle; error box uses the same pairs.
3. Paschen-minimum unit localized: `kV عند pd=` / `kV at pd=` via `T()`;
   Arabic percent sign `٪` in units (`%`, `% (BIL/Up−1)`, `% over Uph`,
   plus fallback `%`→`٪` in `locUnit`).
4. Regression R² clamped to [0,1] in `linReg` (display, chart, export).
5. Module 4 `uin` label notes comparison with Up from Module 3 (AR+EN).

### Retest evidence
- `node --check` on all 3 extracted scripts + pure block — OK.
- Node extraction harness (actual CSV handler + `csvCell` from file,
  stubbed DOM/download, proper CSV parser parse-back): 24/24 assertions
  PASS — comma/quote values parse back exact with no literal quotes,
  38 rows × 6 columns, per-class creepage rows a–e exact with `mm`,
  no `[object Object]`, bilingual invalid-input log strings fully
  AR / fully EN, `٪` units, M4 label note.
- R² epsilon reproduced raw `1.0000000000000002` (n=5 perfect line)
  and clamped result exactly `1`.
- Not published; parent publishes after verification.
