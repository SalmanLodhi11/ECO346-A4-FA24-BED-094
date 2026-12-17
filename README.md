# ECO346 – Assignment 4 (Fall 2026), Section B

**Registration No.:** FA24-BED-094  
**Language:** Python (GeoPandas, mapclassify, Matplotlib)  
**Focus district:** Tando Allah Yar (`dist_code` 325). N = 94, k = ((94 − 1) mod 126) + 1 = 94 → 94th row of `pslm2019_district_codes.csv`.

All data are read directly from `https://raw.githubusercontent.com/rafi-amiruddin/DVTE/main/data/` (no local copies).

A household **receives foreign remittances** if `hh_inc_remit_for > 0`. The 19 households with a missing value are left out of every share. Shares are survey-weighted with `hhweight`. "Households in the file" counts every household of a district in `pslm_hh_subset.csv`; these counts agree with the `n_households` column of the codes file.

## Repository structure

```
ECO346-A4-FA24-BED-094/
├── code/
│   └── a4_analysis.py        # full analysis, runs in a single Jupyter cell
├── figures/
│   ├── fig1_q2_own_vs_fisher_jenks.svg
│   ├── fig2_q3_province_vs_district.svg
│   └── fig3_q5_redesign_intervals.svg
└── README.md
```

To reproduce: paste `code/a4_analysis.py` into one Jupyter cell and run it. It prints every number reported below.

**Projection (all maps):** Albers Equal-Area Conic, standard parallels 24° N and 36° N, centre 70° E.

---

## Question 1 – District shares and the join

**(a)** The survey-weighted share of households receiving foreign remittances, and the number of households, were computed for all 126 PSLM districts.

**(b)** Join to the district map on `dist_code`:

| Result | Value |
|---|---|
| Map units receiving a value | **126** of 133 |
| Districts with fewer than 50 households | **7** (Awaran 46, Duki 37, Gwadar 49, Kohlu 44, Lasbela 43, Shaheed Sikandar Abad 37, Sherani 26) |
| Districts with a share of exactly zero | **43** |

The 7 map units without a value are Panjgur, Jhal Magsi, Chagai, Zhob, Musakhel (the five unsurveyed Balochistan districts), Azad Jammu and Kashmir, and Gilgit-Baltistan.

---

## Question 2 – When quantiles break down

**(a) Five-class quantile breaks.**
- Break values (min, 20th, 40th, 60th, 80th percentile, max): **0, 0, 0.771, 3.619, 9.570, 37.683**.
- Districts per class: **43 / 8 / 25 / 25 / 25**.
- *What goes wrong and why:* 43 of the 126 districts (34.1%) have a share of exactly zero. These tied zeros fill more than one quintile (about 25 districts each), so the first break equals the minimum (0), the lowest class holds 43 districts, and the second holds only 8. The classes are not equal-sized and the first two breaks are not distinct.

**(b) Two maps, same palette** (`figures/fig1_q2_own_vs_fisher_jenks.svg`). Gray = not surveyed (labeled); black dot = fewer than 50 households.

| Map | Break values (% of households) | Districts per class |
|---|---|---|
| A. Own classification (zero as its own class) | 0 \| (0, 2] \| (2, 5] \| (5, 10] \| (10, 37.7] | 43 / 21 / 17 / 20 / 25 |
| B. Fisher–Jenks, 5 classes | upper breaks **2.746, 8.390, 15.844, 25.892, 37.683** (classes: 0–2.7, >2.7–8.4, >8.4–15.8, >15.8–25.9, >25.9–37.7) | 71 / 28 / 16 / 6 / 5 |

![Fig 1](figures/fig1_q2_own_vs_fisher_jenks.svg)

**(c) Defence of my classification (71 words):** Zero is a distinct state: no sampled household reports foreign remittances. My scheme keeps it separate, then uses round, readable breaks (2, 5, 10) with balanced classes of 43, 21, 17, 20 and 25 districts. Fisher–Jenks puts the 43 zero districts together with 28 districts of up to 2.7% in one class of 71 districts, hiding the contrast between none and some, while spending two classes on only 11 extreme districts.

---

## Question 3 – Province against district

**(a) Weighted provincial shares** (Islamabad grouped with Punjab, from the household file):

| Province | Share of households receiving foreign remittances |
|---|---|
| Khyber Pakhtunkhwa | **12.7%** |
| Punjab (incl. Islamabad) | **5.6%** |
| Sindh | **0.3%** |
| Balochistan | **0.4%** |

**(b)** `figures/fig2_q3_province_vs_district.svg`: districts beside provinces, one common colour scale (the Question 2 classes). The unsurveyed units stay gray.

![Fig 2](figures/fig2_q3_province_vs_district.svg)

**(c) What the province map hides (65 words):** It hides variation within provinces. Khyber Pakhtunkhwa's 12.7% averages districts from 1.8% to 37.7%; Hangu, at 37.7%, is about three times the average. Punjab's 5.6% hides Gujrat at 29.1%. Sindh and Balochistan look uniformly low, yet 21 of Sindh's and 22 of Balochistan's districts show exactly zero, with maxima of only 2.0% and 2.3%. One colour per province also erases where remittance dependence is concentrated.

---

## Question 4 – Your focus district: Tando Allah Yar

**(a)**

| Item | Value |
|---|---|
| Survey-weighted share receiving foreign remittances | **0.0%** (no household reports it) |
| Households in the file | **88** |
| Fisher–Jenks class (1 = lowest) | **1** (0.0 to 2.7%) |

**(b) Does a zero share mean no household receives money from abroad? (71 words):** No. A zero is a sample estimate: none of the 88 sampled households reported foreign remittance income. A rare share can be missed in a sample of this size (effective sample about 77). The 95% upper bound is about 3.4% by the rule of three, or 4.8% with a Wilson interval. Tando Allah Yar therefore likely has low incidence, not necessarily none, and sits in class 1 with 28 non-zero districts.

---

## Question 5 – Critique and redesign

**Three weaknesses of the Fisher–Jenks map (Chapter 7 checklist):**
1. **Classification.** Class 1 merges all 43 zero districts with 28 districts of up to 2.7% (71 of 126 districts, 56%). The key contrast between none and some is lost, and the top two classes hold only 11 districts.
2. **Sample sizes and uncertainty.** Every district is shown as one precise colour. Seven districts have fewer than 50 households (marked only by a small dot), and 116 of 126 district 95% intervals contain at least one class break, so many class assignments are statistically uncertain.
3. **Area is not people.** Large, sparsely populated districts and the gray unsurveyed areas dominate the visual impression, while small, densely populated districts are hard to see.

**Most serious weakness:** ignoring sampling uncertainty, which makes the class boundaries look more reliable than they are.

**Redesigned figure** (`figures/fig3_q5_redesign_intervals.svg`): all 126 districts ordered by weighted share, each with a 95% confidence interval, coloured by Fisher–Jenks class, break lines drawn, districts with fewer than 50 households ringed in red, and the focus district labeled.

![Fig 3](figures/fig3_q5_redesign_intervals.svg)

**What the redesign shows and what it gives up (122 words):** The redesign shows what the map hides: uncertainty. The median interval is 7.1 percentage points wide, and 116 of 126 intervals contain a Fisher–Jenks break, so neighbouring classes are mostly not statistically distinguishable. It also shows the real shape of the data, a large block of zeros followed by a long right tail, and flags the thinly sampled districts. Tando Allah Yar's zero turns into a plausible range of 0 to 4.8%. It gives up geography: the reader can no longer see where high-remittance districts cluster, and most districts cannot be named at this size. The intervals also assume simple random sampling adjusted only by the Kish effective sample size; they ignore clustering within sampling units, so true uncertainty is probably larger.
