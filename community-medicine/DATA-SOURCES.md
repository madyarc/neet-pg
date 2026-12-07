# Community Medicine — data sources and verification log

CDC Principles of Epidemiology (2012), WHO documents, Indian official data sources (ORGI/SRS, MoHFW NFHS and IDSP),
US FDA, StatPearls, open-access papers and Wikipedia. Two independent sources per fact, or the single source named on
the page; official sources named with year.

## 01 Epidemiology — `epidemiology/concepts-measures.html`, `epidemiology/study-designs.html`, `epidemiology/transmission-outbreak-screening.html`

- Fact sheet `sources-local/facts/fill-c01.md` (374 quotes, script-checked against `sources-local/modern/fill-c01/`,
  downloads 2026-11-25).
- Official documents: CDC Principles of Epidemiology 3rd ed. (2012, full book); Wilson & Jungner, WHO 1968 (IRIS); WHO
  2001 age standardisation; SRS Statistical Report 2020; NFHS-5 India Fact Sheet (2019–21); MoHFW "About IDSP" (page
  updated 2026; Wayback copy); US FDA clinical-research phases (2018).
- Not independent: seven Wikipedia articles cite CDC (Epidemiology, Attack rate, Secondary attack rate, Mortality
  rate, Incubation period, Epidemic curve, Outbreak) and are not counted for CDC facts; Wikipedia IDSP copies the
  official page; the three 2016 methodology papers by one author count as one source. No OpenStax/Lumen/Boundless.
- Contested, shown: neonatal period < 28 days (CDC) vs < 29 days (SRS 2020); IDSP "S" form suspected vs syndromic;
  phase 2 trial size; disability limitation under secondary (Wikipedia) vs tertiary prevention (2024 review).
- One source, attributed: field trial (Smith, Morrow & Ross 2015 abstract; the book itself refused automated download);
  Neyman bias; perinatal mortality and stillbirth rates (SRS 2020); census facts (Wikipedia; no official text
  reachable).
- Calculator examples are CDC or StatPearls worked examples, or labelled made-up. No new colour tokens.
- Independent review 2026-11-25, fixed: disability-limitation disagreement and Leavell & Clark label dropped; rate
  definition attribution; lead-time bias attribution; statements beyond the quotes; dated official sources;
  `--accent`/`--clin` misuse; added SMR and indirect standardisation, person-time, PMR, SBR, U5MR, matching, Berkson,
  Hawthorne and Neyman bias, serial interval shorter than incubation, isolation and quarantine, triad and iceberg;
  calculator input validation.

## 02 Biostatistics — `biostatistics/data-description.html`, `biostatistics/tests-significance.html`

- Fact sheet `sources-local/facts/fill-c02.md` (script-checked against `sources-local/modern/fill-c02/`, downloads
  2026-11-26).
- Sources: NIST/SEMATECH e-Handbook of Statistical Methods (US government, public domain); StatPearls chapter abstracts
  (all StatPearls count as one source); open-access papers via Europe PMC and NCBI; Wikipedia (one source together).
- Not independent, counted as one source per group: Mishra et al. (Ann Card Anaesth 2018, 2019, 2019); Kim H-Y
  "Statistical notes for clinical researchers" (11 papers); Ranganathan et al. "Common pitfalls in statistical analysis"
  (5); Indrayan (J Postgrad Med 2025–2026, 5); Lee DK et al. (2); Kim TK (2); Bhalerao with Kadam / Parab (2). Ali &
  Bhaskar 2016 and Nahm 2016 copy each other verbatim, so they are one source ("2016 review"); Pune 2013 and Bangalore
  2009 immunisation-coverage surveys copy each other, so they are one source ("a 2013 study").
- Excluded (OpenStax / CNX / Boundless citations, current wikitext checked 2026-11-26; moved to
  `modern/fill-c02/excluded/`, never quoted): Wikipedia Histogram, Box plot, Skewness, Pearson correlation coefficient,
  Normal distribution, Analysis of variance. Wikipedia "Statistical hypothesis test" cites a BCcampus open textbook (not
  OpenStax, Lumen or Boundless) and is kept. No hit in any PMC, StatPearls or NIST download.
- Not used: StatPearls 29083828 first sentence (p-value read as probability that the null is true; contradicted by the
  ASA statement in Wikipedia P-value); PMC6350423 rule "n − 1 below 30" (NIST, Wikipedia and Ali & Bhaskar use n − 1
  for any sample); one confidence-interval wording in PMC4452664; the Bangalore survey's own total sample size (does not
  follow from its inputs).
- One source, attributed: WHO 30-cluster survey design comes from three Indian surveys (the Bulletin WHO 1982 paper has
  no open full text; WHO IRIS refused automated download of the 2018 manual). Ogive median of about 97 mmHg is an estimate
  from the grouped table (Wikipedia, "estimating centiles"), against 95 from the raw values.
- Wikipedia articles sharing runs with a paper or NIST (IQR, Wilcoxon, type I and II errors, statistical significance,
  standard deviation, and others) are never the only support for a claim; each keeps an independent partner.
- Study designs, the 2×2 table and screening-test accuracy are on the module 01 pages and not repeated.
- Independent review 2026-12-07, fixed: Pune/Bangalore and Ali & Bhaskar/Nahm counted as one source each (30 × 7 / 210
  children attributed to "a 2013 study", 50 % coverage to "a 2009 study", test-note citations reworded); three Kim 2015
  quotes added for power; ogive median stated as an estimate (≈ 97 vs 95); 99 % rounding stated; class width
  (120 − 80) ÷ 4; nine sampling methods; ±1.96 SD "more precisely than ±2"; SE row "—" in population mode; curved-scatter
  data set to r = 0.00; duplicate slider and definition ids removed; `ink` / `--mark` instead of `--accent` in drawings.
