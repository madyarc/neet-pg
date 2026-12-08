# General Medicine — data sources and verification log

Clinical classifications and targets only from named, dated guidelines or society statements, quoted from open texts
(or from open papers that report them, named on the page). Two independent sources per fact, or the single source named
on the page. No doses unless an open guideline states them.

## 01 Cardiology: heart failure, valves and endocarditis, IHD and ACS — `cardiology/heart-failure.html`, `cardiology/valves-endocarditis.html`, `cardiology/ihd-acs.html`

- Fact sheet `sources-local/facts/fill-g01.md` (573 quotes, script-checked against `sources-local/modern/fill-g01/`,
  downloads 2026-11-24; Part E lists the review fixes, E9 the items left out for want of a second source).
- Sources: StatPearls abstracts; NCBI BioC full texts; Wikipedia (wikitext grepped for OpenStax/Boundless: none).
- Guideline texts were not open (OUP/AHA/Wiley 403): ESC 2021 HF and 2023 update, ESC 2023 ACS, ESC valve and
  endocarditis guidelines, ACC/AHA/HFSA 2022, AHA Jones 2015, Duke-ISCVID 2023. Quoted through PMC10704008, PMC8420965,
  PMC5911656, PMC5346434, PMC11355459, PMC13203618, PMC11317809, PMC12787086, PMC8970581 and CSI 2017 STEMI statement
  (PMC5388060, open).
- Labels: natriuretic-peptide cut-offs = ESC 2016 (via a 2019 review; a 2022 review agrees); LDL goals = ESC/EAS 2019,
  kept in the 2025 update; door-to-needle/door-to-balloon = ACC/AHA via Wikipedia, no year; thrombolysis
  contraindications = CSI 2017 Table 11 vs Wikipedia (White & Van de Werf 1998), disagreements shown.
- Contested, shown: HFrEF ≤40 vs <40; rheumatic fever latency; CRP threshold wording; low-salt diet (guideline vs 2024
  meta-analysis); ARNI sequencing; rheumatic fever after skin infection; papillary-muscle and free-wall rupture rates;
  Dressler timing; digoxin's pathognomonic arrhythmia.
- Colours: tokens reused with their meanings; vessels coloured by structure (pulmonary artery = artery colour),
  oxygenation shown by labels and arrow style. No new tokens.
- Independent review 2026-11-24, fixed: ACS picker now decides by ECG and troponin before pain pattern (safety);
  reperfusion helper beyond 24 h; full CSI 2017 thrombolysis list; ESC 2016 named; BNP rounding; skin-infection
  disagreement; rule-6 labels; vessel colours; Duke and Jones examples; IE culture rules; attributions; layout.

## 02 Diabetes mellitus — `endocrine/diabetes-types-pathogenesis.html`, `endocrine/complications-emergencies.html`, `endocrine/diabetes-treatment.html`

- Fact sheet `sources-local/facts/fill-g02.md` (588 quotes, script-checked against `sources-local/modern/fill-g02/`;
  downloads 2026-11-26; Part D = review fixes 2026-11-26; ADA-REPLACE sections R-A, R-B, R-C and R-D = the 2026-12-08 replacement and its review fixes).
- **ADA Standards of Care in Diabetes—2026 removed on 2026-12-08** (owner decision): its PMC pages forbid text and data mining and machine learning. All its files and quotes are deleted; the pages use open sources only. ADA statements appear only "as reported by" an open source (StatPearls, Wikipedia, 2026 papers).
- Guidelines and sources (open), with licence:
  - RSSDI-ESI Clinical Practice Recommendations for T2DM 2020 (PMC7328526): CC BY-NC-SA 4.0. WHO *Classification of diabetes mellitus* 2019 (iris.who.int, handle 10665/325182): CC BY-NC-SA 3.0 IGO; WHO 2006 and 2011 reports (quoted).
  - KDIGO 2024 CKD and KDIGO 2022 diabetes-in-CKD (kdigo.org PDFs): CC BY-NC-ND, facts quoted only. AIOS diabetic retinopathy screening guidelines India 2021 (PMC7942107): CC BY-NC-SA 4.0.
  - 2024 hyperglycaemic crises consensus (ADA/EASD/JBDS/AACE/DTS): quoted from the Diabetologia copy PMC11343900 (CC BY 4.0). The Diabetes Care copy PMC11272983 (licence: "educational and not for profit, and the work is not altered") was deleted and its 46 quotes re-keyed to the Diabetologia copy.
  - ADA/EASD consensus on type 1 diabetes 2026, Diabetologia (PMC13830583): CC BY 4.0 (hypoglycaemia treatment, glucagon, AID). Diabetology International 2025 HHS cohort study (PMC12532513): CC BY 4.0; it quotes the 2024 criteria (effective osmolality >300 or total >320 mOsm/kg; mixed DKA/HHS with glucose ≥600), which the 2024 report prints only in a figure. Front Immunol 2019 DPP-4 inhibitor and bullous pemphigoid review (PMC6593303): CC BY.
  - 2009 ADA hyperglycaemic crises consensus (PMC2699725): CC BY-NC-ND. JBDS 2023 HHS guideline (PMC10107355): CC BY-NC. Open reviews (CC BY or CC BY-NC): PMC13284666, PMC12547648, PMC13331110, PMC13730651, PMC10887081, PMC13741813, PMC11374140; PMC12639725: CC BY-NC-ND. StatPearls (NCBI Bookshelf; no licence line in the saved chapter texts; short quotes and facts only).
  - **Diabetes Care copies with the wording "Readers may use this article as long as the work is properly cited, the use is educational and not for profit, and the work is not altered"** (no text-mining or machine-learning line; short quotes of facts only): ADA 2017 neuropathy position statement (PMC6977405), international consensus on time in range 2019 (PMC6973648), ADA/KDIGO 2022 consensus on diabetes in CKD (PMC9870667).
  - **ADA/EASD 2022 consensus on hyperglycaemia in type 2 diabetes (Diabetologia, PMC9510507): no longer used.** Its PMC licence is not Creative Commons (© ADA and EASD; PMC Open Access Subset permission "granted for the duration of the World Health Organization (WHO) declaration of COVID-19 as a global pandemic"). On 2026-12-08 every statement it supported was re-keyed to RSSDI-ESI 2020, KDIGO 2022/2024, StatPearls or CC BY papers, or dropped (efficacy rankings, glargine/degludec CV safety, linagliptin albuminuria, "under 40 combination", and the HbA1c >10% insulin threshold; RSSDI's >9% stays). The saved copy is deleted.
- Edition changes shown: DKA glucose >250 → ≥200 or known diabetes; β-hydroxybutyrate ≥3.0; HHS effective osmolality >320 → >300 or total >320 (2024 criteria as quoted by a 2025 study, PMC12532513; the page has no urea input and applies 300 to the effective value); insulin held until K >3.3 (2009) → >3.5 (2024); bicarbonate if pH <6.9 → <7.0; pH 7.25 mild (2009) → moderate (2024), the 2009 gap at 7.24 counted as moderate (stated). Doses are the consensus reports' adult doses, attributed; paediatric management not covered.
- Contested, shown: HHS osmolality (effective >300 vs total >320 vs JBDS ≥320); hypoglycaemia carbohydrate 15 g (2026 consensus) vs 15–20 g (RSSDI-ESI 2020); insulin start HbA1c >10% (2022 consensus) vs >9% (RSSDI-ESI 2020); pancreatitis with GLP-1 RA (KDIGO 2022 meta-analysis: no increase; KDIGO 2022 contraindication with a history); metformin eGFR steps (KDIGO vs RSSDI); sulfonylurea CV risk; UACR at 300 (KDIGO A2, RSSDI macroalbuminuria above 300); NPH peak (4–10 h across sources); twin concordance; pioglitazone hypoglycaemia; 2009 HHS bicarbonate; Somogyi effect ("contested"); necrobiosis lipoidica association; LADA (ADA type 1 vs WHO hybrid).
- Safety statements restored 2026-12-08 from open sources after the independent review: glucagon for people who cannot take food by mouth (IM, SC or intranasal), ready-to-inject or nasal preference, calling emergency services, AID 5–10 g, reviewing the plan after level 2/3 episodes, prescribing glucagon; SGLT2 inhibitor continued below eGFR 20 (KDIGO 2022, 2024); DPP-4 inhibitor not with a GLP-1 RA (KDIGO 2022), saxagliptin and alogliptin and heart failure, bullous pemphigoid; metformin eGFR monitoring and dose steps (KDIGO 2022); ABI and claudication history (RSSDI-ESI 2020); statin intensity table as printed (RSSDI-ESI 2020); kidney screening at diagnosis and yearly, ACR two-of-three confirmation (RSSDI-ESI 2020); ACEi/ARB "highest approved dose that is tolerated" (KDIGO 2022).
- Still left out (no saved open source): aspirin dose, LDL goals below 100 mg/dL (<70, <55), DRS vision-loss percentages, adrenergic threshold of 70 mg/dL, "type 1 screening from 5 years" for kidney, DQB1*0602, teplizumab trial detail, C-peptide testing rules and the 200–600 reading, glargine and degludec CV-safety trials, insulin or other efficacy rankings from the 2022 consensus (replaced by StatPearls, KDIGO 2022 and RSSDI-ESI 2020 statements).
- Not covered (not open or not sourced): India prevalence and economic burden (ICMR-INDIAB); Wagner/SINBAD foot grades; Mogensen stages; most drug interactions.
- Existing med.css tokens only. Calculators hand-checked (4 presets × 2 editions), severity boundaries in both editions,
  all 512 drug-picker combinations free of contradictions.
- Independent review 2026-11-26, fixed: garbled criteria note; severity per edition; drug-picker HF/kidney conflicts;
  tirzepatide row; metformin eGFR thresholds; adult-dose labels; UACR 300; hypoglycaemia alert value; anion-gap wording;
  added GLP-1 RA aspiration, skin lesions, dawn vs Somogyi (the ADA-based LDL goals, teplizumab and ADA recommendation items of that review were removed on 2026-12-08 with ADA 2026).
- Independent review 2026-12-08 (ADA-REPLACE), fixed: HHS effective osmolality cut-off; dropped safety statements restored (above); licences of PMC9510507, the Diabetes Care copies and the CC sources described exactly; leftover ADA mentions removed.

## 03 Hypertension — `cardiology/hypertension-classification-causes.html`, `cardiology/hypertension-treatment-emergencies.html`

- Fact sheet `sources-local/facts/fill-g03.md` (380 quotes, script-checked against `sources-local/modern/fill-g03/`,
  downloads 2026-12-07; the last block = review fixes).
- 03a classification and causes: ESH 2023 (J Hypertens 2023;41:1874), ISH 2020 (J Hypertens 2020;38:982) and WHO 2021
  (pharmacological treatment) as full texts; China 2024 (Chin Med J) and Hypertension Canada 2025 (CMAJ) as open papers;
  the 2025 AHA/ACC guideline (and its 2017 predecessor) and the ESC 2024 guideline only through open papers (their own
  texts are not open to this download), so the pages say "as summarised in open papers"; a 2020 retinopathy review;
  a 2025 systematic review of Indian studies (NFHS-5 quoted as that review reports it) and the IHCI baseline survey
  (J Hum Hypertens 2025); StatPearls abstracts; Wikipedia (current wikitext checked).
- 03b work-up, treatment and emergencies: the same guideline set; IHCI protocol papers (Glob Heart 2024, BMC Public
  Health 2025, BMJ Open 2025). Only the IHCI protocol doses are shown; the ESH 2023 IV doses are not (onset, duration and
  contraindications only).
- Independence: ESH, ISH and WHO are three separate bodies. Papers that only repeat one guideline count as one source
  with it. All StatPearls abstracts = one source; all Wikipedia = one source. Masked hypertension redirects to White
  coat hypertension (counted once). Salt to sodium uses ESH's equivalence (2.0 g sodium = 5.0 g salt).
  No OpenStax, Lumen or Boundless text in any download (grepped).
- Excluded: ISH 2020 tables (images, so no ISH grade table); ESH recommendation boxes; BUN (first build; added in the gap fill below); NFHS-5 official fact sheet (404, not seen); ICMR-INDIAB hypertension figures; ARR cut-offs (differ by assay);
  OSA and thyroid screening tests; AHA/ACC 2017 emergency table and stroke thresholds (only via China 2024's citation);
  Liddle and other monogenic forms (first build; added in the gap fill below).
- One-source items are attributed on the pages (ESH 2023, China 2024, Wikipedia, a 2020 review).
- Disagreements shown: threshold 140/90 (ESH, ESC, ISH, WHO) vs 130/80 (ACC/AHA, Hypertension Canada); category
  tables; start and target by guideline; "urgency" (kept by ESH and ISH, renamed severe hypertension by 2025 AHA/ACC,
  dropped by ESC 2024); emergency BP fall (ESH per scenario, MAP -20 to 25 %, vs China 2024/ACC 2017 SBP -25 % in the
  first hour vs Wikipedia MAP -25 % in 8 h); eclampsia target; dissection target; early-onset age (<40 vs <30);
  Keith–Wagener–Barker grades 3–4 wording; primary aldosteronism screening (selected vs all patients).
- Not covered: paediatric hypertension; IV drug doses. (Genetic basis and BUN were added in the gap fill below.)
- Existing med.css tokens only. Pages browser-tested (desktop, phone, light, dark).
- Independent review 2026-12-07, fixed: pressure-time chart (no dip; 25 % floor dashed; own chip, not under malignant or
  encephalopathy); DHP-CCB has no contraindications in ESH Table 15 (cautious use only) and non-DHP-CCB P-gp/CYP3A4
  co-medication is one; IHCI baseline is 2018–19, 24.1 % of 29,227 adults aged 18–69 (52.4 % aware, 40.8 % treated,
  14.5 % controlled; the 18.0/44.7/13.3/7.9 % figures are NFHS-4); NFHS-5 given as about 24 % of men and 21 % of women
  with raised BP, via a review, official sheet not seen; ESH 2023 target <140/80 first, then 120–129/70–79 if tolerated;
  ESH urgency starts at grade 3 without acute organ damage; ischaemic stroke (no lowering below 220/120 in 72 h);
  Hypertension Canada 2025 drug start (≥140/90, or SBP 130–139 at high risk); primary aldosteronism screening (2025
  AHA/ACC via review; China 2024); ACE inhibitor and ARB side-effect wording; beta-blocker role; coarctation
  attribution; mechanism box order; epidemiology axis labels; duplicate SVG ids; IHCI schematic legible on a phone.

### Gap fill 2026-12-07 (GM8.1 genetic basis, GM8.12 BUN)

- Fact sheet `sources-local/facts/fill-g03.md`, blocks "GAP FILL (2026-12-07)" and "GAP FILL REVIEW FIX (2026-12-07)"
  (492 quotes in all, script-checked against `sources-local/modern/fill-g03/`). Page 03a gets "The genetic basis"; page
  03b gets the BUN chip, the BUN:creatinine calculator and a "Does the guideline list urea?" table.
- New sources, genetics: Wikipedia (Essential hypertension, Secondary hypertension, Liddle's syndrome, Apparent
  mineralocorticoid excess, Glucocorticoid remediable aldosteronism, Pseudohypoaldosteronism, CAH and its 11β- and
  17α-hydroxylase forms, Hyperaldosteronism; current wikitext); StatPearls abstracts (Liddle, CAH, 17-hydroxylase
  deficiency, primary hyperaldosteronism); PMC13692846 (2026 review, genetic polymorphisms in Indian populations, CC BY-NC-ND:
  used only for facts, sentences reworded, nothing copied); PMC11706600 (China 2024 monogenic definition and testing);
  PMC9892546 (Yonsei Med J 2023, monogenic hypertension in children, CC BY-NC); PMC7868374 (Front Pediatr 2020,
  monogenic forms with hypokalaemia, CC BY); ESH 2023 Table 14 (12 forms, checked cell by cell in review).
- New sources, BUN: Wikipedia (Blood urea nitrogen, Azotemia, Assessment of kidney function); StatPearls abstracts
  (Azotemia, marked "(Archived)" in its title, and Renal function tests); PMC13573689 (2026 meta-analysis of the blood
  urea-to-creatinine ratio, CC BY); 7th Brazilian Guideline of Arterial Hypertension 2016 (PMC5319463, PMC5319460, CC BY);
  National Heart Foundation of Australia 2016; MoHFW Standard Treatment Guidelines, Hypertension, 2016 (full and quick
  reference); ICMR-DHR Standard Treatment Workflow, Hypertension in adults, May 2026.
- Independence, genetics: heritability and polygenic nature = ESH 2023 + a 2026 review (+ Wikipedia). Monogenic list =
  ESH 2023 Table 14 + China 2024 + Wikipedia per condition + StatPearls abstracts; inheritance has second sources
  (Yonsei 2023, Front Pediatr 2020). Wikipedia counts as one source. Only PASNA inheritance is not in the saved sources;
  the page says so. CACNA1D has no saved location quote, so its box on the drawing is schematic.
- Which guidelines list urea: only the National Heart Foundation of Australia 2016 ("Serum urea, electrolytes and
  creatinine (with estimation of GFR)", initial tests for all patients). MoHFW 2016 asks for unspecified "renal function
  tests" at CHC level; ICMR-DHR 2026 lists serum creatinine; ESH 2023, ISH 2020, WHO 2021 and Brazil 2016 list creatinine
  or eGFR (Brazil mentions urea only as a clue to parenchymal kidney disease). The saved texts of China 2024 and
  Hypertension Canada 2025 do not mention urea (the page says only that).
- Not reachable: NICE NG136 (HTTP 403), Indian Guidelines on Hypertension IV 2019 (no open full text), JNC 7 and Handler
  2008 (not open in PMC), StatPearls full text (reCAPTCHA or 500; abstracts only). StatPearls has no abstracts for Gordon
  syndrome, apparent mineralocorticoid excess or GRA, so those rest on ESH Table 14, the two reviews and Wikipedia.
- Disagreements shown: most common monogenic form = Liddle (China 2024) vs GRA "appears to be" (Wikipedia, citing a 2004
  paper); Gordon syndrome dominant (Yonsei 2023) vs recessive KLHL3 forms also described (Wikipedia). BUN:Cr cut-offs:
  prerenal >20 = Wikipedia + the 2026 meta-analysis; renal <15, normal 15 and post-renal >15 = Wikipedia only (named as such);
  Wikipedia's own "BUN>12*creatinine" for prerenal azotemia disagrees with its >20 and is not on the page. The meta-analysis
  calls the ratio of limited accuracy (protein intake, catabolism, GI bleeding).
- Independent review 2026-12-07 (19 findings), fixed: GRA drawn in the zona fasciculata (ACTH-driven hybrid gene), not the
  glomerulosa; the BUN calculator reads a pattern only when BUN is above 21 mg/dL (otherwise "BUN not raised"); China 2024
  and Canada 2025 no longer said to use creatinine with eGFR; MoHFW row "Not by name"; inheritance second sources for
  Gordon, FH-II/III/IV, Geller, GRA and AME; "every form with a renin value has low renin"; heritability caveat sentence
  with no source removed; PMC13692846 sentences reworded (CC BY-NC-ND); double full stop and label overlap in the drawing.

## 04 Pneumonia — `respiratory/pneumonia-types-causes.html`, `respiratory/pneumonia-tests.html`, `respiratory/pneumonia-management.html`

- Fact sheet `sources-local/facts/fill-g04.md` (440 quotes, script-checked against `sources-local/modern/fill-g04/`,
  downloads 2026-12-07; the last block = review fixes). Skill items (GM3.4, 3.5, 3.8, 3.10, 3.12, 3.20, 3.22) skipped.
- 04a types and causes: ICMR *Treatment Guidelines for Antimicrobial Use in Common Syndromes* 2019 (CAP case definition,
  aetiology, HAP/VAP, empyema); IDSA/ATS HAP/VAP 2016; ATS/IDSA CAP 2019 (HCAP abandoned, MRSA and Pseudomonas risk
  factors, no routine anaerobic cover for aspiration unless abscess or empyema); BTS CAP 2009; open reviews (pleural
  infection 2023, lung abscess 2015, aspiration pneumonia 2022, pneumonia radiology 2010, CAP in Asia 2014, physiology of
  pneumonia 2018); PMC8409273 (2022, lobar stages, second source); PMC13707430 (2026, PCP and CD4, CC BY); PMC12552285
  (CMV); StatPearls abstracts; Wikipedia (current wikitext).
- 04b tests: ATS/IDSA 2019, BTS 2009, ICMR 2019, IDSA/ATS 2016; Light's criteria from a 2018 Clin Biochem Rev review
  and Wikipedia; pleural thresholds from the 2023 review and ICMR 2019; ABG ranges and rules from Wikipedia plus
  PMC2936733 (Indian J Anaesth 2010, CC BY: Winter's formula, A-a gradient) and the University of Washington MED610 ABG
  primer; a 2025 ABG teaching study; BHIVA/BASHH/BIA adult HIV testing guideline 2020 (pneumonia as an indicator
  condition); StatPearls abstracts; Wikipedia.
- 04c management: BTS 2009 (CURB-65 and CRB-65, antibiotics by severity, critical-care indications); ATS/IDSA 2019 (PSI
  preferred, 2007 major and minor criteria, regimen tables read from HTML, duration); PSI points and classes from a 2008
  emergency-department review (PMC7135093, second source) and Wikipedia; Saudi Thoracic Society CAP guideline 2025 (PSI
  urea in mmol/L); BTS oxygen guideline 2017; ICMR 2019 (tables 4.2 and 10.8 read from the layout PDF); IDSA/ATS 2016;
  CDC Isolation Precautions (2007, Appendix A web table); ACIP PCV21 2024 (MMWR), ACIP influenza 2024-25 (MMWR), CDC
  pneumococcal pages (25 Feb and 8 May 2026); MoHFW National Operational Guidelines for PCV Introduction 2017 (UIP:
  6 weeks, 14 weeks, 9 months); PMC12609742 (second source).
- Independence: BTS 2009 and the BTS 2017 oxygen guideline are one body; ATS and IDSA co-publish the 2016 and 2019
  guidelines but each is counted as one source; Wikipedia counts as one source for all its articles, and Wikipedia
  sentences that copy IDSA wording are not independent of IDSA. All StatPearls abstracts = one source. The 2007
  CDC guideline and its web table are one source.
- Excluded: Wikipedia "Acid–base homeostasis" (cites Boundless and OpenStax; none of its quotes used). All other
  downloads and wikitext grepped for openstax, cnx, lumen, boundless: no hit (the only "lumen" hit is the anatomical word
  in PMC8409273).
- One-source items are attributed on the pages: blood-culture contaminant rule (Wikipedia); pleural phases (one 2023
  review); normal A-a gradient (age + 10)/4 (Wikipedia, shown only breathing air); Mantoux cut-offs (Wikipedia); the
  lobar-stage sentences on the first 24 h, grey hepatization and resolution (Wikipedia). Isolation is CDC (US) guidance;
  no Indian isolation table was found. No Indian national adult pneumococcal or influenza schedule was found in MoHFW,
  NCDC, ICMR or open journals, so only the UIP PCV schedule for infants is shown.
- Disagreements shown: sputum and blood cultures and urinary antigens (ATS/IDSA 2019 vs BTS 2009 vs ICMR 2019 vs
  IDSA/ATS 2016); parapneumonic pH below 7.20 (most sources) vs below 7.0 (ICMR 2019); PSI vs CURB-65 as the preferred
  score (ATS/IDSA 2019 prefers PSI); empirical regimens by guideline; PSI respiratory rate "30 or more" (2008 review text)
  vs ">30" (its table and Wikipedia).
- Not covered: skill items.
- Independent review 2026-12-07 (30 findings, item 29 left alone), fixed. Changed facts: PSI class II is 70 or below,
  III 71-90, IV 91-130, V above 130 (Wikipedia's "<70" is a typo; class I and no-score bar fixed); PCP and HIV: CD4 below
  200 (not 400); hospital-acquired pneumonia cards now say every empiric HAP regimen covers S. aureus and
  P. aeruginosa/other gram-negative bacilli (IDSA/ATS 2016 strong recommendation), and the ICMR alternative is a
  carbapenem plus amikacin or colistin/polymyxin B where carbapenem resistance exceeds 20 %; BTS 2009 positions on
  sputum culture and urinary antigens corrected; TB isolation stops only when infectious TB is negligible and either
  another diagnosis explains the illness or three AFB smears are negative; ABG normal-pH branches (compensated
  metabolic alkalosis, respiratory alkalosis, no false "compensated") and Winter's formula at PaCO2 40 fixed; the
  classifier no longer changes the intubation time (onset before intubation is not VAP); ventilation indications added
  (BTS 2009 critical-care list); BTS CURB-65 bands and derivation mortality; leukopenia label; durations (ATS 5 days
  minimum with clinical stability, IDSA/ATS 2016 7 days); A-a age-based normal only breathing air; HIV test wording;
  MoHFW wording on S. pneumoniae in children; CMV wording. New second sources: PMC7135093, PMC12609742, PMC2936733,
  Washington ABG primer, PMC8409273, BHIVA 2020, PMC12552285, PMC13707430. Drawings and layout: phone SVG text size,
  fibrin legend and X-ray schematic, results grid on phones, nested paragraph. Not changed: at FiO2 1.0 the Washington
  primer takes R as 1 while the A-a calculator keeps PaCO2/0.8; the site-wide --mark and --clin colours.

## 05 Fever and febrile syndromes — `infectious/fever-mechanisms-causes.html`, `infectious/acute-febrile-illness-sepsis.html`, `infectious/fever-unknown-origin.html`

- Fact sheet `sources-local/facts/fill-g05.md` (457 quotes, script-checked against `sources-local/modern/fill-g05/`,
  downloads 2026-12-07; the last block = review fixes). Skill items (GM4.10, 4.11, 4.15, 4.17, 4.20) skipped; GM4.19 is
  principles only.
- 05a mechanisms and causes: Wikipedia (Fever, Hyperthermia, Prostaglandin E2, Antipyretic, heat stroke, exhaustion and
  cramps, B symptoms, lymphoma and others; current wikitext); StatPearls Physiology: Fever abstract; PMC10056708 (fever
  and brain regulation, 2023); PMC13656914 (tumour-associated fever, 2026); PMC11149120 (AAST fever consensus, 2024);
  PMC13805054 (neutropenic infection, 2026); PMC5628453 (Mørch 2017, seven hospitals, table rows read from the JATS XML);
  NCVBDC National Strategic Plan for Malaria Elimination 2023-27; NVBDCP JE/AES guidelines 2014; PIB/MoHFW dengue
  statement 2024; ICMR 2019 (chapter 2); Wilderness Medical Society (WMS) heat illness guideline 2019; NCDC/NPCCHH
  *Emergency Cooling for Severe Heat Related Illnesses* (March 2024); PMC13722842 (heat illness in India, 2026);
  scrub typhus and leptospirosis seasons from Indian J Med Res 2016 (PMC5433283), a 2025 review (PMC12349805), PMC7340608
  (2020), PMC10794692 (2024), PLoS NTD 2010 (PMC2797087), Sci Rep 2023 and NICD/WHO 2006.
- 05b acute fever and sepsis: ICMR 2019 (chapter 2 flowchart and Table 2.1, chapter 3 and Table 3.1, Table 11.2, all read
  from `pdftotext -layout`); Sepsis-3 (JAMA 2016, PMC4968574, SOFA table from the table rows); Surviving Sepsis Campaign
  2021 (PMC8486643, grades from the recommendation tables); StatPearls Septic Shock and Bacterial Sepsis abstracts;
  Wikipedia (Sepsis, SOFA score); IDSA 2010 febrile-neutropenia guideline (abstract only) with its definitions and drugs
  restated in Keck 2022 (PMC9703488) and Nucci 2021 (PMC7938921); AGIHO 2024 (PMC11836497).
- 05c fever of unknown origin: CID 2026 review (PMC13341253, Tables 1-2 read from XML); Delphi consensus OFID 2024
  (PMC11222709); PMC5104815 (2016 review, Table 1); PMC12632049 (2025 series); PMC13700336 (South Asia 2026); AGIHO
  2024; Wright and Auwaerter OFID 2020 (PMC7237822) and AFP 2003 for Durack-Street classes; AFP 2022 and Br J Hosp Med
  2007 for test indications; StatPearls FUO and procalcitonin abstracts; BHIVA 2020 (HIV testing); ICMR 2019; Wikipedia
  (FUO, ESR, CRP, ANA, RF, ANCA, smear, marrow, Widal, PET and others).
- Independence: all StatPearls abstracts = one source; Wikipedia counts as one source for all its articles; ICMR 2019,
  NPCCHH and NCVBDC are Indian government documents counted separately; the CID 2026 review cites the Delphi panel, so
  the two are not independent where the review repeats it; Keck 2022 and Nucci 2021 only restate IDSA 2010, so they are
  one source for IDSA content.
- Excluded: Wikipedia "Thermoregulation" (cites Boundless and OpenStax; none of its quotes used). All downloads and
  wikitext grepped for openstax, cnx, lumen, boundless: no hit.
- One-source items are attributed on the pages: IDSA low-risk oral regimen (ciprofloxacin plus amoxicillin-clavulanate,
  Wikipedia only); LP/CSF and malaria-film indications in FUO (Br J Hosp Med 2007); JE seasonality (start and peak only,
  NVBDCP 2014); elderly blunting of fever (AAST 2024 and Wikipedia); travel and fever (ICMR 2019 and one 2026 review).
- Disagreements shown: heat-stroke cooling end point (WMS 2019 no lower than 39 °C vs NPCCHH 2024 38-39 °C); heat-stroke
  mortality by source (NPCCHH 40-64 %, WMS about 10 % and 33 % with hypotension, Wikipedia 21-65 %); naproxen test (2026
  tumour-fever review vs 2026 CID review, which says it lacks diagnostic value); Durack-Street fever threshold 38.0 vs
  38.3 °C; scrub typhus season north vs south India; duration printed as 3 weeks in both FUO tables.
- Not reachable: full text of IDSA 2010 (Oxford and IDSA pages captcha-blocked; abstract and 2022/2021 restatements used);
  NCDC National Action Plan on Heat-Related Illnesses 2021 and NCDC CD alerts (404; NPCCHH 2024 used); StatPearls full text
  (captcha; abstracts used). Still without an open FUO-specific source: indications for FNAC, pleural fluid analysis and
  QBC (named on the page, no indication given); no official month range for scrub typhus or leptospirosis was found, so
  the pages show Indian studies, attributed.
- Licences: PMC7237822 (OFID 2020) is CC BY-NC-ND, so it is paraphrased on the page and quoted only in the sheet;
  PMC9703488 and PMC7938921 are CC BY-NC and PMC5433283 CC BY-NC-SA (short quotes, attributed); AFP 2003, AFP 2022 and
  BJHM 2007 are free to read without a CC licence (brief quotes, attributed).
- Independent review 2026-12-07 (21 findings), fixed. Changed facts: heat-stroke cooling end points (WMS vs NPCCHH) and
  a "do not delay cooling for a reading below 40 °C" line (WMS 1B); naproxen test shown as disputed; ICMR Table 11.2
  third line includes caspofungin; ICMR Table 3.1 sepsis regimens complete (imipenem-cilastatin and alternatives);
  JE strip now start and peak only, dengue peak October; vasopressin "instead of escalating norepinephrine" (SSC, weak);
  rickettsial row names O. tsutsugamushi, R. conorii and R. typhi; antipyretic outcome for a drug reaction not shown.
  Gaps filled: scrub typhus and leptospirosis seasons; Durack-Street nosocomial, neutropenic and HIV classes; FUO test
  indications (sputum, stool, malaria films, CT head and lumbar puncture, biopsy); IDSA 2010 fever and neutropenia
  definitions and drug classes. Drawings: heat-stroke labels and markers, de Kleijn row (sums to 101 % as printed)
  scaled with a legend, duplicate SVG ids, accent colour use.

## 06 Liver disease — `hepatology/jaundice-liver-tests.html`, `hepatology/hepatitis-alcohol-dili.html`, `hepatology/cirrhosis-portal-hypertension.html`

- Fact sheet `sources-local/facts/fill-g06.md` (539 quotes, script-checked against `sources-local/modern/fill-g06/`,
  downloads 2026-12-07; the last block = review fixes). Skill items (GM5.8, 5.9, 5.14) skipped; GM5.15 is partly covered.
- 06a jaundice and liver tests: CDC MMWR 2023 "Screening and Testing for Hepatitis B Virus Infection" (PMC9997714, Table 1
  read from the PMC HTML rows); INASL 2025 HBV position statements (PMC12268349, phases table); AASLD 2018 HBV guidance
  (PMC5975958); EASL HCV 2016; EASL decompensated cirrhosis 2018 (easl.eu PDF); EASL gallstones 2016; EASL-EORTC HCC 2012;
  Baveno VII 2022 (PMC11090185, author manuscript); Frontline Gastroenterology 2021 review of EASL DILI 2019 (PMC9186030,
  R ratio); UEG J 2022 inherited hyperbilirubinaemias (PMC9486497); ERCP indications 2022 (PMC9258020); WHO hepatitis A, C
  and E fact sheets; WHO HBV guidelines 2024 and HCV 2018 and 2022; Danan and Teschke RUCAM update 2016 (PMC4730261) and
  LiverTox RUCAM chapter; Cureus 2025 (PMC11955784); J Family Med Prim Care 2025 (PMC12088534, PMC12007787); J Clin Med 2021
  (PMC8038677); World J Clin Cases 2022 (PMC8790443); StatPearls thrombocytopenia, hepatic cirrhosis and macrocytic
  anaemia (paraphrased only); Wikipedia (Bilirubin, Jaundice, Hyperbilirubinemia, Gilbert, Crigler-Najjar, Dubin-Johnson,
  Rotor, Alcoholic liver disease, Liver function tests, SAAG, SBP, Hepatitis A, E).
- 06b viral hepatitis, alcohol, DILI, vaccines: WHO hepatitis A-E fact sheets; INASL HBV 2025; hepatitis A and E
  surveillance in India 2014-2017 from the ICMR-DHR Virus Research and Diagnostic Laboratory network (AJTMH 2018,
  PMC6159565; by the ICMR National Institute of Epidemiology, **not NCDC**); Vellore HAV/HEV IgG surveys (BMC Infect Dis
  2026, PMC13832080); Kashmir outbreaks (PMC7377564); GBD 2019 HCV (PMC10018168); PIB 2024; Indian J Community Med 2025
  (PMC12815312); Punjab paper (PMC7887370); EASL alcohol-related liver disease 2018 (excerpt copy on darmzentrum-bern.ch,
  not the publisher) and AJG 2022 MELD vs mDF (PMC8999152); StatPearls alcohol-associated liver disease 2023
  (paraphrased) and Gut Liver 2017 (PMC5347641) for Maddrey; World J Hepatol 2023 (PMC10494564); Frontline
  Gastroenterology 2021 (EASL DILI 2019); Clin Liver Dis 2021 DILI unique to India (PMC8518348); Cureus 2026 (PMC13068035);
  FDA 2009 DILI guidance and LiverTox; MoHFW PCV/immunisation operational guidelines 2017 (schedule table); PMC12032647
  (hepatitis B vaccination in India, 2025); ACIP 2022 (PMC8979596); CDC Pink Book ch. 10, CDC hepatitis B vaccine
  administration page 2025 and contraindications table; WHO hepatitis B position paper 2017; ACG 2026 preventive care in
  cirrhosis (PMC13836221); Wikipedia (viral hepatitis, hepatitis A-E, alcoholic liver disease and hepatitis, Hy's law,
  DILI, paracetamol poisoning, hepatitis A and B vaccines).
- 06c cirrhosis and portal hypertension: EASL decompensated cirrhosis 2018; Baveno VII 2022; AASLD/EASL hepatic
  encephalopathy 2014 (aasld.org and easl.eu PDFs: one guideline); EASL gallstones 2016; EASL-EORTC HCC 2012 with 2025
  (PMC12010826) and 2026 (PMC13835280) comparisons; ACG 2026; Med J Aust 2026 transplant indications (PMC13505280); Can J
  Surg 2020 (PMC7828997, Tokyo grades) and PMC12962015 (TG18 grades in a series); Cureus 2024 (PMC11246068, Child-Pugh);
  BMC Gastroenterol 2009 (PMC2662872); Tunis Med 2026 (PMC13750953, MELD formulas); Arq Bras Cir Dig 2019 (PMC6902892,
  MELD-Na); OPTN Policies Dec 2021, policy 9.1.D (archived copy); Front Transplant 2026 (PMC13243226); StatPearls
  hepatorenal syndrome (paraphrased) and World J Hepatol 2021 (PMC8473490); Ann Med Surg 2020 (PMC7649581, CC BY-NC-ND,
  paraphrased); Emerg Med Int 2020 (PMC7201449); WSES 2020 (PMC7643471); Wikipedia (Cirrhosis, Portal hypertension,
  Hepatorenal syndrome, Hepatic encephalopathy, HCC, Child-Pugh and MELD tables, Gallstone, Cholecystitis, Liver
  transplantation).
- Independence: all StatPearls pages = one source; Wikipedia counts as one source for all its articles; the AASLD and EASL
  hepatic encephalopathy PDFs are one guideline; Wikipedia "Hepatic encephalopathy" shares a 10-word run with that PDF, so
  it is not used for the West Haven text; WHO, CDC, ICMR and MoHFW documents are counted separately; the Frontline 2021
  review only restates EASL DILI 2019.
- One-source items are attributed on the pages: R-ratio cut-offs (Frontline 2021 review of EASL 2019; no second source);
  Hy's law numbers (FDA 2009 guidance and Wikipedia); MELD-Na and the sodium limits 125-137 (Tunis Med 2026, Arq Bras 2019);
  Child-Pugh bands (Wikipedia table, classes also Cureus 2024); Tokyo grades (TG13 as printed in Can J Surg 2020 and TG18
  in PMC reproductions); EASL 2018 alcohol text (excerpt copy); transplant indications for India (no open Indian
  guideline found); compensated-to-decompensated yearly rate not found as a quote, so not shown.
- Disagreements shown: SAAG 1.1 and above (EASL) vs above/below 1.1 (Wikipedia); SBP boundary at 250 neutrophils/mm3;
  general-population HBsAg prevalence (INASL 2025 0.5-0.95 % vs the earlier around 4 %); alcoholic hepatitis cut-offs
  (mDF 32 vs "above 32", Lille 0.45 vs 0.56, MELD 25); Rotor syndrome conjugated vs mixed; HCC guidance 2012 vs 2025/2026;
  hepatitis B treatment thresholds INASL vs AASLD vs WHO.
- Not obtained: NVHCP operational guidelines (the site fails its TLS check; no bypass attempted), so hepatitis C
  regimens come from WHO and two 2025 papers; Wiley text of Tokyo Guidelines 2018 (403; covered by PMC reproductions);
  AASLD 2021 ascites/SBP/HRS, AASLD ALD 2019 and AASLD HCC 2023 guidance (full texts); EASL DILI 2019, EASL HCC 2018 and
  2025 full texts; StatPearls full text (abstracts or paraphrase only). cdc.gov pages were saved 2026-12-07 with a plain
  curl request after the project's user-agent got 403.
- Licences: StatPearls (CC BY-NC-ND) and PMC7649581 (CC BY-NC-ND) are paraphrased on the page and quoted only in the
  sheet; WHO guidelines CC BY-NC-SA 3.0 IGO, J Family Med Prim Care 2025 and Indian J Community Med 2025 CC BY-NC-SA,
  World J Clin Cases 2022 and World J Hepatol 2021 CC BY-NC (short attributed quotes); Cureus 2025 and BMC Gastroenterol
  2009 CC BY; OPTN and CDC (US federal) and PIB (Government of India) carry no licence, so quotes are brief and attributed;
  FDA 2009 guidance is public domain.
- Independent review 2026-12-07, fixed. Changed facts: hepatitis A/E surveillance attributed to the ICMR-DHR VRDL network
  (AJTMH 2018) instead of NCDC; R ratio with one enzyme raised and its boundaries; Maddrey discriminant function
  (4.6 x (PT - control PT) + bilirubin) with the EASL 2018 algorithm rule (mDF 32 or more, or GAHS 9 or more) and
  N-acetylcysteine; RUCAM categories; hepatitis B vaccine in pregnancy, birth dose and contraindications. Gaps filled:
  full blood count in liver disease; the other hepatitis B serology combinations; who to treat in chronic hepatitis B and
  hepatitis C treatment (GM5.15); Hy's law from the FDA guidance; Indian HCV estimates; MELD-Na; OPTN listing policy;
  hepatorenal syndrome from two further sources. The sheet grew from 412 to 539 quotes.

## 07 HIV — `hiv/hiv-infection-diagnosis.html`, `hiv/hiv-opportunistic-infections-malignancies.html`, `hiv/hiv-art-iris-pep.html`

- Fact sheet `sources-local/facts/fill-g07.md` (550 quotes, script-checked against `sources-local/modern/fill-g07/`,
  downloads 2026-12-07; the last block of each part = review fixes). Skill items (GM6.7, 6.8, 6.18-6.20, 6.22) skipped;
  GM6.9 is covered for its knowledge part only.
- 07a infection and diagnosis: WHO 2007 case definitions and clinical staging (Wayback copy of the WHO PDF; (c) WHO, all
  rights reserved, so brief attributed quotes only; its adult stage list matches NACO Table 2.1.3); CDC MMWR RR-3 2014
  revised case definition (full PDF; primary for the stage table, stage 0, stage unknown and the stage-3 list); NACO
  National Guidelines for HIV Care and Treatment 2021 (WHO staging Table 2.1.3, testing strategies II(B) and III, window
  period, viral load and CD4 monitoring, Figure 2.9.1 CD4 and OIs); NACO HCTS Guidelines 2024 (published 2025); NACO ART
  2018 (second copy of the staging list, same body); NIH ARV guidelines (acute HIV) and NIH OI guidelines; WHO consolidated
  2021 and WHO HTS 2019; NACO Sankalak 6th ed. (2023 estimates) and India HIV Estimates 2021; StatPearls (HIV and AIDS 2026,
  HIV Testing and Screening 2025, HIV-1 OIs 2026, CD4 Cell Count 2025; paraphrased); Wikipedia (HIV, HIV/AIDS, Window period).
- 07b opportunistic infections and malignancies: NIH/HHS OI guidelines (public domain; chapters 2023-2026); NACO 2021 (TB
  4S screen, CPT, IPT, CrAg, fundus, PCP steroid table, cryptococcal regimens, Figure 2.9.1); WHO 2021 (CPT, CrAg, TPT); WHO
  cryptococcal guidelines 2022 (NBK581832); WHO 2007 staging (skin and oral definitions; brief quotes); Indian open-access
  OI series (PMC4121922, PMC12178529, PMC11576140; PMC12894726 paraphrased only); PMC2741436 and PMC13097676 (blood count);
  PMC6896392 and PMC9907684 (papular pruritic eruption); CDC 2014 (stage-3 list); StatPearls (eosinophilic pustular
  folliculitis, folliculitis, PCP, cryptococcal meningitis, toxoplasmosis, CMV, MAC, candidiasis, Kaposi, CNS lymphoma, NHL,
  cervical cancer, PML, OHL, molluscum, TMP-SMX; paraphrased); Wikipedia (Kaposi sarcoma, AIDS-related lymphoma, cervical
  cancer, OHL, angular cheilitis, aphthous stomatitis, necrotizing gingivitis, seborrhoeic dermatitis).
- 07c ART, IRIS, PEP, law: WHO PEP guidelines 2024 (NBK606987); WHO advanced HIV disease 2025 (NBK620050); WHO TB Module 6
  2025 (NBK619218); NACO 2021 (ART principles, TLD, Tables 2.2.9, 2.2.6 and 2.6.1, IRIS 2.2.9, PEP 2.10); NIH ARV 2026; WHO
  2021; CDC nPEP 2025 (MMWR RR vol. 74); HIV and AIDS (Prevention and Control) Act 2017 (gazette copy and the 10 Sept 2018
  commencement notification S.O. 4715(E), both from naco.mohfw.gov.in); PMC13724855, PMC12453666, PMC12808370; PMC11024481
  (Indian ADR cohort); StatPearls (HIV and AIDS, HIV ART, IRIS; paraphrased); Wikipedia (IRIS, PEP, the Act).
- Independence: all StatPearls pages = one source; all Wikipedia articles = one source; NIH, WHO, CDC, NACO and ICMR
  documents are counted separately; the NACO 2021 and NACO 2018 staging lists share one body (WHO 2007), so the staging list
  is WHO 2007 plus NACO, not three sources.
- One-source or thin items are attributed on the pages: CD4 tiers for oesophageal candidiasis, HSV, cryptosporidiosis and
  PML (NACO's schematic figure order only, drawn dashed); CD4 "risk" numbers from NIH and StatPearls are prophylaxis or
  range thresholds; skin and oral lesion text from WHO 2007 and NACO (Wikipedia only where named); lymphoma and cervical
  cancer treatment not given (no regimens saved); viral diarrhoea other than CMV not covered; the Act summarised from the
  gazette text and one commencement notification (ombudsman chapter not summarised).
- Disagreements shown: window period (StatPearls RNA 5-10 days and fourth generation 14 days vs NACO 6-12 weeks vs the NACO
  PEP chapter 21-28 days); PCP steroid gradient (NIH "35 or more" vs NACO "above 35"); prophylaxis stop rules (NACO CD4 above
  350 for 6 months vs NIH 200 or more for 3 months on ART vs WHO, no number); IRIS frequency and timing (NACO 10-30 % at 4-8
  weeks vs 10 %, 25 % and 2-12 weeks in the same chapter); PEP (NACO vs WHO 2024 vs CDC 2025); CMV fundus check (NACO CD4
  below 100 vs NIH below 50); MAC prophylaxis (StatPearls below 50 vs NIH not needed when ART starts at once).
- Not obtained: naco.gov.in (timed out; naco.mohfw.gov.in used for every NACO file); a WHO 2022 fluconazole stop rule (not
  found; none shown as WHO's); a WHO IRIS-specific document (WHO 2022 cryptococcal, WHO 2025 advanced HIV disease and the
  NIH ARV and OI IRIS sections quoted instead); national Indian OI incidence (not published; hospital series quoted);
  indiacode.nic.in (timeout; NACO copy of the Act used); WHO staging on iris.who.int (no document returned, NCBI Bookshelf
  behind a captcha, not bypassed; the Wayback copy was used). cdc.gov files were saved with a plain curl request after the
  project's user-agent got 403.
- Licences: WHO 2007 staging is (c) WHO, all rights reserved (brief quotes, attributed); StatPearls and PMC12894726 are CC
  BY-NC-ND (paraphrased on the pages, quoted only in the sheet); WHO guidelines (2021, 2022, 2024, 2025) CC BY-NC-SA 3.0
  IGO; NIH/HHS and CDC (US federal) public domain or no licence; NACO documents and the Act (Government of India) carry no
  licence, so quotes are brief and attributed; the Indian open-access papers use their own CC terms, noted in the sheet.
- Independent review 2026-12-07, fixed. Changed facts: dolutegravir in pregnancy (a reference title had been read as an NIH
  statement; NIH says updated data found no significant difference); PCP steroid gradient exactly 35 (NIH and NACO differ)
  with the prednisone schedule; LDH unit slip removed; "life-threatening" IRIS no longer implies stopping ART; steroids in
  IRIS, ART timing in TB, TB meningitis and PCP; PEP wording; abacavir and efavirenz context; DTG morning dose; 2017 Act
  sections; CDC stage unknown and stage-0 exception; NACO Figure 2.9.1 labels (read from the PDF image, page marks it
  approximate). Gaps filled: skin and oral lesion descriptions (GM6.6), WHO 2007 staging saved, Indian hospital OI series,
  imaging indications (GM6.11), blood count in HIV, non-occupational PEP risk per exposure with three guidelines.

## 08 Rheumatologic problems — `rheumatology/joint-pain-approach.html`, `rheumatology/rheumatology-tests.html`, `rheumatology/rheumatology-treatment.html`

- Fact sheet `sources-local/facts/fill-g08.md` (501 quotes, script-checked against `sources-local/modern/fill-g08/`,
  downloads 2026-12-07; the last block = review fixes). Skill items (GM7.8, 7.9, 7.14, 7.19, 7.20, 7.21) skipped;
  GM7.4 is partly covered (no source defines "subacute"; the page says so).
- 08a joint pain approach: StatPearls (Biochemistry, Autoimmunity; Arthritis; Mono-, Poly- and Inflammatory Arthritis;
  Osteoarthritis; Rheumatoid Arthritis; Reactive Arthritis; Septic Arthritis; Viral Arthritis; Spondyloarthritis;
  Inflammatory Back Pain; SLE; Sjögren; ANA; RF; PMR; bursitis chapters: subacromial, olecranon, greater trochanteric, pes
  anserine, prepatellar; paraphrased); Wikipedia (Autoimmunity, Immune complex, Molecular mimicry, Arthralgia, ANA,
  HLA-B27); NICE NG100 (2018/2020), NG65 (2017) and NG219 (2022) recommendation pages; EULAR/ACR 2019 SLE classification
  (PMC6827566, author manuscript); ARA 1987 criteria (abstract); COPCORD India 2025 (abstract only, PubMed 40051139) and
  Bhigwan 2002 (abstract, PubMed 11908580); Lim et al., Singapore Med J 2025 (PMC12680288; paraphrased); Eur J Rheumatol
  2019;6:167; APLAR 2024 (PMC13309519).
- 08b tests: ACR/EULAR 2010 RA classification criteria (Table 3 from the open repository copy of the Ann Rheum Dis PDF,
  checked against PLoS One 2013 PMC3577909 and RMD Open 2024 PMC11033656; the PDF's "abnormal CRP or normal ESR" is a
  misprint, shown; the journal correction, Ann Rheum Dis 2010;69:1892, was applied); Nishimura 2007 (abstract); ICAP 2015
  (PMC4542633, antigens, diseases and the nucleolar pattern from its Table 1); StatPearls (Synovial Fluid Analysis,
  Arthrocentesis, Gout, CPPD, Septic Arthritis, RA, OA, Inflammatory Back Pain, PsA, ESR, CRP, RF, ANA, HLA-B27); NICE
  NG219, NG100, NG65; Microorganisms 2026 (PMC13707436); Wikipedia (Arthrocentesis, ACPA, Ankylosing spondylitis, HLA-B27,
  ANA).
- 08c treatment: EULAR RA 2022 (Smolen, ARD 2023; Florence repository PDF); ACR RA 2021 (PMC9273041, author manuscript);
  EULAR gout 2016 (Richette, ARD 2017; Zenodo PDF); ACR gout 2020 (PMC10563586, author manuscript); NICE NG219; EULAR SLE
  2023 (Fanouriakis, ARD 2024; Leiden repository PDF); BSR csDMARD 2025 (Oxford ORA PDF); RCOphth hydroxychloroquine 2020
  (PMC8169737); AAO 2016 as described by BSR 2025, Kalaw 2023 (PMC10511627) and Yusuf 2023 (PMC10267834); APLAR 2024
  (PMC13309519); Hong Kong Society of Rheumatology gout consensus 2023 (PMC10345000); Sahana 2022 (PMC9010271, HLA-B*58:01
  in India); BSR/BHPR 2017 methotrexate schedule via King 2017 (PMC5694500); "other systemic diseases" chooser from EULAR
  PsA 2023 (PMC11103320), ACR/SAA/SPARTAN axSpA 2019 (PMC6764882), ACR/VF vasculitis 2021 (PMC12327957, PMC12344528), BSR
  myositis 2022 (PMC9398208), Pavlov-Dolijanovic 2025 (PMC12295422, systemic sclerosis via a secondary source) and
  StatPearls Sjögren; StatPearls (NSAIDs, Prednisone, Allopurinol, Monoarticular Arthritis); Wikipedia drug articles. Doses
  only as printed in the guidelines. No images, no new colour tokens.
- Open repository PDFs: ard.bmj.com and academic.oup.com refused automated access (Cloudflare challenge, not bypassed) and
  these guidelines are not in PMC, so EULAR RA 2022, EULAR gout 2016, EULAR SLE 2023, ACR/EULAR 2010 and BSR 2025 came from
  open repository PDFs found through the Unpaywall API (Florence, Zenodo, Leiden, HAL Brest, Oxford ORA); the title was
  checked on page 1 of each PDF. NICE pages were read as html.
- Independence: all StatPearls chapters = one source; all Wikipedia articles = one source; guidelines from different bodies
  (EULAR, ACR, NICE, BSR, APLAR, RCOphth) are counted separately; EULAR 2022 and ACR 2021 are independent; AAO 2016 is known
  only through BSR 2025 and two reviews, so it is not an independent source for the monitoring schedule.
- One-source or thin items are attributed on the pages: acute/chronic cut-offs ("subacute" has no definition); synovial band
  labels (StatPearls ties them to an untraced rheumatology guideline; "normal below 200" from the Arthrocentesis chapter
  only); the pattern tool's combinations (an arrangement of StatPearls sentences, not a source algorithm); Sjögren
  treatment (one StatPearls chapter); systemic sclerosis (secondary source only); the HLA-B*58:01 Indian figure (one
  study); the COPCORD 2025 figures (abstract only); RF and anti-CCP sensitivity and specificity (Nishimura 2007, known or
  suspected RA, not patients classified by the 2010 criteria); the 2010 calculator takes the higher of RF and ACPA and does
  not enforce the mixed joint-category rule (described in text).
- Disagreements shown: morning-stiffness cut-offs (below 30, above 30, 30 or more, above 45, 60 or more, above 60, 1 to 3
  hours) and the age limit for inflammatory back pain (40 vs 45); StatPearls chapters at 200, 2,000 and 50,000 white cells
  per microlitre, the neutrophil limit (75 % vs 90 %) and the 50,000 threshold questioned by a 2026 review; glucocorticoids
  at csDMARD start (EULAR 2022 vs ACR 2021); colchicine flare regimens; urate-lowering after a first flare and length of
  prophylaxis (ACR 2020 vs EULAR 2016); urate target (ACR, EULAR, NICE); hydroxychloroquine eye monitoring at exactly 5
  years and at baseline (BSR 2025, RCOphth 2020, AAO). EULAR 2016 prints "mmol/L" for micromol/L (shown). Edge values
  (200, 2,000 and 50,000 cells; 5 and 6 RA points; urate 6.0) are placed as the sources print them and tested in the
  browser.
- Not obtained: COPCORD India 2025 full text (abstract only); AAO 2016 and the 2020 ACR/AAD/RDS/AAO hydroxychloroquine
  statements (originals; described through BSR 2025, Kalaw 2023, Yusuf 2023); BSR/BHPR 2017 original (schedule via King
  2017); any Indian Rheumatology Association guideline (Europe PMC title search found only vasculitis guidelines and
  cost/access papers; no ICMR or MoHFW rheumatology document found); EULAR systemic sclerosis 2023, Sjögren 2019, AAV 2022,
  LVV 2018 and ASAS-EULAR 2022 originals (Cloudflare or subscription, not bypassed); a source defining "subacute" joint
  pain. Wikipedia Osteoarthritis excluded (it cites cnx.org / OpenStax). No OpenStax, CNX, Boundless or Lumen in any saved
  file.
- Licences: PMC articles are not all CC BY. CC BY-NC-ND (paraphrased on the pages, quoted only in the sheet): Singapore Med
  J 2025 PMC12680288, RA referral review PMC12825195, Oman 2026 PMC13043112, StatPearls. CC BY-NC: RMD Open 2024
  PMC11033656, EULAR PsA 2023 PMC11103320, Eur J Rheumatol 2019, EULAR SLE 2023 (Leiden publisher's version). CC BY: PMC3577909,
  PMC4542633, PMC13707436, PMC13309519, PMC10345000, PMC9398208, PMC12295422, PMC10511627, PMC10267834, PMC9010271,
  PMC5694500. Author manuscripts, brief quotes only: PMC10563586 (ACR gout 2020), PMC9273041 (ACR RA 2021), PMC6827566 (SLE
  2019), PMC6764882, PMC12327957, PMC12344528. The other guideline PDFs (EULAR RA 2022, EULAR gout 2016, ACR/EULAR 2010,
  BSR 2025) are publisher or repository copies: brief attributed quotes only. NICE guidance is quoted briefly with
  attribution.
- Independent review 2026-12-07, fixed (see `review-2026-12-07.md` beside the sheet). Gaps filled: bursitis and tendinitis
  examples (GM7.6), Indian data (COPCORD 2025 abstract, HLA-B*58:01 from IndiGen, Bhigwan 2002), APLAR 2024 and Hong Kong
  gout consensus, AAO 2016 hydroxychloroquine monitoring through three open descriptions plus RCOphth 2020, ICAP table taken
  for the ANA antigens, the journal correction to the 2010 criteria, and a "Beyond RA, gout and SLE" chooser for GM7.17
  (psoriatic arthritis, axial spondyloarthritis, vasculitis, myositis, systemic sclerosis, Sjögren). The sheet is 501 quotes.

## 09 Anaemia — `haematology/anaemia-classification.html`, `haematology/anaemia-tests.html`, `haematology/anaemia-treatment-transfusion.html`

- Fact sheet `sources-local/facts/fill-g09.md` (527 quotes, script-checked against `sources-local/modern/fill-g09/`,
  downloads 2026-12-07; the last block = review fixes). Skill items (GM9.3 to 9.6, 9.10, 9.12, 9.13, 9.16) skipped; GM9.2
  is partly covered (no open source found for Indian anaemia of CKD, myelodysplastic syndromes, lead poisoning or an
  Indian aplastic anaemia incidence).
- 09a classification and causes: WHO guideline on haemoglobin cut-offs (2024; Tables 2 and 3, and Table 1 for 2011 values;
  publisher PDF via who.int/iris), with the AMB Abhiyaan operational guidelines 2026 (MoHFW) printing 2011 against 2024
  as the second source; StatPearls (Mean Corpuscular Volume, Anemia, Microcytic Hypochromic, Sideroblastic and Megaloblastic
  Anemia) and Wikipedia for MCV classes, reticulocyte production index (the table was copied from the wikitext) and causes
  with smear findings; NFHS-5 India report (IIPS and ICF 2021, FR375; tables 10.12, 10.23.1, 10.23.2; the report's
  adult-anaemia box has the women's cut-offs reversed against its own table, noted on the page); Anaemia in India review
  (Nutrients 2024) quoting Sarna et al. 2020; BMC Syst Rev 2026; HPLC series eastern India (Asian J Transfus Sci 2016);
  sickle allele model (Sci Rep 2018). Review fix: CNNS 2016-18 report (MoHFW, UNICEF, Population Council 2019; no open
  licence, paraphrased) with a Nutrients 2023 analysis (PMC10346745, CC BY 4.0); beta-thalassaemia trait in six Indian
  cities (Mohanty 2013, PMC3537975, abstract only, copyright Springer, paraphrased) and Delhi and Mumbai schoolchildren
  (Madan 2010, PMC2927789, CC BY); G6PD deficiency (Mukherjee, PMC4510748, CC BY-NC-SA 3.0; Kumar 2016, ajol.info, no
  open licence, paraphrased); aplastic anaemia rate in Asia (Thailand 2021, PMC8440252, CC BY 4.0). NFHS-5 men 15-19
  corrected to "highest of the ages 15 to 49" (50-54: 32.1%). Colours: bars and the ferritin low band neutral; red
  (--rbc) kept for the severe haemoglobin band.
- 09b tests and plan: StatPearls (Normal and Abnormal CBC, Anemia, Chronic Anemia, Iron-Binding Capacity, Thalassemia,
  Vitamin B12 and Folic Acid Deficiency, Bone Marrow Aspiration and Biopsy, Laboratory Evaluation of Bone Marrow,
  Megaloblastic and Aplastic Anemia); Wikipedia (red cell indices, RDW, Mentzer index, ACD, ferritin); BSG iron deficiency
  anaemia guideline 2021 (Gut, PMC8515119); BSH cobalamin and folate 2014 (abstract only); NICE NG239 (2024). Review fix:
  the 45 ng/mL cut-off is the AGA's (GI work-up), not AGA and ASH; hypersegmentation follows Wikipedia; sideroblastic row
  accepts TIBC normal (StatPearls) or low (Wikipedia; Genes 2022, PMC9498732); thalassaemia-trait row accepts ferritin
  normal or slightly raised (StatPearls).
- 09c treatment, programmes, transfusion: doses only as printed in named guidelines (BSG 2021, StatPearls, NICE NG239,
  BSH 2014 abstract, AMB Abhiyaan 2026, NIPI 2013 from MoHFW). The 2018 AMB doses come from the PIB Lok Sabha reply of 24
  March 2023 (the 2018 guideline PDF was not obtained). Transfusion: AABB 2023 (abstract only; thresholds also via an open
  2024 paper, PMC10862255), NICE NG24 (2015, updated 2026), National Institute of Biologicals (MoHFW) Good Blood
  Transfusion Practices guidance (NBTC site unreachable); StatPearls and Wikipedia for reactions. Review fix: AABB 7.5 and
  8 g/dL no longer treated as "less than"; AABB children's recommendations 3 and 4; IV iron safety (BSG 2021,
  StatPearls); hydroxocobalamin schedules (StatPearls, NICE CKS via BOMSS 2020 PMC7583474, BNF via Front Pharmacol 2022
  PMC9559827); BSH 2014 noted as superseded by NICE NG239; FFP and warfarin (NIB against NICE NG24); platelets,
  cryoprecipitate and plasma ABO compatibility; adrenaline first in anaphylaxis; AMB 2026 seventh beneficiary
  (low-birth-weight babies) and IV iron for moderate anaemia only.
- Not obtained: NICE CKS (403), BSH Wiley full text (403), AABB full text (403), NBTC site (unreachable), WHO 2011 as a
  separate document (values from the 2024 Table 1 and AMB 2026), Indian prevalence for CKD anaemia, MDS and lead.
- Independence: all StatPearls chapters = one source; all Wikipedia articles = one source. One-source items are
  attributed on the pages.
- Disagreements shown: StatPearls summary of WHO 2024 vs the table; share of anaemia due to iron deficiency (66% / half /
  25% and 37%); RPI zones and reading; ferritin cut-offs (15/30/45) and transferrin saturation (<15, 16, <20); Mentzer
  exactly 13 (assigned by neither source); FFP and warfarin (NIB vs NICE NG24).
- Licences: StatPearls is CC BY-NC-ND (paraphrased only); PMC3537975 and PMC10247658 (copyright Springer) abstract only,
  paraphrased; CNNS 2016-18 and the ajol.info G6PD paper have no CC licence, paraphrased figures.
- Independent review 2026-12-07, fixed (see `review-2026-12-07.md` beside the sheet). The sheet is 527 quotes.

## 10 Acute kidney injury and chronic kidney disease — `nephrology/acute-kidney-injury.html`, `nephrology/ckd-staging-tests.html`, `nephrology/ckd-complications-management.html`

- Fact sheet `sources-local/facts/fill-g10.md` (558 quotes, script-checked, 0 bad; the last 58 were added after the
  independent review, in the ADDENDUM section), downloads `sources-local/modern/fill-g10/` (2026-12-07), scripts
  `fill-g10-scripts/`. Skill items (GM10.9, 10.10, 10.16, 10.17, 10.24) skipped; GM10.11, 10.12, 10.14, 10.15, 10.18, 10.21,
  10.22 and 10.23 are partly covered (see SYLLABUS).
- 10a AKI: KDIGO 2012 AKI guideline (kdigo.org PDF; staging Table 2, and the RIFLE/AKIN Table 3 difference at exactly 2.0 and
  3.0 shown); KDIGO 2027 AKI/AKD public-review DRAFT (March 2026, summary only, called "proposed"); NICE NG148 (2019,
  updated Oct 2024); Renal Association / UKKA hyperkalaemia guideline (final June 2020; the file is the July 2022
  re-issue; steps and doses "as printed, not an order"; calcium gluconate pitfalls from the guideline text and Table 11);
  StatPearls (AKI, ATN, prerenal, hemodialysis, hyperkalemia, potassium, obstructive uropathy); Wikipedia (AKI, ATN,
  hyperkalemia); the AEIOU mnemonic and the "absolute indications" table from J Clin Med 2024 (PMC11084889, CC BY) and
  PMC7121551 (Geriatric Trauma and Acute Care Surgery 2017); Indian community-acquired AKI, PMC6668316 (one centre). The
  4.0 mg/dL stage 3 rule follows the KDIGO 2012 rationale (needs a creatinine criterion first). The JMIR 2025 net-zero paper
  (PMC12501530) is not used.
- 10b CKD staging and tests: KDIGO 2024 CKD guideline (tables; the Figure 13 grid was read from the rendered page); NICE
  NG203; CKD-EPI 2021 equations from PMC9869851 (the NEJM original, PMC8822996, is not open), with StatPearls and
  Wikipedia differences shown; Cockcroft-Gault (StatPearls, Wikipedia); Indian data: SEEK (PMC3848478), ICKD (PMC8757418),
  PMC4446915, GBD India (PMC13289620), Uddanam (PMC6409405), PMC10831392, PMC5710086; StatPearls chapters for proteinuria,
  osmolality, anion gap, FENa/FEUrea and urinalysis; Wikipedia (osmol gap, anion gap, FENa, urinary cast, renal
  ultrasonography, BUN), the FENa table and anion-gap lines saved as small extracts (`mlp_wikitext_*`).
- 10c complications and management: KDIGO 2024 CKD, 2022 Diabetes in CKD (metformin Figure 27, PP 4.1.3-4.1.4), 2021 BP in
  CKD, 2017 CKD-MBD (4.1.7, 4.2.5), 2012 Anemia in CKD (3.6, 3.3, 2.3, 2.4) and 2013 Lipids in CKD (2.2, 2.4); NICE NG203
  (including iron limits); UKKA 2020; StatPearls (uremia, anaemia of CKD, CKD-MBD, secondary hyperparathyroidism, dialysis,
  transplant); Operational Guidelines for PMNDP (NHSRC, MoHFW, 2026 file); PIB 11 Feb 2022; The Transplantation of Human
  Organs (Amendment) Act 2011 (gazette text from aangdaan.delhi.gov.in; penalties not stated because the old and new text
  are printed together); Kidney360 2026 (PMC13134797); renal diet energy 25-35 kcal/kg/day (KDOQI 2020) as quoted in
  Nutrients 2021 (PMC8467342, CC BY 4.0) and Front Med 2021 (PMC8267004, CC BY). The Telangana dialysis paper (PMC13053693,
  CC BY-NC-ND) was saved but is not used.
- Excluded: Wikipedia "Hypertensive nephropathy" (OpenStax text). No OpenStax, Lumen or Boundless text in any kept file.
- Not obtained (searched): an open source for a renal fluid allowance (Europe PMC, 2026-12-07; GM10.18 left partial);
  the 2011 Act penalty figures (indiacode timed out, casemine 403, NOTTO and jeevandan timed out; Europe PMC found no open
  paper that gives them); the original PMNDP guideline (nhm.gov.in URLs return a 404 page; pmndp.mohfw.gov.in and
  main.mohfw.gov.in unreachable; the NHSRC 2026 file and PIB used instead); the UKKA PDF at guessed ukkidney.org paths
  (404; the link came from an Internet Archive snapshot of the guideline page); a CKD registry of India (nothing open);
  AEIOU not in StatPearls or Wikipedia (found by Europe PMC full-text search); MedlinePlus FENa cut-offs (cited by
  Wikipedia, not fetched); Wikipedia has no useful article for fractional excretion of urea, anemia of CKD, CKD of unknown
  etiology or PMNDP.
- Independence: all StatPearls chapters = one source; all Wikipedia articles = one source. One-source items are
  attributed on the pages.
- Disagreements shown: KDIGO AKI Table 2 against RIFLE/AKIN Table 3 at creatinine ratio exactly 2.0 and 3.0; hyperkalaemia
  thresholds (J Clin Med pH <=7.15 and K >=6 against StatPearls pH <7.2 and K >6.5); KDIGO 2024 Table 3 against Figure 13
  for ACR exactly 300 (A2 or A3); CKD-EPI 2021 as printed in PMC9869851 against StatPearls and Wikipedia; BP targets
  of KDIGO against NICE.
- Licences: StatPearls is CC BY-NC-ND (paraphrased only); J Clin Med 2024, Nutrients 2021 and Front Med 2021 are CC BY, so
  short quotes only; the gazette, PIB and MoHFW/NHSRC texts are government documents (short quotes). Colours: page-local
  tokens `--rk0` to `--rk4` on 10b are the KDIGO risk colours (light and dark sets checked for label contrast; below the
  colour-distance targets against some site colours, kept because they are the guideline's colours and every cell carries
  a text label).
- Independent review 2026-12-07, fixed, safety items re-checked (see `review-2026-12-07.md` beside the sheet). The sheet is
  558 quotes.

## 11 Thyroid dysfunction — `endocrine/thyroid-axis-tests.html`, `endocrine/thyroid-disorders.html`, `endocrine/thyroid-treatment.html`

- Fact sheet `sources-local/facts/fill-g11.md` (726 quotes after the 2026-12-07 review fixes and the safety re-check, check_quotes 0 bad; the review is `fill-g11-scripts/review-2026-12-07.md`), downloads `sources-local/modern/fill-g11/` (fetched 2026-12-07), scripts `fill-g11-scripts/` (ex.py, build.py, assemble.sh, bound.py boundary driver, ids.py, svgcheck.js). Skill items (GM12.4, GM12.6) skipped; GM12.5, 12.7, 12.8, 12.9 and 12.13 are partly covered (see SYLLABUS).
- 11a thyroid axis and tests: StatPearls (Physiology, Thyroid Hormone; Physiology, Thyroid; Laboratory Assessment of Thyroid Function; Hypothyroidism; Hyperthyroidism; Thyrotoxicosis; Graves Disease; Hashimoto Thyroiditis; Subclinical Hypothyroidism; Euthyroid Sick Syndrome; Plummer Disease; De Quervain Thyroiditis; Iodine-131 Uptake Study; Thyroid Uptake and Scan (archived)); Wikipedia (HPT axis, Thyroid hormones, TFTs, Iodine deficiency, RAIU test); NICE NG145 (2019, updated 12 Oct 2023); ATA hypothyroidism guidelines 2014 (PMC4267409); ETA 2018 Graves (PMC6140607); ETA 2014 SCH in pregnancy (PMC4109520); Indian: IJEM 2011 review (PMC3169866), ICMR-SALT-T 1 (PMC13613528, Lancet Reg Health SE Asia 2026), Kashmir IDD survey (PMC11189290); MoHFW STG Endocrinology (undated). Reference limits printed by different sources are shown side by side (StatPearls 0.4-4.5, ATA 2014 0.4-4.0 and 0.5-4.5 in the same guideline, ICMR-SALT-T 1 children's assay 0.27-4.2 with FT4 and FT3 limits).
- 11b disorders: StatPearls (Hypothyroidism, Hyperthyroidism, Thyrotoxicosis, Myxedema Coma, Thyroid Storm, Postpartum Thyroiditis, De Quervain, Hashimoto, Atrial Fibrillation, Sinus Bradycardia, Pericardial Effusion, Thyroid Disease and Pregnancy, Hyperthyroidism in Pregnancy); IJEM 2018 systematic review of Indian trimester-specific TSH (PMC5838915, CC BY-NC-SA 3.0; pooled 5th-95th centiles, unit printed "IU/mL", shown as printed); Wikipedia; BWPS table from the ETA/BTA/SfE joint consensus on thyroid storm (Eur Thyroid J 2026, PMC13506520, CC BY), checked against StatPearls, JCEM 2026 (PMC13099200), ETA 2018 and Wikipedia (">45" vs "≥45" shown); ICMR STW Hypothyroidism (July 2022; Billewicz score); iodisation: DGHS NIDDCP page (updated 17/04/2025), PIB note 20 Oct 2024, FSSAI Fortification regulations compendium (version 02.03.2021: manufacture 20-30 ppm, distribution incl. retail 15-30 ppm), FSSAI news 16 Jul 2019, PMC3026120 (Indian J Community Med 2010; PFA wording 30 ppm production / 15 ppm retail trader), PMC9051721 (J Fam Med Prim Care 2022; "consumer level"), ICMR-SALT-T 1.
- 11c treatment: NICE NG145; ETA 2018; ATA 2014; ETA 2014; StatPearls (Levothyroxine, Methimazole, PTU, Graves, Hyperthyroidism, Plummer, Thyroidectomy, RAI therapy, Potassium Iodide, Agranulocytosis, Propranolol, Beta Blockers, Thyroid Storm, Thyroid Disease and Pregnancy); ETA/BTA/SfE 2026 thyroid storm consensus (PMC13506520) for the iodide timing and beta-blocker caution; FSSAI news 16 Jul 2019; Wikipedia (Levothyroxine, Methimazole, PTU); ICMR STW 2022; MoHFW STG. The ATD patient instructions, RAI/ATD timing, carbimazole MHRA note and myxoedema-coma hydrocortisone order were added after the independent review (fix round in the sheet). Doses only "as printed, not an order". Not obtained: ATA 2016 hyperthyroidism and ATA 2017 pregnancy guidelines (Liebert 403; no PMC copy).
- Licences (fetched 2026-12-07):
  - StatPearls via litarch tar stream (ftp.ncbi.nlm.nih.gov/pub/litarch/3d/12/statpearls_NBK430685.tar.gz): CC BY-NC-ND 4.0 (paraphrased on pages, quotes in the sheet only).
  - NICE NG145 pages (nice.org.uk): NICE UK Open Content Licence terms; published 20 Nov 2019, updated 12 Oct 2023.
  - Open-access papers, licence read from the saved XML in sources-local/modern/fill-g11/html/:

| Source | Licence | Used on pages? |
|---|---|---|
| PMC13506520 (ETA/BTA/SfE thyroid storm consensus, Eur Thyroid J 2026) | CC BY 4.0 | yes |
| PMC13099200 (JCEM 2026, Approach to thyroid storm) | CC BY 4.0 | yes |
| PMC3169866 (IJEM 2011, Thyroid disorders in India) | CC BY-NC-SA 3.0 | yes |
| PMC3026120 (Indian J Community Med 2010, IDD in India) | CC BY-NC-SA 3.0 | yes |
| PMC5838915 (IJEM 2018, trimester-specific TSH in Indian women, systematic review) | CC BY-NC-SA 3.0 | yes (new, 11b pregnancy tool) |
| PMC11189290 (IJEM 2024, Kashmir IDD survey) | CC BY-NC-SA 4.0 | yes |
| PMC9051721 (J Family Med Prim Care 2022) | CC BY-NC-SA 4.0 | yes |
| PMC13613528 (ICMR-SALT-T 1, Lancet Reg Health SE Asia 2026) | CC BY-NC-ND 4.0 | facts and short quotes only |
| PMC4673817 (IJEM, Indices of thyroid epidemiology) | CC BY-NC-SA 3.0 | no (saved) |
| PMC5105553 (IJEM, Rule of two-thirds) | CC BY-NC-SA 3.0 | no (saved) |
| PMC8724628 (Int J Prev Med 2021) | CC BY-NC-SA 4.0 | no (saved; a few quotes in the sheet) |
| PMC3857600 (Best Pract Res, Pitfalls in TFTs) | CC BY-NC-ND 3.0 | no (saved, not cited on the pages) |
| PMC12545268 (J Endocr Soc 2025, MON-371 BWPS abstract) | CC BY-NC-ND 4.0 | no (saved, not cited on the pages) |
| PMC13427002 (IJEM 2026, Chennai iodised salt) | CC BY-NC-ND 4.0 | no (saved, not cited on the pages) |

  - ND sources (StatPearls, ICMR-SALT-T 1, the three "no" ND papers): facts and short attributed quotes only; nothing is copied as a table. The ETA 2018 adverse-effects table is no longer reproduced: 11c now has a compiled table (ETA categories regrouped, StatPearls figures merged).
  - PMC6140607 (ETA 2018, "Copyright © 2018 by S. Karger AG, Basel"), PMC4267409 (ATA 2014, "Copyright 2014, American Thyroid Association"), PMC4109520 (ETA 2014, "Copyright © 2014 European Thyroid Association Published by S. Karger AG, Basel"): free full text on PMC under the publishers' copyright, not CC; read from the PMC page, short attributed quotes only, wording paraphrased on the pages (the examples quoted on the pages are a few words to a sentence). Checked in the review (2026-12-07): short and attributed.
  - Indian government documents (no licence statement): DGHS NIDDCP page; PIB note; FSSAI compendium and news; ICMR STW Hypothyroidism and Endocrinology (July 2022 / 2022 edition); MoHFW STG Endocrinology (undated).
  - Wikipedia (CC BY-SA): one source, API plain text + wikitext.
- Searched for and not obtained:
  - ATA 2016 hyperthyroidism, ATA 2017 pregnancy: Europe PMC title searches (no PMC copy); liebertpub.com 403; thyroid.org guideline page lists only Guideline Central shop links. Not read, not quoted.
  - Karger ETA 2018 page 403: PMC page used.
  - Indian Thyroid Society guidelines: Europe PMC title/author searches, web search: none open; ICMR STW and MoHFW STG used. No ICMR hyperthyroidism workflow found.
  - MoHFW IDD and Nutrition Cell PDF: main.mohfw.gov.in did not resolve, mohfw.gov.in 404; FSSAI FAQ PDF 404; the FSSAI compendium worked.
  - Burch-Wartofsky 1993 original: not open; the 2026 consensus prints the full table.
  - Indian trimester-specific TSH ranges: found after the review. Europe PMC search (reviewer, 2026-12-07) returned PMC5838915 (IJEM 2018 systematic review, CC BY-NC-SA 3.0), fetched from https://www.ebi.ac.uk/europepmc/webservices/rest/PMC5838915/fullTextXML (fetch_epmc_xml.py) and used for the 11b pregnancy tool. Also open, not read in full: PMC13321602 (Thyroid Res 2026 systematic review, CC BY-NC-ND). The individual Marwaha et al. paper was not read. Europe PMC lists the ATA 2016 hyperthyroidism and ATA 2017 pregnancy guidelines as not open access; the "not obtained" above stands. Indian Thyroid Society guidance: Europe PMC searches found none open.
  - Items searched in the saved sources for the fixes: iodide timing and beta-blocker caution (PMC13506520, thyroid storm, beta blockers chapters); ATD/RAI timing (ETA 2018 rec 19, StatPearls RAI chapter); children's monitoring (NICE 1.4.5-1.4.6); BWPS precipitant row (XML table).
- Independence: all StatPearls chapters = one source; all Wikipedia articles = one source. One-source items are attributed on the pages.
- Disagreements shown: TSH reference limits (StatPearls 0.4-4.5, ATA 2014 0.4-4.0 and 0.5-4.5 in the same guideline, ICMR-SALT-T 1 children's assay 0.27-4.2); Burch-Wartofsky temperature ">45" against "≥45" (consensus, StatPearls, Wikipedia); StatPearls "99-109" tachycardia typo as printed; iodisation policy year 1983 (PMC3026120) against 1984 (PIB 2024); FSSAI 20-30 ppm (manufacture) and 15-30 ppm (distribution) against the older PFA 30 ppm production and 15 ppm retail/consumer level (PMC3026120 against PMC9051721); ETA 2018 recommendation 40 strength against the legend's quality symbols; subclinical hypothyroidism upper limit 4.5 (StatPearls) against 4.0 (ATA 2014).
- Independent review 2026-12-07, fixed, safety items re-checked; the 11c adverse-effects table gives StatPearls' pruritus and rash as 3% to 6%. The sheet is 726 quotes.

## 12 Common malignancies and oncology — `oncology/cancer-epidemiology-causes.html`, `oncology/cancer-diagnosis-screening.html`, `oncology/cancer-treatment-palliative.html`

- Fact sheet `sources-local/facts/fill-g12.md` (681 quotes after the 2026-12-08 fix round, check_quotes 0 bad), downloads `sources-local/modern/fill-g12/` (fetched 2026-12-07/08), scripts `fill-g12-scripts/` (draft-a/b/c.md, ex.py, build.py via assemble.sh, check.py browser checks, bound.py boundary driver, dl.sh, dlpdf.sh, iris.py, fetch_epmc_xml.py, sp_stream.py, sp_convert2.py). Skill items (GM13.7-13.10, GM13.16) skipped; GM13.4, 13.11-13.14 and 13.19 are partly covered (see SYLLABUS).
- 12a epidemiology and causes: GLOBOCAN 2024 India fact sheet (IARC GCO; numbers only); ICMR-NCDIR NCRP report 2012-16 (2020); IARC Monographs "classifications by cancer site" (Vol 1-143a; agent names only); Lancet Oncol 2026 (cancers attributable to infections in 2024); ECAC5 infections (Mol Oncol 2026); IJMR 2026 (tobacco-attributable head and neck cancer in India); StatPearls (Tumor-Suppressor Genes, Retinoblastoma, BRCA1/2, Lynch, FAP, Li-Fraumeni, CML, HER2, HPV, hepatitis B and C, H. pylori, Kaposi sarcoma, ATL, schistosomiasis, liver flukes, lung, colon and breast cancer, aflatoxin, smokeless tobacco); Wikipedia (Cancer, Oncogene, Tumor suppressor, Philadelphia chromosome, HER2, Lynch, Retinoblastoma protein, Obesity-associated morbidity, Infectious causes of cancer).
- 12b diagnosis and screening: MoHFW Operational Framework for Management of Common Cancers (26 Aug 2016) and NHM Training Modules NCDs (2025-26) for oral, VIA and clinical breast examination at ages 30-65 once in 5 years; WHO 2021 cervical guideline, WHO 2020 elimination strategy, WHO 2022 HPV position paper, AOGIN India statement and Int J Womens Health 2026 (February 2026 national HPV launch, girls aged 14, single dose); NICE CG151 (2012) and NG234 (2023); StatPearls (BI-RADS, TNM, SVC, MSCC, hypercalcaemia, TLS, febrile neutropenia, PSA, CEA, CA-125, AFP, hCG, tumour biomarkers, colorectal, prostate, mammography and lung screening, cachexia, paraneoplastic); Investig Clin Urol 2026 (Cochrane PSA update); USPSTF 2021 lung screening page; Wikipedia.
- 12c treatment and palliative care: WHO 2018 cancer pain guideline (adults and adolescents); NICE CG140 (2012, updated 2016) and NG31 (2015); ECOG-ACRIN scale page; StatPearls (Radiation Therapy, Cancer Chemotherapy, Palliative Care, cancer chapters, Pain Assessment, WHO Analgesic Ladder, Morphine, Opioid Equivalency with its three worked examples recomputed, Opioid-Induced Constipation, Naloxone, End-of-Life Care, Palliative Sedation, Advance Directives, DNR); Wikipedia (Adjuvant/Neoadjuvant, Performance status, NDPS Act, Euthanasia in India, Palliative care); IAPSM statement 2024 and Palliat Care Soc Pract 2026 (NDPS access); Supreme Court order of 24 Jan 2023 in Common Cause (quoted from the court's order, with the 2018 paragraphs it tabulates); Vidhi EOLC reckoner 2025; SC Observer and SCC Online (11 March 2026 judgment, 2026 INSC 222, operative parts and CANH section read; news reports); Oxford Human Rights Hub post (31 Mar 2026); ICMR DNAR guidelines (IJMR 2020) and ICMR definitions (2018); ISCCM-IAPC consensus 2024; Central Bureau of Narcotics gazette S.O. 1181(E) of 5 May 2015 (six essential narcotic drugs); DGHS 2024 draft guidelines on withdrawal of life support.
- Licences (fetched 2026-12-07/08):
  - StatPearls via litarch tar stream (75 chapters): CC BY-NC-ND 4.0 (nxml licence tag); paraphrased on pages, quotes in the sheet only.
  - Open-access papers and WHO documents, licence read from the saved XML or IRIS metadata in sources-local/modern/fill-g12/:

| Source | Licence | Used on pages? |
|---|---|---|
| PMC13619544 (Lancet Oncol 2026, infections) | CC BY-NC-ND 3.0 | facts and short quotes, credited |
| PMC12809466 (ECAC5 infections) | CC BY 4.0 | one sentence |
| PMC13770442 (IJMR 2026, tobacco and head and neck cancer) | CC BY-NC-SA 4.0 | yes |
| PMC13676175 (Int J Womens Health 2026) | CC BY-NC 4.0 | yes |
| PMC13214388 (Arch Public Health 2026) | CC BY-NC-ND 4.0 | one fact |
| PMC13650036 (AOGIN statement 2026) | CC BY-NC 4.0 | yes |
| PMC13747901 (Investig Clin Urol 2026) | CC BY-NC 4.0 | yes |
| PMC11927808 (IAPSM statement 2024) | CC BY-NC-SA 4.0 | yes |
| PMC13775317 (Palliat Care Soc Pract 2026) | CC BY-NC 4.0 | yes |
| PMC10926026 (ISCCM-IAPC consensus 2024) | XML licence link CC BY-NC 4.0 (the text says CC BY; treated as CC BY-NC 4.0) | yes |
| PMC10236687 (Ind Psychiatry J 2023) | CC BY-NC-SA 4.0 | one sentence |
| PMC13639361, PMC10453099, PMC13343830 | CC BY 4.0, CC BY 4.0, CC BY-NC-ND 4.0 | no (saved, not quoted) |
| WHO IRIS: cervical guideline 2021, cancer pain 2018, elimination strategy 2020 | CC BY-NC-SA 3.0 IGO (IRIS metadata) | yes |
| WHO IRIS 10665/337999 (2020 chronic pain in children) | CC BY-NC-SA 3.0 IGO (IRIS metadata) | one definition quoted |
| WHO IRIS 10665/44540 (note of retraction of the 2012 children's guideline) | no rights field | one note quoted |
| WHO WER 2022 vol 97 no 50 (HPV position paper) | IRIS metadata gives no rights statement | one short quote |
| Vidhi EOLC ready reckoner 2025 | CC BY-SA 2.5 India (stated in the file) | yes |
| ECOG-ACRIN ECOG scale page | the page says the scale "circulates in the public domain" | yes |
| GLOBOCAN 2024 India fact sheet (IARC) | "All rights reserved" footer | numbers only, no table copied |
| IARC by-site classifications PDF | "(c) IARC 2026, All Rights Reserved" | agent names only |
| USPSTF 2021 lung screening page | copyright USPSTF | short quotes |

  - ND sources (StatPearls, the Lancet Oncol and Arch Public Health papers, PMC13343830): facts and short attributed quotes only; nothing is copied as a table; never labelled CC BY.
  - NICE CG140, CG151, NG234 and NG31 (nice.org.uk): the saved pages carry no licence text, so NICE's own reuse terms apply; short attributed quotes only, with the one NICE 20-30 mg starting line shown as printed.
  - Indian government, court and news documents (no licence statement): ICMR-NCDIR NCRP 2020, MoHFW framework, NHM modules, ICMR DNAR guidelines and definitions, CBN gazette S.O. 1181(E), DGHS 2024 draft guidelines, the Supreme Court order of 24 January 2023 (cited to the Supreme Court; the saved copy was hosted by LiveLaw, which is not cited), the 11 March 2026 judgment (SC Observer copy), SCC Online, Oxford Human Rights Hub; short quotes.
  - Wikipedia (CC BY-SA): one source in total.
- Searched for and not obtained:
  - NP-NCD Operational Guidelines 2023-2030 (mohfw.gov.in, main.mohfw.gov.in): 404; the NHM Training Modules NCDs 2025-26 and the MoHFW Operational Framework (aam.mohfw.gov.in) print the ages and intervals and were used.
  - Supreme Court 2018 judgment: indiankanoon (Cloudflare challenge, not bypassed) and sci.gov.in (no response) not fetched; the 2023 order tabulates the 2018 paragraphs, with SC Observer and Vidhi.
  - WHO IRIS PDFs: Bookshelf pages serve a captcha, so IRIS's public DSpace REST API was used (no bypass).
  - GLOBOCAN: gco.iarc.fr main page did not load; the gco.iarc.who.int fact sheet PDF did. IARC list of classifications: the web page is script-built and the Vol 1-123 PDF columns were unreadable; the by-site PDF was used.
  - ICMR advance directive guidance: none found. The ICMR DNAR consensus and the 2018 definitions were found and used.
  - Karnofsky/ECOG: Europe PMC search returned no suitable open review; the ECOG-ACRIN page and Wikipedia were used (they agree).
  - WHO pain guideline for children: the 2012 guideline was retracted (IRIS note quoted); the 2020 chronic pain in children guideline is saved but not summarised. NICE NG142: not read.
  - The 286-page March 2026 judgment was read in its operative parts and CANH section, not in full.
- Independence: all StatPearls chapters = one source; all Wikipedia articles = one source. One-source items are attributed on the pages.
- Disagreements shown: GLOBOCAN 2024 against NCRP 2020 (totals, leading sites in men); NCRP prints two breast projections for 2025, 238,908 (Table 14.1 and the executive summary) and 232,832 (Table 14.2, broad site groups), unexplained, and only 238,908 is stated; StatPearls "probable human carcinogen" for S. haematobium against the Lancet Oncol 2026 Group 1 list; StatPearls Lynch risk 80%/60% in the summary against 50-80%/25-60% in the text; fever and neutropenia definitions (StatPearls 38.3, or 38.0 for 1 h, with ANC <1500; NICE >38 with ANC <=500); hypercalcaemia bands (10-12 and 12-14 overlap at exactly 12; Wikipedia normal 8.8-10.7; severe ">14" with Wikipedia also giving 15-16 as the emergency level); PSA fixed 4 ng/mL against age-specific limits; India VIA every 5 years against WHO 3-yearly VIA and 5-10-yearly HPV testing; Cochrane PSA 2013 against 2026; mammography annual (ACR/SBI) against biennial (USPSTF); HPV vaccination age 9-14 against 14; lung screening 2013 USPSTF shown as superseded by 2021; WHO analgesic ladder (an educational tool, not a strict protocol) against StatPearls' fourth step; NDPS essential narcotic drugs (Wikipedia names three, IAPSM six; the gazette lists six and the page follows it); 2018 judgment date 9 March 2018 (from the 2023 order).
- Schematic drawings: the 12b natural-history stage drawing and the 12a allele drawing. The calcium tool applies StatPearls' mg/dL bands to the albumin-corrected value (the source does not say corrected or total), and the page says so.
- Independent review 2026-12-08, fixed (105 new quotes in the sheet's fix round); the sheet is 681 quotes.

## 13 Obesity — `obesity/obesity-definition-measurement.html`, `obesity/obesity-causes-complications.html`, `obesity/obesity-treatment.html`

- Fact sheet `sources-local/facts/fill-g13.md` (694 quotes after the 2026-12-08 fix round, check_quotes 0 bad), downloads `sources-local/modern/fill-g13/` (fetched 2026-12-08), scripts `fill-g13-scripts/` (draft-a/b/c.md, ex.py, build.py via assemble.sh, check.py browser checks, bound.py boundary driver, shots.py, sp_stream.py, sp_convert2.py, epmc_get.sh, ncbi_abs.py, iris.py, html2mlp.py). Skill item GM14.8 skipped; GM14.6, 14.7, 14.9-14.12 are partly covered (see SYLLABUS).
- 13a definition and measurement (GM14.1): WHO obesity and overweight fact sheet; WHO expert consultation on BMI in Asian populations (Lancet 2004, abstract); WHO waist circumference and waist-hip ratio report (expert consultation, Geneva 8-11 December 2008, published 2011; IRIS); NICE NG246 (2025) chapter on identifying and assessing; Lancet Diabetes Endocrinol Commission on clinical obesity (2025); ESI obesity guidelines 2022 (PMC9519829); Misra et al. 2025 Delphi definition (abstract) and the 2009 Indian consensus (abstract); ICMR-INDIAB-17 (abstract); NFHS district-level BMI analysis (J Glob Health 2026); NFHS-5 India national report (IIPS and ICF 2021, read directly: thin, overweight or obese and waist-to-hip figures); white paper in J Obes 2023; PLoS One 2026 review; Clin Obes 2026; StatPearls (Physiology: BMI; Anthropometric Measurement).
- 13b causes and complications (GM14.2-14.5, knowledge for 14.10): StatPearls (Epidemiologic and Etiologic Considerations; Environmental Factors, an archived chapter; Secondary Causes; Genetic and Syndromic Causes; Physiology, Leptin; Obesity and Comorbid Conditions; Physiology: BMI), ESI 2022 (Tables 4-8, 14), Lancet Commission 2025, NHM NCD training modules 2025-26 (NNMS 2017-18 risk-factor figures).
- 13c treatment and prevention (GM14.13, 14.14, knowledge for 14.11-14.12): ESI 2022 and the 2025 update (Table 1 doses as printed); NICE NG246 (2025; medicines and surgery, prevention); IFSO/ASMBS 2022 indications; StatPearls (Orlistat, Semaglutide, Tirzepatide, Topiramate and Phentermine, Bariatric Surgery Complications, Surgical Options, Dietary and Behavioral Approaches, Counseling, Overcoming Stigma, physical-activity chapters); WHO fact sheet; NHM NCD modules; F1000Research 2024 review of Indian policy instruments (Eat Right India, Fit India); IJMR 2025 review of the Dietary Guidelines for Indians 2024.
- Licences (fetched 2026-12-08), read from the saved files in sources-local/modern/fill-g13/:
  - StatPearls via litarch tar stream (62 chapters saved, 22 quoted): CC BY-NC-ND 4.0 (nxml licence tag); paraphrased on pages, short quotes only; nothing copied as a table.

| Source | Licence | Used on pages? |
|---|---|---|
| PMC9519829 (ESI guidelines 2022) | CC BY-NC-SA 4.0 | yes (main Indian source) |
| PMC12410957 (ESI update 2025; PMC HTML, Europe PMC gave 500) | CC BY-NC-SA 4.0 | yes (drug table, doses as printed) |
| PMC10645500 (J Obes 2023 white paper) | CC BY (text) | yes |
| PMC12865255 (Clin Obes 2026) | CC BY 4.0 | yes |
| PMC13781343 (PLoS One 2026) | CC BY 4.0 | yes |
| PMC13817639 (J Glob Health 2026, NFHS) | CC BY 4.0 | yes |
| PMC13565572 (Diagnostics 2026) | CC BY 4.0 (MDPI) | two lines |
| PMC12550444 (IJMR 2025, DGI 2024) | CC BY-NC-SA 4.0 | yes |
| PMC11759891 (F1000Research 2024) | CC BY | yes |
| PMC9834364 (IFSO/ASMBS 2022, Obes Surg 2023) | CC BY 4.0 | yes |
| PMC11870235 (Lancet Commission 2025) | author manuscript; no Creative Commons licence in the saved page | short quotes only |
| PubMed abstracts 14726171, 19582986, 39814628, 37301218 | abstracts via NCBI efetch | facts and short quotes |
| WHO obesity and overweight fact sheet (web page) | no rights statement in the saved page | short quotes |
| WHO waist circumference and waist-hip ratio report (Geneva 2008, published 2011; IRIS) | "© World Health Organization 2011. All rights reserved." | numbers and short quotes only |
| NFHS-5 India national report (IIPS and ICF 2021; dhsprogram.com FR375.pdf) | no licence text in the extract | numbers and short quotes only |
| NICE NG246 (3 chapters) | no licence text in the saved pages | short quotes |
| NHM Training Modules NCDs 2025-26 | Government of India document, no licence stated | short quotes |
| NMC CBME 2024 (copy at medicaldialogues.in; extract) | NMC document | competency wording only |
| ADA Standards of Care 2026, section 8 | PMC licence line forbids text and data mining and machine learning without ADA permission | not used, file deleted |

  - ND and All-rights-reserved sources (StatPearls, WHO 2008 report, NFHS-5 report): facts, numbers and short attributed quotes only; never labelled CC BY.
  - ADA Standards of Care 2026 was not used for this module, because its licence forbids text and data mining and machine learning. Modules that used other sections (diabetes, carbohydrates) were rewritten without it on 2026-12-08.
  - NICE, Government of India and NMC documents carry no licence statement in the saved copies; short attributed quotes only.
- Searched for and not obtained:
  - ICMR-NIN Dietary Guidelines for Indians 2024: nin.res.in PDF 404 at three paths, main.icmr.nic.in no connection; the IJMR 2025 comparison review (PMC12550444) was used for salt and sugar.
  - NP-NCD operational guidelines: not retried (404 in module 12); NHM modules and the F1000Research policy review used instead. The Eat Right India website returned only a home page.
  - WHO 2004 BMI consultation and the 2025 Delphi definition: full texts not open access (Unpaywall, Europe PMC); abstracts used. The 2009 Indian consensus: abstract, plus the white paper and ESI tables.
  - ICMR-INDIAB-17: not open in Europe PMC; abstract plus the figures quoted by ESI 2022 and 2025, Clin Obes 2026 and the NHM module.
  - An Indian waist-to-height cut-off: three Europe PMC searches and a read of ESI 2022 and 2025, the Delphi abstract, PMC13565572, NICE and the NFHS-5 report found only 0.5 (NICE, all ethnicities).
  - NFHS-6: not fetched (30.7% appears only in a 2026 review and is labelled so).
  - Full NMC wording of GM14.11-14.14: found at the copy used by tools/syllabus (medicaldialogues.in); extract kept, PDF deleted.
- Independence: all StatPearls chapters = one source. One-source items are attributed on the pages.
- Disagreements shown: Indian BMI cut-offs 23/25 (ESI, 2009 consensus) against WHO 2004 action points 23/27.5 (NICE, StatPearls) against international 25/30 (WHO fact sheet, NHM module); exactly 23.0, 25.0, 27.5, 35.0 and 40.0 (StatPearls prints some cut-offs in two bands or in none; ESI Table 2 leaves 35.0 unplaced and prints grade III as "above 35" against "≥37.5" in its management table); Delphi abstract ">23" against a 2026 review "≥ 23"; waist 90/80 printed ">" by ESI 2022 and "≥" by the 2023 white paper and INDIAB, WHO 2008 Asian example 85/80, European-based 94/80 and 102/88 marked by WHO as an example, and WHO 2008 Table A1 (">94/>80", "≥0.90/≥0.85") against its text; body fat 25/30 (ESI) against 20/33 (white paper); waist measurement site (WHO midpoint, NIH/NHANES iliac crest, StatPearls mid-axillary); NFHS-4 prevalence 34.4/36.2 (ESI) against 37.71/36.14 (white paper); thin-fat prevalence 15-16%, 30%, 32%; number of obesity gene loci (more than 500 against over 100, two StatPearls chapters); first test for Cushing syndrome (ESI 1 mg dexamethasone test against StatPearls late-night salivary cortisol; StatPearls says both give more false positives in obesity); how routine the screening tests are (ESI "case by case", StatPearls "should always be performed", Lancet 2025 "at least"); genetic red flags (ESI 8 indications against StatPearls 8 red flags, different lists); obesity hypoventilation 20-30% of people with OSA against 20-30% of people with obesity (two StatPearls chapters); surgery thresholds for Asian people (IFSO/ASMBS above 27.5; ESI above 32.5 with comorbidity or above 37.5; NICE 2.5 below its usual 35 and 40), exactly 35.0 printed both ">35" and "≥35" within IFSO/ASMBS; ESI 2022 7.26 prints "<5%" as the definition of an effective response (contradicts its next sentence and NICE); orlistat timing ("before food" in ESI, "during or within 1 hour after a fat-containing meal" in StatPearls); orlistat in pregnancy ("caution" in NICE, contraindicated in ESI); sleeve gastrectomy resection 60-70% against 70-85% (two StatPearls chapters); salt 6 g (ESI) against 5 g (WHO, DGI 2024); ESI 2022 text (orlistat the only available agent) against its Table 13 (injectable semaglutide approved 2021) and ESI 2025 (semaglutide 2.4 mg approved, tirzepatide marketed).
- Readings and choices labelled on the pages: the NICE South Asian "class 1" band (27.5 to 32.4) is a reading of "obesity 27.5 or above"; NICE classes 2 and 3 are taken as 35 and 40 reduced by exactly 2.5 where NICE says "usually"; the treatment lookup shows the BMI part of each line and says which conditions it did not assess; rounding (BMI one decimal, ratios two) and the tools' input limits are the page's own, not from a source; ESI 2025 Table 1 doses are as printed and were read from a stream of table cells, so compare with the journal table before relying on them. Work-activity trend figures (1960 to 2010) are US data.
- Independent review 2026-12-08, fixed; the sheet is 694 quotes.
