# LAB 73 — High Voltage & Electrical Insulation Engineering Lab
# مختبر هندسة الجهد العالي والعزل الكهربائي

**المطور مرتضى / Developer Mortada** · Developer: MURTAZA ·
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة: https://murtaza-omr.github.io/lab-high-voltage-insulation/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-high-voltage-insulation
- Unified platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Developer platform / منصة المطور مرتضى: https://murtaza-omr.github.io/

> **⚡ Safety, educational only / سلامة، تعليمي فقط:** not insulation
> design, not HV equipment construction instructions, not a test
> procedure, not a substitute for standards. High voltage kills — stored
> energy can be lethal even after disconnection; real HV work is for
> qualified, authorised personnel only. Simplified/empirical models are
> explicitly labelled in both languages; the built-in CSV sample is
> SYNTHETIC.
> ليس تصميم عزل ولا تعليمات بناء معدات جهد عالٍ ولا إجراء اختبار ولا
> بديلاً عن المواصفات. الجهد العالي قاتل والطاقة المخزنة قد تقتل حتى بعد
> الفصل؛ العمل الحقيقي للمؤهلين والمخوّلين فقط. النماذج المبسّطة/التجريبية
> موسومة صراحة باللغتين، وعيّنة CSV المدمجة اصطناعية SYNTHETIC.

## What it does / ماذا يفعل

Ten interactive modules with live calculations and a prominent 14-KPI
dashboard: (1) electric field & geometry — coaxial / parallel plate /
labelled sphere-plane approximation, utilization factor η, capacitance;
(2) gas breakdown — Paschen curve with labelled air constants and a
labelled educational SF6 factor; (3) insulation coordination — BIL vs
arrester protective level, protective margin and safety factor;
(4) surge arrester — MCOV from system voltage and user earthing factor,
labelled simplified discharge current/energy; (5) creepage (Um/√3 × specific creepage in mm/kV phase-earth,
USCD-style simplified basis, not IEC 60815 design) from an editable
simplified educational pollution-class table and labelled simplified
clearance from Module 3 BIL; (6) corona — Peek's-law onset
gradient/voltage (own atmospheric pressure, D≈two-wire spacing) and
labelled simplified fair-weather corona loss; (7) partial discharge & dielectric
diagnostics — apparent charge, tan δ loss P=ωCV²tanδ, peak-basis pulse
energy q·√2·Vrms, uncalibrated (not IEC 60270);
(8) solid/liquid insulation — dielectric strength, labelled Weibull-like
breakdown-vs-thickness law, two-layer field grading; (9) testing —
educational test-voltage multiple, capacitive divider ratio, stored
energy ½CV² with safety warning; (10) strict CSV analysis of
partial-discharge / tan-delta measurement records (strict decimal
fields, 10,000-record cap, header mismatch refuses analysis, bad rows
rejected with reasons, never silently normalised, SYNTHETIC sample
labelled) with
statistics, PD-vs-voltage regression and CSV/JSON export. Bilingual
Arabic RTL / English LTR, Sabouna AI assistant (local live-data answers +
general questions), event log, Animation System v2 living hero.

عشرة أقسام تفاعلية بحسابات حية ولوحة 14 مؤشراً بارزة: (1) المجال
الكهربائي والهندسة — متحد المحور/صفيحتان/تقريب كرة-مستوى موسوم وعامل
استغلال η وسعة؛ (2) انهيار الغاز — منحنى باشن بثوابت هواء موسومة وعامل
SF6 تعليمي موسوم؛ (3) تنسيق العزل — BIL مقابل مستوى حماية المانعة وهامش
حماية وعامل أمان؛ (4) مانعة الصواعق — MCOV من جهد النظام وعامل تأريض
مدخل وتيار/طاقة تفريغ مبسّطان موسومان؛ (5) زحف (Um/√3×زحف نوعي mm/kV طور-أرض، أساس USCD مبسّط ليس IEC 60815) من
جدول أصناف تلوث تعليمي مبسّط قابل للتحرير وخلوص مبسّط موسوم من BIL القسم 3؛
(6) كورونا — تدرج/جهد بدء بيك (ضغط جوي خاص، D تباعد سلكين تقريبي) وفقد
كورونا مبسّط موسوم للطقس الجيد؛ (7) تفريغ جزئي وتشخيص عازل — شحنة ظاهرية
وفقد tan δ ‏P=ωCV²tanδ وطاقة نبضة على أساس ذروة، غير معاير (ليس IEC 60270)؛ (8) عزل صلب/سائل — قوة عازلة وقانون
انهيار مقابل سمك شبيه بويبول موسوم وتدرج مجال طبقتين؛ (9) اختبار —
مضاعف جهد اختبار تعليمي ونسبة مقسم سعوي وطاقة مخزنة ½CV² مع تحذير
سلامة؛ (10) تحليل CSV صارم لسجلات قياس تفريغ جزئي/tan δ (حقول عشرية صارمة، حد
10,000 سجل، اختلاف الترويسة يرفض التحليل، صفوف سيئة تُرفض مع السبب، بلا
تطبيع صامت، عيّنة اصطناعية موسومة) بإحصاءات وانحدار وتصدير CSV/JSON كامل. ثنائي اللغة عربي RTL/إنجليزي LTR، مساعد صابونة AI
(إجابات محلية من البيانات الحية + أسئلة عامة)، سجل أحداث، أنيميشن v2.

## How to use / طريقة الاستخدام

### English
1. Open the preview link above (works on phone and desktop, no install).
2. Read the safety warning, then the 14 live KPIs at the top — they are
   computed from the defaults (a ~132 kV educational example).
3. Edit any input in Modules 1–10; KPIs, module results and charts update
   immediately. Invalid or out-of-range inputs show an explicit error and
   KPIs display —, never NaN.
4. In Module 10, paste or upload CSV with the exact header
   `date,voltage_kv,pd_pc,tan_delta_pct,capacitance_pf`, or analyse the
   labelled SYNTHETIC sample. Bad rows are listed with rejection reasons.
5. Export results as CSV or JSON from the dashboard. Ask Sabouna AI
   (red sphere) about live KPIs or any module, in Arabic or English.
6. Toggle language with the button in the top bar — everything switches,
   including charts labels and Sabouna.

### العربية
1. افتح رابط المعاينة أعلاه (يعمل على الهاتف والحاسوب، بلا تثبيت).
2. اقرأ تحذير السلامة ثم المؤشرات الأربعة عشر الحية في الأعلى — محسوبة
   من القيم الافتراضية (مثال تعليمي حول 132 kV).
3. عدّل أي مدخل في الأقسام 1–10 وستتحدث المؤشرات والنتائج والرسوم فوراً.
   المدخلات غير الصالحة تعرض خطأ صريحاً والمؤشرات —، أبداً لا NaN.
4. في القسم 10 الصق أو ارفع CSV بالترويسة الدقيقة
   `date,voltage_kv,pd_pc,tan_delta_pct,capacitance_pf` أو حلّل العيّنة
   الاصطناعية الموسومة SYNTHETIC. الصفوف السيئة تُعرض مع سبب الرفض.
5. صدّر النتائج CSV أو JSON من لوحة التحكم. اسأل صابونة AI (الكرة
   الحمراء) عن المؤشرات الحية أو أي قسم، بالعربية أو الإنجليزية.
6. بدّل اللغة من الزر في الشريط العلوي — كل شيء يتبدل بما فيه تسميات
   الرسوم وصابونة.

## Model notes / ملاحظات النموذج

Equations, references and limits: [`docs/MODEL_NOTES.md`](docs/MODEL_NOTES.md).
Test record: [`TEST_LOG.md`](TEST_LOG.md).

## Contact / التواصل

Instagram [@hd34](https://instagram.com/hd34) ·
[+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · MIT License
