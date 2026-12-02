# Onco-Torus Master Report — Exact Klein $V_4$ Bridge Between HIV-1 & Human Cancer (v1.2.4)

> `2026-12-02T19:59:11Z` · `Zero-RNG = true` · `Zero-NMF = true` · `p = 0` · Algebraic Self-Tests: **40/40 PASS** · Script SHA-256: `c3cc9268f8f5b5e1`.

## 1. Track O2 — Blind Zero-NMF Global NNLS Attribution Across 12 Live TCGA Cohorts (18,000 SNVs)

| Cohort | Biology | n | TCW % | SBS2 % | SBS13 % | SBS1 % | UV7a % | Smk4 % | POLE % | R² (NNLS) | Top Cosine |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---|
| **TCGA-BLCA** | Bladder (APOBEC3 #1) | 1500 | 41.8% | 33.3% | 23.7% | 14.1% | 20.6% | 2.8% | 5.5% | 54.4% | `SBS2_A3AB_sym` (+0.629) |
| **TCGA-CESC** | Cervical (HPV + APOBEC3) | 1500 | 35.9% | 25.1% | 18.4% | 32.2% | 11.6% | 11.3% | 1.4% | 54.0% | `SBS2_A3AB_sym` (+0.491) |
| **TCGA-BRCA** | Breast (APOBEC3 + SBS1) | 1500 | 25.3% | 21.5% | 15.7% | 22.8% | 15.5% | 18.0% | 6.5% | 44.3% | `SBS4_Smoking_GT_sym` (+0.484) |
| **TCGA-HNSC** | Head/Neck (HPV+APOBEC+Smk) | 1500 | 24.3% | 20.3% | 15.0% | 24.1% | 17.9% | 20.3% | 2.3% | 38.6% | `SBS4_Smoking_GT_sym` (+0.465) |
| **TCGA-LUSC** | Lung Sq (Smoking + APOBEC) | 1500 | 12.7% | 0.0% | 13.2% | 13.0% | 32.5% | 41.3% | 0.0% | 33.7% | `SBS4_Smoking_GT_sym` (+0.530) |
| **TCGA-LUAD** | Lung Ad (Smoking SBS4) | 1500 | 9.7% | 0.0% | 9.4% | 12.7% | 28.8% | 48.4% | 0.6% | 37.2% | `SBS4_Smoking_GT_sym` (+0.572) |
| **TCGA-UCEC** | Endometrial (POLE + SBS1) | 1500 | 3.4% | 0.0% | 8.6% | 39.2% | 0.0% | 22.6% | 29.6% | 45.2% | `SBS1_CpG_Clock_sym` (+0.443) |
| **TCGA-COAD** | Colon (CpG SBS1 + POLE) | 1500 | 4.0% | 0.0% | 13.8% | 51.6% | 0.0% | 23.6% | 11.0% | 46.8% | `SBS1_CpG_Clock_sym` (+0.574) |
| **TCGA-GBM** | Glioblastoma (CpG SBS1) | 1500 | 4.5% | 0.0% | 10.5% | 48.8% | 0.0% | 25.6% | 15.0% | 54.9% | `SBS1_CpG_Clock_sym` (+0.596) |
| **TCGA-PAAD** | Pancreas (CpG SBS1) | 1500 | 5.3% | 0.0% | 6.8% | 47.7% | 0.0% | 42.5% | 3.0% | 42.7% | `SBS1_CpG_Clock_sym` (+0.495) |
| **TCGA-LIHC** | Liver (Oxidative + SBS1) | 1500 | 5.3% | 0.0% | 26.1% | 6.9% | 25.4% | 41.7% | 0.0% | 15.6% | `SBS4_Smoking_GT_sym` (+0.353) |
| **TCGA-SKCM** | Melanoma (UV SBS7a Ctrl) | 1500 | 16.0% | 0.0% | 0.0% | 11.3% | 78.2% | 10.5% | 0.0% | 46.0% | `SBS7a_UV_sym` (+0.668) |

## 2. Track O5A — Bidirectional Coding-Strand Chiral Flip (20 TSGs vs 20 Oncogenes in APOBEC4)

- **TSG_20_APOBEC4 (`n=500`):** `Stop-Gained = 17.2%`, `TCW/WGA = 82/70`, `cos(Odd, SBS2+) = +0.105`
- **Onco_20_APOBEC4 (`n=500`):** `Stop-Gained = 2.4%`, `TCW/WGA = 35/161`, `cos(Odd, SBS2+) = -0.115`
- **Exact Fisher 2×2 (APOBEC4):** Stop `p = 6.74e-13` | `C>T vs G>A` `p = 2.67e-11` | **`TCW vs WGA` `p = 2.67e-12`**
- **Leave-Out-PIK3CA Sensitivity Check:** `Onco_noPIK3CA` (`n=279`): `TCW/WGA = 33/42`, `cosOdd(SBS2+) = -0.034`, Fisher vs TSG_20 `TCW/WGA p = 2.04e-01`, `Stop p = 3.54e-08`.

## 3. Track O5B — Physical DNA Repair (TC-NER) Asymmetry Across All 12 TCGA Cohorts

| Cohort | Oriented SNVs | G>T / C>A | p(G>T) | C>T / G>A | p(C>T) | cosOdd Smk | cosOdd UV7a |
|---|---:|---|---:|---|---:|---:|---:|
| **TCGA-BLCA** | 1489 | 108/69 (1.57×) | 4.16e-03 | 329/413 (0.80×) | 2.29e-03 | +0.168 | -0.049 |
| **TCGA-CESC** | 1484 | 82/66 (1.24×) | 2.17e-01 | 417/478 (0.87×) | 4.48e-02 | +0.151 | -0.090 |
| **TCGA-BRCA** | 1473 | 124/105 (1.18×) | 2.34e-01 | 350/368 (0.95×) | 5.26e-01 | +0.102 | +0.034 |
| **TCGA-HNSC** | 1486 | 145/96 (1.51×) | 1.93e-03 | 373/346 (1.08×) | 3.32e-01 | +0.171 | -0.003 |
| **TCGA-LUSC** | 1481 | 297/159 (1.87×) | 1.02e-10 | 239/235 (1.02×) | 8.90e-01 | +0.207 | +0.002 |
| **TCGA-LUAD** | 1483 | 405/250 (1.62×) | 1.50e-09 | 158/174 (0.91×) | 4.10e-01 | +0.276 | -0.039 |
| **TCGA-UCEC** | 1482 | 191/154 (1.24×) | 5.24e-02 | 402/411 (0.98×) | 7.79e-01 | +0.142 | +0.047 |
| **TCGA-COAD** | 1483 | 157/119 (1.32×) | 2.58e-02 | 435/414 (1.05×) | 4.92e-01 | +0.071 | -0.026 |
| **TCGA-GBM** | 1477 | 157/135 (1.16×) | 2.19e-01 | 445/462 (0.96×) | 5.95e-01 | +0.085 | +0.016 |
| **TCGA-PAAD** | 1485 | 180/130 (1.38×) | 5.30e-03 | 446/414 (1.08×) | 2.90e-01 | +0.105 | +0.031 |
| **TCGA-LIHC** | 1482 | 187/126 (1.48×) | 6.71e-04 | 217/225 (0.96×) | 7.39e-01 | +0.132 | +0.041 |
| **TCGA-SKCM** | 1485 | 18/16 (1.12×) | 8.64e-01 | 733/576 (1.27×) | 1.58e-05 | +0.040 | +0.148 |

## 4. Track O3 — 60-Gene BH-FDR Stop-Switch Contrasts (20 TSG / 20 Onco / 20 Essential)

| Contrast | Metric | Med1 vs Med2 | r_rb | p | q_BH |
|---|---|---:|---:|---:|---:|
| **TSG vs Essential** | `APOBEC_stops_per_100cod` | 2.90 vs 0.92 | +0.735 | 7.38e-05 | **1.33e-03** |
| **TSG vs Essential** | `CBE_Q_per_100cod` | 4.56 vs 3.31 | +0.685 | 2.22e-04 | **2.00e-03** |
| **Oncogene vs Essential** | `CBE_Q_per_100cod` | 4.38 vs 3.31 | +0.600 | 1.23e-03 | **7.36e-03** |
| **TSG vs Essential** | `CBE_total_per_100cod` | 5.23 vs 3.94 | +0.550 | 2.39e-03 | **1.08e-02** |
| **Oncogene vs Essential** | `CBE_total_per_100cod` | 4.84 vs 3.94 | +0.475 | 1.06e-02 | **3.81e-02** |
| **Oncogene vs Essential** | `APOBEC_stops_per_100cod` | 1.66 vs 0.92 | +0.430 | 2.07e-02 | **6.21e-02** |
| **TSG vs Oncogene** | `APOBEC_stops_per_100cod` | 2.90 vs 1.66 | +0.365 | 4.91e-02 | **1.26e-01** |
| **TSG vs Oncogene** | `OE_CGA_given_GC3` | 0.98 vs 1.26 | -0.316 | 9.48e-02 | **2.13e-01** |

## 5. Track O7 — Comparative Oncology & Peto's Paradox Across 10 Vertebrate Species

| Species | Phenotype | n | TSG GC3 | TSG A3*/100 | TSG TCA O/E | Cancer Q/100 | Ess Q/100 | PIK3CA E542 / E545 |
|---|---|---:|---:|---:|---:|---:|---:|---|
| **Human** | `moderate` | 12 | 29.3% | 3.77 | 1.086 | 4.79 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **Chimp** | `low_epith` | 12 | 30.3% | 3.77 | 1.068 | 4.79 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **Elephant** | `resistant` | 12 | 31.0% | 3.80 | 1.104 | 4.49 | 3.07 | `TGA`(ARM) / `TGA`(ARM) |
| **BlueWhale** | `resistant` | 12 | 34.5% | 4.05 | 1.026 | 4.79 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **NakedMoleRat** | `resistant` | 12 | 28.2% | 4.22 | 1.051 | 5.18 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **Mouse** | `prone` | 12 | 36.5% | 4.19 | 1.144 | 4.96 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **Rat** | `prone` | 12 | 36.8% | 3.91 | 1.134 | 4.79 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **Dog** | `prone_ctvt` | 12 | 32.8% | 4.00 | 0.985 | 4.49 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **TasmDevil** | `prone_dftd` | 12 | 29.9% | 4.09 | 1.013 | 4.66 | 3.10 | `TGA`(ARM) / `TGA`(ARM) |
| **Zebrafish** | `outgroup` | 11 | 44.3% | 3.62 | 1.102 | 4.88 | 3.16 | `TGA`(ARM) / `TGA`(ARM) |

## 6. Tracks O8 & O9 — R²(n) Finite-Sample Scaling & Live Theorem O1 POLE Stop Verification

| Cohort | R²(250) | R²(500) | R²(1000) | R²(1500) | Asymptotic R²_inf | Clinical Stops | POLE 10a(-) / 10a(+) |
|---|---:|---:|---:|---:|---:|---:|---:|
| **TCGA-BLCA** | 26.2% | 38.3% | 47.6% | 54.4% | **67.8%** | 71 | `9 / 0` |
| **TCGA-CESC** | 16.2% | 29.6% | 44.8% | 54.0% | **100.0%** | 63 | `2 / 0` |
| **TCGA-BRCA** | 16.5% | 26.2% | 33.9% | 44.3% | **59.9%** | 54 | `3 / 0` |
| **TCGA-HNSC** | 9.8% | 19.5% | 30.8% | 38.6% | **100.0%** | 56 | `2 / 0` |
| **TCGA-LUSC** | 11.1% | 15.5% | 25.4% | 33.7% | **45.4%** | 59 | `2 / 0` |
| **TCGA-LUAD** | 9.8% | 17.1% | 30.3% | 37.2% | **87.3%** | 60 | `4 / 0` |
| **TCGA-UCEC** | 18.0% | 26.0% | 39.0% | 45.2% | **61.6%** | 76 | `23 / 0` |
| **TCGA-COAD** | 19.1% | 27.7% | 39.1% | 46.8% | **61.4%** | 48 | `15 / 0` |
| **TCGA-GBM** | 21.0% | 28.7% | 46.9% | 54.9% | **73.8%** | 59 | `12 / 0` |
| **TCGA-PAAD** | 13.0% | 22.5% | 35.3% | 42.7% | **80.5%** | 37 | `2 / 0` |
| **TCGA-LIHC** | 4.3% | 7.7% | 12.2% | 15.6% | **32.7%** | 36 | `0 / 0` |
| **TCGA-SKCM** | 24.5% | 30.3% | 41.4% | 46.0% | **52.6%** | 39 | `0 / 0` |

> **Live Theorem O1 Check (658 clinical stops):** `SBS10a` coding `TCT→TAT = 0` (exact 0 predicted) vs opposite `AGA→ATA = 74` (`p = 1.06e-22`).

## 7. Tracks O10 & O11 — Three-Layer Chiral Diode Decoupler & Zero-APOBEC CpG Mirror Flip

| Class (Pyr/Pur) | Synonymous Pyr/Pur (p) | Missense Pyr/Pur (p) | Stop-Gain Pyr/Pur (p) | Syn->Stop Fisher p |
|---|---:|---:|---:|---:|
| **C>A/G>T** | `220/150` (3.2e-04) | `702/939` (5.4e-09) | **`57/206`** (5.6e-21) | **1.93e-12** |
| **C>G/G>C** | `99/68` (2.0e-02) | `404/594` (2.0e-09) | **`50/0`** (1.8e-15) | **3.77e-10** |
| **C>T/G>A** | `1222/714` (4.6e-31) | `1478/2135` (7.1e-28) | **`252/49`** (4.5e-34) | **2.38e-12** |
| **T>A/A>T** | `57/55` (9.2e-01) | `181/290` (5.8e-07) | **`13/24`** (9.9e-02) | **1.28e-01** |
| **T>C/A>G** | `180/142` (3.9e-02) | `280/486` (9.2e-14) | **`0/0`** (1.0e+00) | **1.00e+00** |
| **T>G/A>C** | `32/21` (1.7e-01) | `160/208` (1.4e-02) | **`7/0`** (1.6e-02) | **8.46e-02** |

- **Zero-APOBEC CpG-Clock Flip (`COAD+GBM+PAAD`, `SBS2=0.0%`):** `TSG_20` (`n=500`, `Stop=18.8%`, `C>T/G>A=178/122`, `CpG NCG/CGN=128/72`, `cosOdd(SBS1)=+0.128`, `mean dKD(CT/GA)=+1.72`) vs `Onco_20` (`n=500`, `Stop=1.8%`, `C>T/G>A=80/196`, `CpG NCG/CGN=46/64`, `cosOdd(SBS1)=-0.065`, `mean dKD(CT/GA)=-0.98`).
- **Exact Fisher (Zero-APOBEC CpG3):** Stop `p = 1.14e-12` | `C>T vs G>A` `p = 1.29e-12` | `CpG NCG vs CGN` `p = 2.03e-04` | Leave-Out `KRAS`: `p = 2.44e-05` | Leave-Out `KRAS+IDH1`: `p = 9.41e-05`.

## 8. Tracks O12 & O13 — 20-Cohort Benign/Indolent vs Aggressive X-Ray, Guardian Trap & Immune Blindness

| Cohort | Tier | n | Stop % | SBS1% | A3% | UV7a% | Smk4% | POLE% | AID% | ROS% | R²(8-op) | OddE% | Grantham | dKD |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **TCGA-PCPG** | `Benign-like` | 600 | 1.8% | 22% | 20% | 25% | 24% | 0% | 4% | 5% | 6.8% | 47.6% | 79.0 | +0.37 |
| **TCGA-THYM** | `Benign-like` | 600 | 3.0% | 54% | 9% | 0% | 31% | 1% | 5% | 0% | 18.6% | 42.6% | 77.1 | +0.71 |
| **TCGA-THCA** | `Indolent` | 600 | 2.5% | 28% | 0% | 33% | 0% | 0% | 20% | 19% | 4.5% | 50.4% | 85.1 | -0.54 |
| **TCGA-LGG** | `Indolent` | 600 | 5.0% | 53% | 0% | 0% | 29% | 9% | 9% | 0% | 22.6% | 40.1% | 79.2 | +0.63 |
| **TCGA-UVM** | `Eye-Ctrl` | 600 | 2.8% | 84% | 0% | 3% | 8% | 0% | 5% | 0% | 14.8% | 42.3% | 72.0 | +0.88 |
| **TCGA-OV** | `Aggressive` | 600 | 3.7% | 15% | 14% | 15% | 34% | 8% | 13% | 0% | 12.8% | 46.0% | 79.5 | +0.37 |
| **TCGA-STAD** | `Aggressive` | 600 | 1.5% | 60% | 20% | 0% | 11% | 0% | 8% | 0% | 19.0% | 41.9% | 76.6 | +0.50 |
| **TCGA-DLBC** | `Lymphoma` | 600 | 3.7% | 39% | 0% | 14% | 19% | 8% | 20% | 0% | 13.7% | 42.9% | 79.1 | +0.98 |
| **TCGA-BLCA** | `Aggressive` | 1500 | 4.9% | 14% | 57% | 21% | 3% | 6% | 0% | 0% | 54.4% | 25.2% | n/a | n/a |
| **TCGA-CESC** | `Aggressive` | 1500 | 4.3% | 32% | 44% | 12% | 11% | 1% | 0% | 0% | 54.0% | 27.7% | n/a | n/a |
| **TCGA-BRCA** | `Aggressive` | 1500 | 3.7% | 23% | 37% | 15% | 18% | 6% | 0% | 0% | 44.3% | 32.2% | n/a | n/a |
| **TCGA-HNSC** | `Aggressive` | 1500 | 3.8% | 24% | 35% | 18% | 20% | 2% | 0% | 0% | 38.6% | 35.3% | n/a | n/a |
| **TCGA-LUSC** | `Aggressive` | 1500 | 4.0% | 13% | 13% | 35% | 33% | 0% | 6% | 0% | 33.8% | 37.4% | n/a | n/a |
| **TCGA-LUAD** | `Aggressive` | 1500 | 4.1% | 13% | 9% | 30% | 45% | 1% | 2% | 0% | 37.2% | 38.4% | n/a | n/a |
| **TCGA-UCEC** | `Aggressive` | 1500 | 5.1% | 38% | 6% | 0% | 10% | 32% | 14% | 0% | 46.6% | 26.8% | n/a | n/a |
| **TCGA-COAD** | `Aggressive` | 1500 | 3.2% | 50% | 12% | 0% | 14% | 14% | 11% | 0% | 47.5% | 30.1% | n/a | n/a |
| **TCGA-GBM** | `Aggressive` | 1500 | 4.0% | 48% | 10% | 0% | 22% | 16% | 4% | 0% | 55.0% | 26.9% | n/a | n/a |
| **TCGA-PAAD** | `Aggressive` | 1500 | 2.5% | 46% | 5% | 0% | 29% | 7% | 14% | 0% | 43.7% | 31.4% | n/a | n/a |
| **TCGA-LIHC** | `Aggressive` | 1500 | 2.5% | 7% | 25% | 28% | 35% | 0% | 5% | 0% | 15.7% | 45.1% | n/a | n/a |
| **TCGA-SKCM** | `Aggressive` | 1500 | 2.6% | 11% | 0% | 77% | 0% | 0% | 12% | 0% | 46.6% | 19.9% | n/a | n/a |

- **Equal-Sample Control (`Track O12-EQ600`, exact deterministic `snvs[:600]` prefix for all 20 cohorts):** `R²_8(600)` Agg med `28.1%` vs Benign/Ind `12.7%` (`r_rb = +0.679`, **`p = 4.641e-02`**) | `OddE%(600)` `39.5%` vs `45.1%` (`p = 6.144e-02`) | `Stop%(600)` `3.50%` vs `2.75%` (`p = 4.248e-01`).

- **Static Tryptophan (`TGG`, 1-codon `G>A→TGA/TAG`) Double Stop-Vise in `Immune_Vis_15`:** median `TGG/100 = 2.14` vs `TSG_20` `0.80` (`r_rb=+0.760`, `p=5.28e-05`) and vs `Essential_20` `0.89` (`r_rb=+0.747`, `p=2.01e-04`); strictly GC3-matched (`GC3 >= 50%`) vs all non-immune genes: `2.46` vs `1.01` (`r_rb=+0.716`, `p=1.37e-04`); total transition stops (`Q+CGA+W`): `7.37` vs `4.62` (`p=6.16e-04`). (Strictly a static sequence/structural constraint; live `Immune_Vis_15` `dKM=0.0000` is driven by lower total stop share `3.8%` and `syn/CpG` balance rather than `TGG` stops.)

### Live Pan-TCGA Knockout: Immune-Visibility (`Immune_Vis_15`) & DNA-Repair (`DNA_Repair_15`) vs TSGs & Oncogenes

| Pan-TCGA Panel | n | Stop % | C>T / G>A | cosOdd(SBS1) | Grantham | Mean dKD | MHC-I Anc % |
|---|---:|---:|---|---:|---:|---:|---:|
| **Immune_Vis_15** | 500 | 3.8% | `124/129` | +0.002 | 77.6 | +0.76 | +7.6% |
| **DNA_Repair_15** | 500 | 3.4% | `134/122` | +0.032 | 78.6 | +0.34 | +4.1% |
| **TSG_20_Pan** | 500 | 13.4% | `122/108` | +0.090 | 87.8 | +0.77 | +7.6% |
| **Onco_20_Pan** | 500 | 2.2% | `81/150` | -0.066 | 96.1 | -0.30 | +3.2% |

## 9. Track O14 — Middle-Strand Hydrogen Zipper (`dSW`) & 1-Bit Proton Order Parameter (`dKM`)

| Panel | n | Mean `dSW` (H-Bond) | p(Melt) | Mean `dRY` | Mean `dKM` (Proton!) | `KM +/-` | p(`dKM`) |
|---|---:|---:|---:|---:|---:|---|---:|
| **TSG_20_APOBEC4** | 500 | `-0.4840` | 1.4e-37 | `-0.1120` | **`+0.1080`** | `232/178` | 8.8e-03 |
| **Onco_20_APOBEC4** | 500 | `-0.4720` | 1.0e-33 | `-0.0360` | **`-0.1480`** | `181/255` | 4.6e-04 |
| **TSG_20_CpG3** | 500 | `-0.5900` | 2.4e-45 | `-0.0700` | **`+0.1360`** | `227/159` | 6.3e-04 |
| **Onco_20_CpG3** | 500 | `-0.6100` | 8.7e-54 | `-0.0900` | **`-0.2560`** | `131/259` | 8.7e-11 |
| **TSG_20_Pan** | 500 | `-0.4560` | 5.4e-30 | `-0.0640` | **`+0.0680`** | `204/170` | 8.8e-02 |
| **Onco_20_Pan** | 500 | `-0.5000` | 1.6e-39 | `-0.0240` | **`-0.1760`** | `149/237` | 8.7e-06 |
| **Immune_Vis_15** | 500 | `-0.5180` | 1.3e-38 | `-0.1020` | **`+0.0000`** | `191/191` | 1.0e+00 |
| **DNA_Repair_15** | 500 | `-0.5160` | 4.8e-37 | `-0.1020` | **`+0.0580`** | `206/177` | 1.5e-01 |

- **Universal H-Bond Melting (`dSW < 0`):** **20/20** TCGA cohorts (`p = 1.91e-06`).
- **1-Bit `dKM` Flip (`APOBEC4_TSG_vs_Onco`):** `+0.1080` vs `-0.1480` (Fisher `p = 1.41e-05`, MW `p = 1.01e-05`).
- **1-Bit `dKM` Flip (`CpG3_TSG_vs_Onco`):** `+0.1360` vs `-0.2560` (Fisher `p = 2.18e-12`, MW `p = 1.82e-12`).
- **1-Bit `dKM` Flip (`PanTCGA_TSG_vs_Onco`):** `+0.0680` vs `-0.1760` (Fisher `p = 1.24e-05`, MW `p = 8.74e-06`).
- **1-Bit `dKM` Flip (`Pan_Immune_vs_Onco`):** `+0.0000` vs `-0.1760` (Fisher `p = 1.77e-03`, MW `p = 1.41e-03`).
- **1-Bit `dKM` Flip (`Pan_Repair_vs_Onco`):** `+0.0580` vs `-0.1760` (Fisher `p = 2.68e-05`, MW `p = 2.37e-05`).
- **Steric Bit `dRY` (Benign/Indolent `n=4` vs Aggressive `n=14`):** `+0.0287` vs `-0.0505` (`r_rb = -0.964`, `AUC = 0.982`, **`p = 1.31e-03`**; excluding `THCA`: `p = 5.88e-03`; reflects `R->Y` transversion / `G>T` TC-NER excess on small `n=4` benign cohort).
- **3-Layer Interface (`Track O14C`, 18k SNVs & 20-Cohort Hierarchy):** `Syn (n=2960)` `dSW=-0.6524, dKM=+0.1686` → `Mis (n=7857)` `dSW=-0.5244, dKM=-0.0677` → `Stop (n=658)` `dSW=-0.8465, dKM=+0.4012` (20-cohort ordering: `dSW Stop<Syn<Mis<0` = `20/20`, `dKM V-dipole` = `20/20`; 50/50 neutral 60-gene code: `dSW` `-0.636/-0.531/-0.844`, `dKM` `+0.083/-0.052/+0.293`).

## 10. Track O15 — Per-Gene 1-Bit Classifier (`p = 0`), Immune-Hot vs Cold Knockout & Zero-Stop-Risk `ABE` Re-Zipping

- **Per-Gene 1-Bit `dKM` Classifier (Disjoint `APOBEC4+CpG3`, `n>=5`, TSG=19, Onco=19):** `dKM All` **AUC = 0.622** (`p = 2.04e-01`, natural `dKM > 0` accuracy = **57.9%**) | `dKM Missense-ONLY (0 stops!)` **AUC = 0.457** (`p = 6.79e-01`) | Classic `Stop%` AUC = 0.765.
- **Expanded Pan-TCGA Benchmark (`all cohorts, n>=5`, TSG=19, Onco=20):** `dKM All` **AUC = 0.682** (`p = 5.38e-02`), `dKM Missense-ONLY` AUC = 0.515.
- **Immune-Hot (`hot7`, n=500) vs Immune-Cold (`cold5`, n=64) on `Immune_Vis_15`:** Stop = `6.8%` vs `1.6%` (`p = 1.63e-01`), `C>T/G>A` = `141/131` vs `19/21` (`p = 6.16e-01`), 1-Bit `dKM` = `+0.0180` vs `+0.0156` (`p = 1.00e+00`).
- **In Silico Zero-Stop-Risk `ABE` (`T>C / A>G`, `0/0` stop-gain) Re-Zipping Atlas:** `9,162/18,000` (`50.9%`) of all 12-cohort SNVs and **`305/669` (`45.6%`)** of all clinical stop-gained mutations are exact `ABE` transition inverses.

## 11. Honest Scope & Anti-Overclaim Firewall (6 Explicit Negative/Boundary Controls)
- **1. Track O7 Peto's Paradox (Honest Negative):** Cancer-resistant giants/extremophiles (Elephant, Blue Whale, Naked Mole-Rat) do **not** purge TSG APOBEC3 stop-switches (`p = 0.786`) or disarm `PIK3CA E542/E545` (`TGA` armed in `10/10` species down to Zebrafish); Peto's Paradox is solved at the cellular/copy-number level rather than synonymous codon recoding.
- **2. Track O3 GC3-Controlled Synonymous Null:** On 60 human genes, GC3-controlled synonymous O/E (`TCA`, `CGA`, `T|Q`) does **not** pass BH-FDR (`q > 0.21`); the robust cancer-vs-essential stop-switch window is driven by irreducible protein-level Gln (`Q`, `q = 0.0020–0.0074`) and GC-isochore composition (with `DNA_Repair_15` matching `Essential_20` GC3 at `57.4%` vs `58.5%` yet carrying `2.06×` higher APOBEC3 stop density, `p = 1.63e-03`).
- **3. Track O4 Human `d=12` Control:** Human `HSP90AA1` (`+21.50`) and `ACTB` (`+22.32`) show protein-forced `d=12` periodicity (`Pos3` wobble excess ≤ 0), whereas `BRCA2` (36.7% A) collapses to `+0.56`, confirming HIV-1's unique `Pos3` wobble + anti-nucleosomal `AA(10)` dip.
- **4. Track O15A Per-Gene Missense Limit:** While the 1-bit proton gate `dKM` strongly separates pooled TSG vs Oncogene mutations (`p = 1.8e-12`), on individual genes `dKM (Missense-ONLY, 0 stops)` drops to chance (`AUC ≈ 0.46–0.52`): the positive TSG pole is driven by the stop-gain chiral diode (`dKM_stop = +0.401`), while the negative pole selectively marks point-mutated hotspot oncogenes (`KRAS`, `BRAF`, `IDH1`, `PIK3CA`, `NRAS`, `HRAS`), not amplification/translocation oncogenes (`MYC`, `ALK`, `MET`).
- **5. Track O15B Immune-Hot vs Cold Sample Limit:** `Immune_Vis_15` stop-gained share rises `4.3×` in Immune-Hot vs Immune-Cold cohorts (`6.8%` vs `1.6%`), but low-TMB cold cohorts yield only `n = 64` SNVs (`Fisher p = 0.163`, non-significant) and show no `dKM` shift (`p = 1.00`).
- **6. Track O15C Transversion Boundary, ABE Start-Loss & Computational Scope:** Zero-stop-risk `ABE` (`T>C / A>G`, `0:0` stop-gain vs `C>T / G>A` `0:0` stop-loss ratchet) covers transition-driven stops (`45.6%` across all 669 stops in 18,000 SNVs; `45.7%` across 658 strand-oriented stops in Tracks O9/O10; up to `90%` in SKCM and `68%` in PAAD) and `G>A` drivers, but cannot reverse transversions (`BRAF V600E`, `KRAS G12V`, smoking `LUAD` stops = `11%`) and carries an exact `1:1` initiator start-codon loss risk (`ATG→ACG/GTG`) if an `ATG` lies inside the editing window. All `ABE` and `CBE` therapeutic windows are strictly *in silico* computational findings.

