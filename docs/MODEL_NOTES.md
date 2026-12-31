# LAB 73 — Model notes / ملاحظات النموذج

المطور مرتضى / Developer Mortada · Developer: MURTAZA

⚡ Educational only — not insulation design, not HV equipment construction
instructions, not a test procedure, not certification. High voltage kills;
stored energy can be lethal after disconnection. Real HV work: qualified,
authorised personnel only, with earthing/discharge/approved procedures.
تعليمي فقط.

## Equations
1. Field & geometry: coaxial `Emax=V/(a·ln(b/a))`, `Eavg=V/(b−a)`,
   utilization `η=Eavg/Emax`, `C′=2πε₀εr/ln(b/a)` (ε₀=8.8541878128e-12 F/m).
   Parallel plate `E=V/d`, η=1. Sphere-plane is a **labelled educational
   approximation** `Emax≈V/r` (isolated sphere), `Eavg=V/gap` — not a
   numerical (FEM) field solution. Gap is sphere-surface-to-plane; eta>1 is
   flagged as approximation breakdown, not a true utilization factor.
   Validation is geometry-specific (b>a and epsr only for coaxial).
   Voltages RMS unless marked peak.
2. Gas breakdown: Paschen `Vb=B·pd/[ln(A·pd)−ln(ln(1+1/γ))]` with
   **labelled air constants** A=15 cm⁻¹·Torr⁻¹, B=365 V/(cm·Torr),
   γ=0.01 (editable); p converted kPa→Torr (×7.50061683). Peak/DC basis.
   Paschen minimum shown from `ln(A·pd)=1+ln(ln(1+1/γ))`. SF6 value =
   user factor (default 2.5) × air Vb — **labelled educational factor**,
   not certified gas data. No electrode-shape/humidity/roughness model;
   not gap design. Domain: denominator ln(A.pd)-ln(ln(1+1/gamma)) must be
   >0; at <=0 there is no valid Vb - explicit bilingual domain error, KPI
   shows -, export is blocked (null Paschen is never silently exported).
   Near-singularity (denominator <0.2) is also flagged. This gas pressure
   is separate from Module 6 corona atmospheric pressure.
3. Insulation coordination (educational): protective margin
   `(BIL/Up−1)·100%`, safety factor `BIL/Up`, required BIL for a target
   margin `Up·(1+margin/100)`. Not IEC 60071 coordination (no statistical
   overvoltage distributions, altitude, ageing, or standard levels).
   Warning compares margin against the user-entered target margin;
   BIL<Up is an explicit alert. BIL also feeds Module 5 clearance.
4. Surge arrester (educational): `Uph=Us/√3`, `TOV=ke·Uph` with user
   earthing factor ke, MCOV margin over Uph, approximate minimum rated
   voltage `Ur≈TOV/TOV-factor` (**simplified user factor**), discharge
   current `I≈max(0,Uin−Up)/Zsurge` and rectangular energy `W≈Up·I·t`
   (**labelled simplified** — no arrester V–I characteristic). Not
   IEC 60099 selection. MCOV is in kV RMS; Ur approx TOV/TOV-factor is
   shown on-page with the educational reconciliation Uc/Ur approx 0.8.
   If Uin<=Up the arrester would not conduct and discharge current is
   zero via the max(0,...) clamp. Us drives Module 6 operating voltage
   and Module 9 test voltage; Uph is the Module 8 comparison.
5. Creepage & clearance: required creepage `(Um/√3) × specific creepage`
   where Um is line-line RMS and the **editable simplified educational
   pollution-class table** (a–e: 22 / 27.8 / 34.7 / 43.3 / 53.7) is in
   **mm/kV phase-earth (USCD-style simplified basis, not IEC 60815
   design** — no profile, diameter, hydrophobicity, or site severity
   study). Provided creepage per kV uses the same phase-earth basis.
   Negative margin is flagged. Clearance `≈BIL(Module 3)/E_design` with
   user design field — **labelled simplified estimate**, not a certified
   clearance table. Default class c: (145/√3)×34.7 = 2,904.9 mm,
   margin +79.0% at 5,200 mm provided.
6. Corona: Peek onset gradient `g0=31·δ·m·(1+0.308/√(δ·r))` kV/cm peak
   (r in cm), `Vc,peak=g0·r·ln(D/r)`, air-density factor
   `δ=(P/101.325)·(298.15/(T+273.15))`. D is approximate two-wire
   spacing. Atmospheric pressure is Module 6's own field (default
   101.325 kPa), separate from Paschen gap-gas pressure; operating
   voltage comes from Module 4 Us; frequency here also feeds Module 7.
   Corona loss (kW/km/phase, above onset only):
   `241e-5·((f+25)/δ)·√(r/D)·(Vop−Vc,rms)²` — **labelled simplified
   empirical** Peek-style expression, fair weather only, zero at/below
   onset, not valid much above ~60 Hz (flagged in-page); single smooth
   conductor, educational model only.
7. PD & dielectric diagnostics: `P=ωCV²tanδ`, `I=ωCV`, mean PD current
   `q·n`, pulse energy `≈q·√2·Vrms` on a **peak-voltage basis**
   (**labelled approximate**; default q=200 pC, V=50 kV RMS → 14.14 µJ,
   PD power 1.414 mW). Frequency comes from Module 6. tan δ entered as
   a ratio in Module 7 and as percent in CSV records (headers say so);
   implausible tan δ/q values are flagged. Educational uncalibrated
   diagnostics — not IEC 60270 calibrated measurement or diagnosis.
8. Solid/liquid insulation: `Vbd=Ebd·d` from user dielectric strength
   (RMS-equivalent basis); thickness law `Ebd(d)=E0·(d0/d)ⁿ` is a
   **labelled Weibull-like empirical** fit, not a material certification.
   Two series layers by D-continuity: `E1=V/(d1+d2·εr1/εr2)`,
   `E2=E1·εr1/εr2` (layer voltages sum to applied V — checked). Layer
   voltage is Module 1 v1; breakdown margin is versus Module 4 Uph.
   Grading assumes AC capacitive division; DC grading is resistive.
   Exponent n>1 and thickness >100 mm are flagged. No
   defect/temperature/moisture model.
9. Testing (educational): `Utest=k·Us/√3` with user multiple k (Us from
   Module 4), capacitive divider ratio `(C1+C2)/C1`, stored energy
   `W=½C(√2·Utest)²` at peak and charge `Q=C·Vpeak`. Divider output
   above 50 V is flagged. Not a test procedure or standard test level;
   stored-energy warning is prominent in-page and scaled to the computed
   energy (small energies are not called lethal).
10. Strict CSV: exact header
    `date,voltage_kv,pd_pc,tan_delta_pct,capacitance_pf` (BOM/CRLF
    tolerated, nothing else); a header mismatch refuses the whole
    analysis (rows excluded from KPIs/export). Numeric fields must match
    a strict decimal pattern — empty/whitespace fields, padded fields,
    spaces inside fields, leading +, hex/binary and bare dots are
    rejected with line + translated reason, **never silently
    normalised**. Valid calendar dates; ranges voltage (0,2000] kV,
    PD [0,1e7] pC, tan δ [0,100] %, capacitance (0,1e7] pF. Cap 10,000
    records (explicit refusal; paste cap 2,000,000 chars, upload 5 MB);
    duplicate dates are warned; empty and header-only files get explicit
    messages; table renders first 200 rows. Built-in 14-row sample is
    **SYNTHETIC**. Statistics: mean/max PD, mean/max tan δ, mean
    capacitance, count above a user PD threshold, least-squares
    PD-vs-voltage regression (slope pC/kV, intercept pC, R²), chart
    clipped at true axis crossings with ticks/threshold/legend.
    Export CSV (bilingual section/key columns) and JSON are complete:
    inputs, lab/developer, timestamp, language, KPIs, details
    (clearance, corona loss, SF/headroom/TOV/Ur/Idis/energy), CSV stats
    incl. slope/intercept/R², header_ok, rejected line/reason list,
    duplicates, synthetic and edited-since-explicit-analysis flags
    (results are always current). Export is blocked on Paschen domain
    error, invalid header, empty/too-many CSV, or zero valid rows.

## References (educational)
Kuffel, Zaengl & Kuffel, *High Voltage Engineering: Fundamentals*;
Naidu & Kamaraju, *High Voltage Engineering*; Peek (1929) corona onset;
Paschen (1889) gas breakdown; IEC 60071, IEC 60815, IEC 60270, IEC 60099
cited as educational references only — this lab does not implement them
as design and grants no certification.

## Limits
No FEM field solution, no breakdown/arc simulation, no insulation,
arrester or clearance design, no HV construction instructions, no test
procedures. Defaults are an educational ~132 kV example, not equipment
specification. Invalid inputs show explicit errors and KPIs display —;
NaN/Infinity are never displayed.
## ملخص عربي — المعادلات والحدود

⚡ تعليمي فقط — ليس تصميم عزل ولا تعليمات بناء معدات جهد عالٍ ولا إجراء اختبار ولا اعتماداً. الجهد العالي قاتل والطاقة المخزنة قد تقتل حتى بعد الفصل؛ العمل الحقيقي للمؤهلين والمخوّلين فقط مع تأريض وتفريغ وإجراءات معتمدة.

1. المجال: متحد المحور Emax=V/(a·ln(b/a)) وη=Eavg/Emax؛ كرة-مستوى تقريب موسوم Emax≈V/r والفجوة من سطح الكرة إلى المستوى، وη>1 انهيار تقريب.
2. باشن: Vb=B·pd/[ln(A·pd)−ln(ln(1+1/γ))] بثوابت حية موسومة؛ المقام ≤0 خطأ نطاق صريح والمؤشر — والتصدير محظور. عامل SF6 تعليمي موسوم.
3. التنسيق: هامش=(BIL/Up−1)×100٪ يقارن بهدف المستخدم، وBIL<Up تنبيه؛ BIL يُستخدم أيضاً لخلوص القسم 5. ليس IEC 60071.
4. المانعة: Uph=Us/√3 وTOV=ke·Uph وUr≈TOV/عامل TOV وUc/Ur≈0.8 تعليمياً؛ I≈max(0,Uin−Up)/Z وUin≤Up يعني لا توصيل. MCOV بوحدة kV RMS. ليس IEC 60099.
5. الزحف: المطلوب=(Um/√3)×زحف نوعي بوحدة mm/kV طور-أرض (أساس USCD مبسّط، ليس تصميم IEC 60815)، وUm خط-خط RMS؛ الخلوص≈BIL القسم 3/E تصميمية مبسّط موسوم.
6. كورونا بيك: g0=31δm(1+0.308/√(δr)) وD تباعد سلكين تقريبي وضغط جوي خاص بالقسم 6 وجهد تشغيل من Us القسم 4؛ الفقد صيغة بيك مبسّطة موسومة للطقس الجيد فقط ولا تصلح فوق ~60 Hz.
7. تفريغ جزئي/tan δ: P=ωCV²tanδ وطاقة نبضة≈q·√2·Vrms على أساس ذروة؛ التردد من القسم 6؛ تشخيص تعليمي غير معاير، ليس IEC 60270.
8. عزل صلب: Vbd=Ebd·d بقيم مكافئ RMS وقانون سمك موسوم وطبقتان بتدرج سعوي AC لجهد v1 القسم 1 (DC مقاومي) وهامش مقابل Uph القسم 4.
9. اختبار: Utest=k·Us/√3 من القسم 4 ومقسم سعوي (خرج>50V يُعلَّم) وطاقة مخزنة ½CV² عند الذروة بتحذير متناسب مع الحجم.
10. CSV صارم: ترويسة دقيقة وحقول عشرية بلا فراغات أو + أو hex، حد 10,000 سجل، اختلاف الترويسة يرفض التحليل، تواريخ مكررة تُحذَّر، العيّنة اصطناعية SYNTHETIC، وتصدير CSV/JSON كامل يُحظر عند خطأ باشن/ترويسة/لا سجلات صالحة.

حدود عامة: لا حل مجال عددي (FEM)، لا محاكاة انهيار/قوس، لا تصميم عزل أو مانعة أو خلوص، لا تعليمات بناء معدات جهد عالٍ، لا إجراءات اختبار. القيم الافتراضية مثال تعليمي حول 132 kV لا مواصفة معدات. المدخلات غير الصالحة تُعرض صراحة والمؤشرات —، ولا تُعرض NaN/Infinity أبداً.
