# LAB 73 — Publish notes (parent finalizes after live verification)

المطور مرتضى / Developer Mortada · MURTAZA ENGINEERING & TECHNOLOGY LABS
Repo: `lab-high-voltage-insulation`
Preview: https://murtaza-omr.github.io/lab-high-voltage-insulation/
Folder: `2026-12-31-1000-lab-high-voltage-insulation` (built locally, NOT published by builder)

## Verified default KPIs (Node pure-logic run + independent Python calc — identical)
Defaults: coaxial V=76.21 kV RMS, a=15 mm, b=60 mm, εr=2.3 · air
101.325 kPa, gap 1 cm, Paschen A=15/B=365/γ=0.01, SF6 factor 2.5 ·
BIL 650 kV / Up 280 kV peak · Us=132 kV, ke=1.4, MCOV 84 kV ·
Um=145 kV line-line RMS, pollution class c (34.7 mm/kV phase-earth,
USCD-style simplified), provided creepage 5,200 mm ·
conductor r=1.5 cm, D=400 cm (two-wire approx.), m=0.85, corona air
101.325 kPa (own field), 25 °C, 50 Hz · C=500 pF,
V=50 kV, tan δ=0.005 · layers 5 mm εr2.3 + 5 mm εr4.5 ·
test k=2, Ctest=2 nF.

| # | KPI | Exact value | Displayed |
|---|---|---|---|
| 1 | Max field Emax (coaxial) | 36.649263 kV/cm RMS (Eavg 16.935556, C′ 92.299846 pF/m) | 36.65 |
| 2 | Field utilization η | 0.462098 | 0.462 |
| 3 | Paschen breakdown, air | 35.509333 kV peak (p·d 760.0 Torr·cm, min ≈0.305 kV) | 35.51 |
| 4 | SF6 estimate (labelled educational ×2.5) | 88.773333 kV peak | 88.77 |
| 5 | Protective margin | 132.142857 % (SF 2.321429, BIL req. @20% = 336 kV) | 132.1 |
| 6 | MCOV margin | 10.221415 % (Uph 76.210236 kV, TOV 106.694330 kV) | 10.2 |
| 7 | Required creepage | 2,904.937879 mm ((145/√3) × 34.7, phase-earth USCD-style) | 2,904.9 |
| 8 | Creepage margin | 79.005549 % (provided 5,200 mm = 62.11 mm/kV phase-earth; clearance simplified 1.300 m) | 79.01 |
| 9 | Corona onset (Peek) | 195.380857 kV RMS phase (g0 32.976523 kV/cm peak, loss 0) | 195.4 |
| 10 | Corona onset/operating | 2.563709 × | 2.56 |
| 11 | Dielectric loss tan δ | 1.963495 W (I 7.853982 mA) | 1.963 |
| 12 | Layer-1 field | 10.086618 kV/mm RMS (layer-2 5.155382; 50.433+25.777=76.21 kV) | 10.09 |
| 13 | Stored energy at test | 46.464000 J (Utest 152.420471 kV RMS, divider 1001:1) | 46.5 |
| 14 | CSV mean PD (SYNTHETIC) | 451.785714 pC | 451.8 |

SYNTHETIC CSV sample (14 rows, 2026-12-01→14, voltage 20→85 kV):
mean PD 451.785714 pC, max PD 1,248 pC, mean tan δ 0.528571 %,
max tan δ 0.86 %, mean capacitance 500.357143 pF, 5 records above
500 pC threshold, PD-vs-voltage regression slope 17.979341 pC/kV,
intercept −492.129670 pC, R² 0.915942.

Pulse energy (peak basis q·√2·Vrms): 14.142136 µJ, PD power 1.414214 mW
(not a KPI card; Module 7 result).

## X post (265 chars, ≤280)
LAB 73 ⚡ مختبر هندسة الجهد العالي والعزل الكهربائي: مجال واستغلال، باشن، تنسيق عزل، مانعة، زحف وخلوص، كورونا بيك، تفريغ جزئي وtan δ، عزل صلب، طاقة مخزنة، CSV صارم. تعليمي — نماذج مبسّطة موسومة. المطور مرتضى https://murtaza-omr.github.io/lab-high-voltage-insulation/

## YouTube title
LAB 73 | High Voltage & Insulation Lab — مختبر الجهد العالي والعزل | المطور مرتضى

## YouTube description draft
مختبر هندسة الجهد العالي والعزل الكهربائي (LAB 73) — عشرة أقسام تفاعلية بحسابات حية: المجال الكهربائي والهندسة، انهيار الغاز باشن، تنسيق العزل، مانعة الصواعق، الزحف والخلوص، كورونا بيك، التفريغ الجزئي وtan δ، العزل الصلب/السائل وتدرج المجال، جهد الاختبار والطاقة المخزنة، وCSV صارم لقياسات التفريغ الجزئي. تعليمي فقط مع تحذير سلامة — نماذج مبسّطة موسومة، ليس تصميم عزل ولا تعليمات بناء معدات جهد عالٍ.
المعاينة: https://murtaza-omr.github.io/lab-high-voltage-insulation/
المستودع: https://github.com/Murtaza-omr/lab-high-voltage-insulation
منصة المطور مرتضى: https://murtaza-omr.github.io/
تواصل: إنستغرام https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada

High Voltage & Electrical Insulation Engineering Lab (LAB 73) — ten interactive modules with live calculations: electric field & geometry, Paschen gas breakdown, insulation coordination, surge arrester, creepage & clearances, Peek corona, partial discharge & tan δ, solid/liquid insulation & field grading, test voltage & stored energy, strict PD CSV. Educational only with HV safety warning — simplified models labelled, not insulation design or HV construction instructions.
Preview: https://murtaza-omr.github.io/lab-high-voltage-insulation/
Repository: https://github.com/Murtaza-omr/lab-high-voltage-insulation
Mortada Platform: https://murtaza-omr.github.io/
Contact: Instagram https://instagram.com/hd34 (@hd34) · +17633422732 · +447576061496
المطور مرتضى / Developer Mortada
#الجهد_العالي #عزل_كهربائي #هندسة #HighVoltage #Insulation #Engineering #PowerEngineering

## Video generation (make_cartoon.py; field choices: drone/security/python/ai/computer → computer)
```bash
python3 ~/workspace/daily-projects/youtube/make_cartoon.py \
  --slug lab-high-voltage-insulation \
  --name "LAB 73 High Voltage and Electrical Insulation Engineering Lab" \
  --what "Electric field and utilization, Paschen gas breakdown, insulation coordination protective margin, surge arrester MCOV, creepage and clearance, Peek corona onset, partial discharge and tan delta loss, layered insulation field grading, test voltage and stored energy, strict PD CSV" \
  --how "Open the preview link, read the safety warning, edit any input in the ten modules and watch the 14 live KPIs and charts update, analyse the labelled synthetic CSV sample or your own file, then export CSV or JSON" \
  --field computer \
  --arabic "مختبر هندسة الجهد العالي والعزل الكهربائي"
```

## GitHub profile card snippet
```html
<a href="https://murtaza-omr.github.io/lab-high-voltage-insulation/">
  <strong>LAB 73 — High Voltage &amp; Electrical Insulation</strong><br>
  مختبر هندسة الجهد العالي والعزل الكهربائي · المطور مرتضى / Developer Mortada
</a>
```

## Integration reminders for parent (not done by builder)
- Publish repo + Pages, verify live, update unified platform (73/73), Mortada
  Platform, GitHub profile card, LABS_SCHEDULE, LOG, X queue/post, YouTube queue/video.
- 20-agent test: run by parent (2 PASS, 3 conditional PASS, 15 FAIL);
  all listed fixes applied and retested locally — see TEST_LOG.md.
