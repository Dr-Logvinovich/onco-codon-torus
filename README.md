# Onco-Torus Framework (`onco-codon-torus`)

[![Verify Onco-Torus Engine (40/40 Proofs & 16 Tracks)](https://github.com/Dr-Logvinovich/onco-codon-torus/actions/workflows/verify.yml/badge.svg)](https://github.com/Dr-Logvinovich/onco-codon-torus/actions/workflows/verify.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero-RNG](https://img.shields.io/badge/Zero--RNG-100%25%20Deterministic-brightgreen.svg)](#reproducibility--cryptographic-audit)
[![Zero-NMF](https://img.shields.io/badge/Zero--NMF-p%20%3D%200-purple.svg)](#1-zero-nmf-pan-cancer-attribution-tc-ner-radar--hivcancer-bridge)
[![Theorems O0-O10](https://img.shields.io/badge/Algebraic%20Proofs-40%2F40%20PASS-success.svg)](#theorems-o0o10-4040-machine-verified-proofs)
[![TCGA Scale](https://img.shields.io/badge/TCGA-20%20Cohorts%20%C2%B7%2027%2C364%20SNVs-informational.svg)](#visual-atlas--empirical-discoveries)
[![Genomics Scale](https://img.shields.io/badge/Genomics-90%20RefSeq%20Genes%20%C2%B7%2010%20Species-orange.svg)](#4-60-gene-stop-switch-atlas--human-d12-perez-resonance-control)

**The Onco-Torus Framework: Exact Klein $`V_4`$ Chirality, Genetic-Code Chiral Diodes, Zero-NMF Somatic Attribution, and the Middle-Strand Proton Interface Across 20 Human Cancer Cohorts**

> **Authors:** **Victor Logvinovich** ([ORCID: 0009-0007-2040-6955](https://orcid.org/0009-0007-2040-6955)) & **Jean-Claude Perez** ([ORCID: 0000-0001-6446-2042](https://orcid.org/0000-0001-6446-2042))
> **Manuscript (28 pp., 8 embedded 300-DPI figures):** [`onco_torus_paper.pdf`](onco_torus_paper.pdf) · [`onco_torus_paper.tex`](onco_torus_paper.tex)
> **Verification Engine:** [`onco_torus_probe.py`](onco_torus_probe.py) (`v1.2.4`, SHA-256: `c3cc9268f8f5b5e1`) importing the verified Klein $`V_4`$ spectral kernel [`hiv_torus_engine.py`](hiv_torus_engine.py)
> **Sealed Artifacts:** [`ONCO_TORUS_MASTER_REPORT.md`](results_onco/ONCO_TORUS_MASTER_REPORT.md) · [`ONCO_TORUS_FULL_RUN_LOG.txt`](results_onco/ONCO_TORUS_FULL_RUN_LOG.txt) · [`onco_verification_receipt.json`](results_onco/onco_verification_receipt.json)

---

## Contents

- [What We Discovered](#what-we-discovered)
- [Mathematical Architecture on the Codon Torus T₄³](#mathematical-architecture-on-the-codon-torus-t₄³)
- [Theorems O0–O10 (40/40 Machine-Verified Proofs)](#theorems-o0o10-4040-machine-verified-proofs)
- [Visual Atlas & Empirical Discoveries](#visual-atlas--empirical-discoveries)
  - [1. Zero-NMF Pan-Cancer Attribution, TC-NER Radar & HIV↔Cancer Bridge (Fig. 1)](#1-zero-nmf-pan-cancer-attribution-tc-ner-radar--hivcancer-bridge)
  - [2. Exact 1/R²(n) Noise Collapse & Live Clinical POLE Proof (Fig. 2)](#2-exact-1r²n-noise-collapse--live-clinical-pole-proof)
  - [3. Three-Layer Chiral Diode Rectification & Zero-APOBEC CpG Flip (Fig. 3)](#3-three-layer-chiral-diode-rectification--zero-apobec-cpg-flip)
  - [4. 60-Gene Stop-Switch Atlas & Human d=12 Perez Resonance Control (Fig. 4)](#4-60-gene-stop-switch-atlas--human-d12-perez-resonance-control)
  - [5. Comparative Oncology & Peto's Paradox Across 10 Vertebrates (Fig. 5)](#5-comparative-oncology--petos-paradox-across-10-vertebrates)
  - [6. 20-Cohort Benign-vs-Malignant X-Ray, Guardian Trap, TGG Stop-Vise & Grantham–Hydropathy Paradox (Fig. 6)](#6-20-cohort-benign-vs-malignant-x-ray-guardian-trap-tgg-stop-vise--granthamhydropathy-paradox)
  - [7. Middle-Strand V₄ Phase X-Ray: H-Bond Melting, Steric dRY & 1-Bit Proton Flip (Fig. 7)](#7-middle-strand-v₄-phase-x-ray-h-bond-melting-steric-dry--1-bit-proton-flip)
  - [8. Zero-Parameter Per-Gene 1-Bit Classifier, Immune-Hot/Cold & ABE Re-Zipping Atlas (Fig. 8)](#8-zero-parameter-per-gene-1-bit-classifier-immune-hotcold--abe-re-zipping-atlas)
- [Honest Scope: Six-Point Anti-Overclaim Firewall](#honest-scope-six-point-anti-overclaim-firewall)
- [Reproducibility & Cryptographic Audit](#reproducibility--cryptographic-audit)
- [Repository Structure](#repository-structure)
- [Companion Repositories & Citation](#companion-repositories--citation)

---

## What We Discovered

Standard cancer genomics relies on stochastic **Non-Negative Matrix Factorization (NMF)** fitted empirically to 96 pyrimidine-collapsed trinucleotide counts (COSMIC), which discards coding-strand chirality, cross-codon 6-mer context, and the algebraic architecture of the Standard Genetic Code.

By placing antiviral restriction enzymes (HIV-1 APOBEC3/ZAP) and human somatic oncogenesis onto the **same deterministic, simulation-free, zero-free-parameter** ($`p = 0`$, `Zero-RNG`, `Zero-NMF`) **Klein four-group** $`V_4`$ **manifold** on the double-stranded codon torus $`T_4^3 = (\mathbb{Z}/4\mathbb{Z})^3`$, we proved **12 exact algebraic laws (Theorems O0–O10 including Theorem O0B, `40/40 PASS`)** and audited them across **90 strictly disjoint human RefSeq genes**, **10 vertebrate species**, and **20 live NCI GDC TCGA cohorts** (**22,800** cohort SNVs + **4,564** targeted functional-panel SNVs, all anchored to Ensembl `hg38`):

1. **Exact Viral↔Cancer Algebraic Bridge & 16 Dark Self-Complementary Channels (Theorems O0 & O0B):** Every strand-coordinated mutagen generates an exact dyadic rational chiral norm in $`W_{--}`$ on the uniform $`4^8`$ 8-mer ensemble (e.g., APOBEC3 `SBS2` $`= 23/2^{22}`$, `SBS13` $`= 7/2^{20}`$, UV `SBS7a` $`= 1/2^{17}`$, `AID SBS84` $`= 4/2^{19}`$) and closed-form cross-talk cosines bridging HIV-1 and cancer — including $`\cos(\mathrm{SBS2}_{(-)}, \mathrm{HIV\text{-}A3F}) = +\sqrt{32/69}`$ and $`\cos(\mathrm{UV\text{-}SBS7a}, \mathrm{HIV\text{-}A3G}) = -1/\sqrt{3}`$. Exhaustive evaluation over all **192** oriented trinucleotide channels proves that exactly **16/192** self-complementary channels ($`\{\Delta\mathrm{SW}=0\} \cap \{X=\bar{Z}\}`$, including APOBEC3 `SBS13 TCA>TGA`) are algebraically dark in the symmetric equilibrium 6-mer flow ($`M_{\mathrm{sym}}(J) \equiv 0`$ on $`x_{\mathrm{unif}}`$), trapping 100% of their Frobenius energy inside the strand-odd sector in exactly two dyadic orbits ($`\{120,24\}/2^{22}`$ and $`\{84,20\}/2^{22}`$).
2. **The Standard Genetic Code Is a One-Way Chiral Diode (Theorems O1–O5):** Across all 96 COSMIC channels, **100% of active punctuation and charge-inversion channels violate mirror parity** (`0/54` symmetric stop-gain channels; `C>G/G>C` and `T>G/A>C` are exact `32:0` one-way stop rectifiers). **Alanine (`GCN`)** is the unique 100% mirror-symmetric amino acid (`12/12`). **B-cell `AID (RCY>RTY)`** has strictly `0` coding-strand stop channels (antibody safety). All **6/6** canonical substitution classes invert both **Kyte–Doolittle hydropathy** ($`\overline{\Delta\mathrm{KD}}`$) and **MHC-I hydrophobic anchor balance** across mirror strands.
3. **Blind Zero-NMF Pan-Cancer Attribution & Exact Noise Scaling (Tracks O2, O5B, O8):** Exhaustive active-set NNLS ($`2^6 - 1 = 63`$ and $`2^8 - 1 = 255`$ subsets) blindly recovers the true etiology of all 12 major cancers (`BLCA` 57.0% APOBEC3, `SKCM` 78.2% UV, `LUAD` 48.4% smoking, `UCEC` 29.6% POLE) without any NMF training, obeying the exact Poisson shot-noise scaling law $`1/R^2(n) = 1/R^2_\infty + c/n`$ ($`R^2_{\mathrm{fit}} = 0.9595\text{–}0.9999`$), while the odd sector $`M_{\mathrm{odd}}`$ acts as a physical **TC-NER repair radar** (`LUSC` $`1.87\times`$ `G>T/C>A`, $`p = 1.02\times 10^{-10}`$; `SKCM` $`1.27\times`$ `C>T/G>A`, $`p = 1.58\times 10^{-5}`$).
4. **Zero-Counterexample Clinical Confirmation of POLE & Class-Wide Diodes (Tracks O9 & O10):** Across 658 oriented clinical stops in 12 TCGA cohorts, `POLE SBS10a` yields **0 coding (`TCT>TAT`) vs 74 opposite (`AGA>ATA`) stops** ($`p = 1.06\times 10^{-22}`$), `POLE SBS10b` yields **64 vs 0**, `C>G/G>C` yields **50:0** ($`p = 1.8\times 10^{-15}`$), and `T>G/A>C` yields **7:0**. True in-frame neutral-normalized 3-layer decoupling resolves the *Synonymous Cancellation Mirage*, unmasking **1.78×** physical smoking TC-NER bias alongside **2.23–3.31×** residual `C>T` stop-diode amplification above the human exome's built-in **2.74×** neutral stop asymmetry.
5. **Universal TSG vs Oncogene Coding-Strand Mirror Flip (Tracks O5A & O11A):** Selection steers the exact same deamination chemistry onto opposite DNA strands: pyrimidine-strand hydrophobic/truncating knockouts in tumor suppressors (`TSG_20`) vs purine-strand hydrophilic/charge-inverting activations in oncogenes (`Onco_20`). This holds in both **APOBEC4** tumors (`TCW/WGA` $`p = 2.67\times 10^{-12}`$) and strictly **zero-APOBEC CpG-clock** tumors (`COAD+GBM+PAAD`, `SBS2 = 0.0%`: `C>T/G>A` $`p = 1.29\times 10^{-12}`$; live empirical missense $`\overline{\Delta\mathrm{KD}} = +1.72`$ vs $`-0.98`$, $`p = 4.86\times 10^{-10}`$; robust to leave-out `KRAS`, `IDH1`, and `TP53`).
6. **The Guardian Trap, Static `TGG` Double Stop-Vise & Grantham–Hydropathy Paradox (Tracks O3, O12, O13):** `DNA_Repair_15` matches `Essential_20` in GC3 composition (`57.4%` vs `58.5%`) yet carries **2.06× higher APOBEC3 stop-switch density** ($`p = 1.63\times 10^{-3}`$). Within `Immune_Vis_15`, heavy chains `HLA-A/B/C` are GC3-armored (`75.5%`), yet the class carries a **2.40–2.68× static Tryptophan (`TGG`, 1-codon `G>A→TGA/TAG`) double stop-vise** (median `2.14` vs `0.80` TSG / `0.89` Essential; strictly GC3-matched $`\ge 50\%`$: `2.46` vs `1.01`, $`p = 1.37\times 10^{-4}`$). In live Pan-TCGA tumors, oncogenes are **biochemically loud** (Grantham `96.1` vs TSG `87.8`, $`p = 4.40\times 10^{-2}`$) yet **hydrophilically anchor-stealthy** ($`\overline{\Delta\mathrm{KD}} = -0.30`$ vs $`+0.77`$, $`p = 9.19\times 10^{-3}`$). Matched equal-sample $`n = 600`$ control confirms $`>2\times`$ higher structured mutagenesis in aggressive vs benign/indolent cohorts ($`R^2_8(600) = 28.1`$% vs 12.7%, $`p = 4.64\times 10^{-2}`$).
7. **Universal H-Bond Melting, Steric $`\Delta\mathrm{RY}`$ Separation, 20/20 Neutral-Calibrated Hierarchy & 1-Bit Proton Flip (Theorems O6–O9; Track O14):** Decomposing the 4-base alphabet into Klein $`V_4`$ characters $`(\chi_{\mathrm{SW}}, \chi_{\mathrm{RY}}, \chi_{\mathrm{KM}})`$ yields exact orthogonality $`\mathbf{M}^T\mathbf{M} = 8I_3`$, an exact $`\delta`$-ladder ($`\delta = (3\log_2 3 - 2)/64`$) proving $`I(\mathrm{AA};\mathrm{SW}) = I(\mathrm{AA};\mathrm{KM}) = \frac{73}{32} - \frac{9}{32}\log_2 3 \approx 1.8355\text{ bits}`$ with **+13.0%** XOR synergy, and **93.53%** strand-odd dipole energy in second-position hydropathy. Live across **20/20** tumor cohorts, DNA universally melts triple H-bonds ($`\overline{\Delta\mathrm{SW}} < 0`$, $`p = 1.91\times 10^{-6}`$), obeys universal **20/20** code-anchored $`\Delta\mathrm{SW}`$ and $`\Delta\mathrm{KM}`$ V-dipole layer hierarchies (with somatic amplification above the spectrum-matched 50/50 neutral code), separates benign/indolent from aggressive cohorts on the steric bit $`\overline{\Delta\mathrm{RY}}`$ (`+0.0287` vs `-0.0505`, **`AUC = 0.982`**, $`p = 1.31\times 10^{-3}`$), and flips the single-bit proton gate $`\Delta\mathrm{KM}`$ between TSGs (`+0.136`) and oncogenes (`-0.256`, $`p = 1.82\times 10^{-12}`$).
8. **Thermodynamic Stop-Ratchet Duality, ABE Re-Zipping Atlas & Honest Negative Controls (Theorem O10; Tracks O7 & O15):** `C>T / G>A` is the unique canonical class with strictly **`0:0` stop-loss** (`3:2` stop-gain, absorbing into `TAA`), while `T>C / A>G` (Adenine Base Editing, ABE) is its exact mirror inverse with strictly **`0:0` stop-gain risk** (`3:2` stop-loss, bounded by an exact **`1:1` `ATG` start-loss risk** `ATG>ACG/GTG`). ABE chemically inverts **50.9%** (`9,162/18,000`) of pan-cancer SNVs and **45.6%** (`305/669`) of clinical stops (up to **90%** in `SKCM` and **68%** in `PAAD`). Simultaneously, **six explicit negative/boundary controls** — including an **honest negative result for codon-level Peto's Paradox** across 10 vertebrates ($`p = 0.786`$) — rigorously delimit the framework's exact scope.

---

## Mathematical Architecture on the Codon Torus T₄³

### 1. Klein Four-Group $`V_4`$ Spectral Decomposition of Adjacent Triplet Pairs
On the 64-triplet discrete 3-torus $`T_4^3 = (\mathbb{Z}/4\mathbb{Z})^3`$, the lag-3 adjacent triplet-pair matrix $`M \in \mathbb{R}_{\ge 0}^{64 \times 64}`$ transforms under two commuting involutions — $`5'\leftrightarrow 3'`$ reversal $`(TM)_{u,v} = M_{v,u}`$ and reverse-complementation $`(RM)_{u,v} = M_{r(v), r(u)}`$, plus $`S = TR`$ — splitting $`\mathbb{R}^{64 \times 64}`$ into four mutually orthogonal Frobenius eigenspaces:

$$
M = W_{++}(M) + W_{+-}(M) + W_{-+}(M) + W_{--}(M), \qquad W_{\sigma_T \sigma_R}(M) = \frac{1}{4}\bigl(M + \sigma_T TM + \sigma_R RM + \sigma_T \sigma_R SM\bigr)
$$

- $`M_{\mathrm{sym}} = W_{++} + W_{-+}`$ ($`R = +1`$, **Strand-Symmetric Sector**): Strand-invariant subspace used for blind Zero-NMF cohort attribution via exact global active-set NNLS over all $`2^K - 1`$ active subsets ($`63`$ for $`K=6`$; $`255`$ for $`K=8`$).
- $`M_{\mathrm{odd}} = W_{+-} + W_{--}`$ ($`R = -1`$, **Strand-Odd Sector**): Pure coding-strand asymmetry sector isolating physical TC-NER repair and evolutionary strand selection.
- **Exact Finite-Dose Polynomials:** Any trinucleotide editing process $`E`$ shifts $`\mathbb{E}[B(\varepsilon)] = \sum_{m=0}^{6} \varepsilon^m C_m^{(E)}`$ with $`\sum_{u,v}(C_m^{(E)})_{u,v} = 0`$ ($`m \ge 1`$) and analytical Jacobian $`J^{(E)} = C_1^{(E)} / N_0`$.

### 2. The Three-Bit Nucleotide $`V_4`$ Character Interface
Each nucleotide carries the three non-trivial characters of $`V_4 \cong \mathbb{Z}_2 \times \mathbb{Z}_2`$:
- **Hydrogen-Bond Zipper (strand-even):** $`\chi_{\mathrm{SW}}(b) = +1`$ for $`\lbrace \mathrm{G,C}\rbrace `$ (3 H-bonds), $`-1`$ for $`\lbrace \mathrm{A,T}\rbrace `$ (2 H-bonds).
- **Steric Ring Size (strand-odd):** $`\chi_{\mathrm{RY}}(b) = +1`$ for $`\lbrace \mathrm{A,G}\rbrace `$ (purines), $`-1`$ for $`\lbrace \mathrm{C,T}\rbrace `$ (pyrimidines).
- **Proton Gate (strand-odd, XOR product):** $`\chi_{\mathrm{KM}}(b) = \chi_{\mathrm{SW}}(b)\chi_{\mathrm{RY}}(b) = +1`$ for $`\lbrace \mathrm{G,T}\rbrace `$ (keto), $`-1`$ for $`\lbrace \mathrm{A,C}\rbrace `$ (amino).

Every oriented coding-strand substitution $`a \to b`$ maps to a 3-bit shift vector $`(\Delta\mathrm{SW}, \Delta\mathrm{RY}, \Delta\mathrm{KM}) \in \lbrace -1, 0, +1\rbrace^3`$, where $`\Delta\mathrm{SW} = -1`$ is H-bond melting ($`\mathrm{G:C} \to \mathrm{A:T}`$), $`\Delta\mathrm{SW} = +1`$ is re-zipping ($`\mathrm{A:T} \to \mathrm{G:C}`$), and $`\Delta\mathrm{KM} = +1`$ on `C>T` vs $`-1`$ on mirror `G>A`.

---

## Theorems O0–O10 (40/40 Machine-Verified Proofs)

All 12 theorems are proved deterministically over finite combinatorial spaces ($`4^8 = 65{,}536`$ 8-mers, $`192`$ oriented trinucleotide channels, $`64`$ codons, $`96`$ COSMIC channels, $`12`$ ordered single-base substitutions) in **Track O0** (`40/40 PASS`, tolerance $`< 10^{-12}`$ or exact integer equality):

| Theorem | Exact Algebraic Law | Key Closed-Form / Verified Identity |
|---|---|---|
| **O0** | Rational De Novo Chirality & HIV↔Cancer Bridge | $`\lVert W_{--}(\mathrm{SBS2}) \rVert_F^2 = 23/2^{22}`$; $`\lVert W_{--}(\mathrm{SBS13}) \rVert_F^2 = 7/2^{20}`$; $`\cos_{W_{--}}(\mathrm{SBS2}_{(-)}, \mathrm{A3F}) = +\sqrt{32/69}`$; $`\cos_{W_{--}}(\mathrm{UV\text{-}7a}, \mathrm{A3G}) = -1/\sqrt{3}`$; $`\cos_{W_{--}}(\mathrm{SBS1}_{\mathrm{cod}}, \mathrm{A3G}) = 0`$ |
| **O0B** | **16 Dark Self-Complementary Channels on $`x_{\mathrm{unif}}`$** | Exactly **16/192** channels satisfy $`M_{\mathrm{sym}}(J) \equiv 0 \iff \{\Delta\mathrm{SW}=0\} \cap \{X=\bar{Z}\}`$ (incl. `SBS13 TCA>TGA`, `TTA>A`), partitioning into 2 exact dyadic odd-space orbits: 8 heteropair $`\{120,24\}/2^{22}`$ and 8 homopair $`\{84,20\}/2^{22}`$; sym `SBS13 TCA>TGA` has $`J \equiv 0`$ on $`x_{\mathrm{unif}}`$ |
| **O1** | POLE Exonuclease Dual-Zero & Antiphase Law | `SBS10a`: coding `TCT>TAT` = **0 stops / 3 syn** vs opposite `AGA>ATA` = **2 stops / 0 syn**; `SBS10b`: coding `TCG>TTG` = **1 stop (`CGA>TGA`)** vs opposite `CGA>CAA` = **0 stops**; $`\lVert W_{--}(10a) \rVert^2 = 5/2^{21}`$, $`\lVert W_{--}(10b) \rVert^2 = 11/2^{22}`$ |
| **O2** | Universal Punctuation Parity Violation & Alanine Uniqueness | **0/54** symmetric stop-gain channels (`49` strict one-way diodes); **0/24** symmetric start-loss (`0` pyr vs `21` pur); `C>G/G>C` & `T>G/A>C` = **32:0** stop diodes; **Ala (`GCN`)** = unique 100% mirror-symmetric AA (`12/12`) |
| **O3** | Exact Two Antipodal Dual Diodes (of 96 Channels) | Only `TCA>T / TGA>A` (APOBEC3 / `PIK3CA E542K/E545K`) and `TCG>T / CGA>A` (CpG `SBS1` / `POLE SBS10b`) create stops on pyr with 0 `D/E->K/R` and `D/E->K/R` on pur with 0 stops |
| **O4** | Universal $`6/6`$ Hydropathy Mirror Polarity Law | All 6 canonical substitution classes flip $`\overline{\Delta\mathrm{KD}}`$ sign across strands; coding `C>T` $`= +3.274`$ (`400:32` hydrophobic collapse) vs mirror `G>A` $`= -1.232`$ (`100%` of `E/D->K/R`, `G->D/E`, and start-loss) |
| **O5** | AID Antibody-Safety & $`6/6`$ MHC-I Anchor Mirror Law | B-cell `AID (RCY>RTY)` has **0 coding stops** (mirror `RGY>RAY` hits only `TGG>TGA`); all 6 classes flip MHC-I anchor sign (`C>T` $`+208`$ / Grantham `94.8`, `G>T` $`+160`$ / `105.2` loud vs `G>A` $`-64`$ / `62.3` stealthy) |
| **O6** | Middle-Strand $`V_4`$ $`\delta`$-Ladder & XOR Synergy | With $`\delta = (3\log_2 3 - 2)/64 \approx 0.043045\text{ b}`$: Pos-1 $`= 1 - 4\delta`$ (triple tie), Pos-2 $`= (1-\delta, 1-2\delta, 1-3\delta)`$, exact closed form $`I(\mathrm{AA};\mathrm{SW}) = I(\mathrm{AA};\mathrm{KM}) = \frac{73}{32} - \frac{9}{32}\log_2 3 \approx 1.8355\text{ b}`$, $`I(\mathrm{AA};\mathrm{RY}) = \frac{89}{32} - \frac{21}{64}\log_2 3 \approx 2.2612\text{ b}`$, XOR synergy $`= +0.5472\text{ b}`$ (`+13.0%`) |
| **O7** | Walsh–Hadamard Hydropathy Dipole Law | Expanding Pos-2 mean hydropathy $`\mathrm{KD}_2(b)`$ in $`V_4`$ yields **93.53%** variance in the strand-odd dipole subspace $`(\chi_{\mathrm{RY}}, \chi_{\mathrm{KM}})`$ vs only `6.47%` in strand-even $`\chi_{\mathrm{SW}}`$ |
| **O8** | Single-Octet Stop Localization | All 3 stops (`TAA`, `TAG`, `TGA`) sit exclusively in $`\mathrm{RY} = (\mathrm{Y,R,R}) = (-1,+1,+1)`$; mirror octet $`(\mathrm{Y,Y,R})`$ holds **0 stops**; start `ATG` sits in $`(\mathrm{R,Y,R})`$ |
| **O9** | Exact Zero-Crosstalk $`V_4`$ Orthogonality | $`\mathbf{M}^T \mathbf{M} = 8 I_3`$ across all 12 ordered substitutions: transitions have $`\Delta\mathrm{RY} = 0`$, oxidative/smoking transversions have $`\Delta\mathrm{KM} = 0`$, `C>G/G>C/T>A/A>T` have $`\Delta\mathrm{SW} = 0`$ (whose palindromic subset defines Theorem O0B) |
| **O10** | **Stop-Ratchet Duality, Zero-Stop-Risk ABE & `1:1` `ATG` Boundary** | `C>T / G>A` is the unique **`0:0` stop-loss** class (`3:2` stop-gain, absorbing into `TAA`), exact dual to `T>C / A>G` (ABE) as the unique **`0:0` stop-gain** class (`3:2` stop-loss), reversing all 5 transition stops & all 7 `G>A` hotspot driver transitions (`KRAS G12D/G13D`, `PIK3CA E542K/E545K`, `IDH1 R132H`, `TP53 R175H/R273H/R248Q`) with an exact **`1:1` `ATG` start-loss boundary** (`ATG>ACG/GTG`) |

<details>
<summary><b>Click to expand: Exact Standard Genetic Code Mirror Polarity Table (Theorems O2, O4, O5, O10)</b></summary>

| Class (Pyr / Pur) | Stop-Gain Pyr | Stop-Gain Pur | $`\overline{\Delta\mathrm{KD}}_{\text{pyr}}`$ | $`\overline{\Delta\mathrm{KD}}_{\text{pur}}`$ | Grantham Pyr | Grantham Pur | MHC-I Anchors Pyr | MHC-I Anchors Pur |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| `C>A` / `G>T` | 64 | 48 | `-1.055` | `+2.514` | `68.9` | `105.2` | `-64` | `+160` |
| `C>G` / `G>C` | **32** | **0** | `-0.003` | `+0.003` | `73.2` | `73.2` | `+32` | `-32` |
| `C>T` / `G>A` | 48 | 32 | **`+3.274`** | **`-1.232`** | `94.8` | `62.3` | **`+208`** | **`-64`** |
| `T>A` / `A>T` | 64 | 48 | `-3.537` | `+3.537` | `84.4` | `84.4` | `-240` | `+240` |
| `T>C` / `A>G` | **0** | **0** | `-3.274` | `+1.232` | `94.8` | `62.3` | `-208` | `+64` |
| `T>G` / `A>C` | **32** | **0** | `-2.514` | `+1.055` | `105.2` | `68.9` | `-160` | `+64` |

</details>

---

## Visual Atlas & Empirical Discoveries

All 8 publication-grade 300-DPI figures below are generated deterministically from live NCI GDC TCGA, Ensembl `hg38`, and NCBI RefSeq data cached inside `data_onco/cache/`.

---

### 1. Zero-NMF Pan-Cancer Attribution, TC-NER Radar & HIV↔Cancer Bridge

![Figure 1 — Zero-NMF TCGA Attribution, Bidirectional Chiral Flip, Physical TC-NER Repair, and HIV-Cancer Operator Bridge](results_onco/figures/fig_O1_tcga_zero_nmf_and_chiral.png)

- **Blind 6-Operator Global Active-Set NNLS (Track O2, 18,000 SNVs):** Without tumor labels or NMF fitting, analytical codon-torus Jacobians recover the dominant mutagen of every major cohort: `TCGA-BLCA` (`57.0%` APOBEC3, $`R^2 = 54.4`$%), `TCGA-CESC` (`43.5%` APOBEC3 + `32.2%` SBS1, $`R^2 = 54.0`$%), `TCGA-LUAD` / `LUSC` (`48.4%` / `41.3%` smoking SBS4), `TCGA-UCEC` (`29.6%` POLE + `39.2%` SBS1), `TCGA-COAD` / `GBM` / `PAAD` (`47.7–51.6%` SBS1 CpG clock, `0.0%` SBS2), and `TCGA-SKCM` (`78.2%` UV SBS7a).
- **Bidirectional APOBEC4 Flip (Track O5A):** `TSG_20` (`n=500`) shows `17.2%` stops, `TCW/WGA = 82/70` (`53.9%`), $`\cos_{\mathrm{odd}}(\mathrm{SBS2}_+) = +0.105`$; `Onco_20` (`n=500`) flips to `2.4%` stops, `TCW/WGA = 35/161` (`17.9%`), $`\cos_{\mathrm{odd}}(\mathrm{SBS2}_+) = -0.115`$ (Fisher `TCW/WGA` $`p = 2.67\times 10^{-12}`$, stops $`p = 6.74\times 10^{-13}`$).
- **Physical TC-NER Radar in $`M_{\mathrm{odd}}`$ (Track O5B):** Orienting SNVs to transcribed coding strands isolates bulky-adduct guanine TC-NER in lung cancers (`LUSC` $`1.87\times`$, $`p = 1.02\times 10^{-10}`$; `LUAD` $`1.62\times`$, $`p = 1.50\times 10^{-9}`$) and pyrimidine-dimer TC-NER uniquely in melanoma (`SKCM` $`1.27\times`$ `C>T/G>A`, $`p = 1.58\times 10^{-5}`$).

<details>
<summary><b>Click to expand: Full 12-Cohort Track O2 (Zero-NMF NNLS) & Track O8 (Finite-Sample Scaling) Table</b></summary>

| Cohort | TCW% | SBS2 | SBS13 | SBS1 | UV7a | Smk4 | POLE | $`R^2`$(250) | $`R^2`$(500) | $`R^2`$(1000) | $`R^2`$(1500) | $`R^2_\infty`$ | Fit $`R^2`$ |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| **TCGA-BLCA** | 41.8% | **33.3%** | 23.7% | 14.1% | 20.6% | 2.8% | 5.5% | 26.2% | 38.3% | 47.6% | **54.4%** | 67.8% | `0.9986` |
| **TCGA-CESC** | 35.9% | 25.1% | 18.4% | **32.2%** | 11.6% | 11.3% | 1.4% | 16.2% | 29.6% | 44.8% | **54.0%** | 100.0%* | `0.9976` |
| **TCGA-BRCA** | 25.3% | 21.5% | 15.7% | **22.8%** | 15.5% | 18.0% | 6.5% | 16.5% | 26.2% | 33.9% | 44.3% | 59.9% | `0.9929` |
| **TCGA-HNSC** | 24.3% | 20.3% | 15.0% | **24.1%** | 17.9% | 20.3% | 2.3% | 9.8% | 19.5% | 30.8% | 38.6% | 100.0%* | `0.9951` |
| **TCGA-LUSC** | 12.7% | 0.0% | 13.2% | 13.0% | 32.5% | **41.3%** | 0.0% | 11.1% | 15.5% | 25.4% | 33.7% | 45.4% | `0.9635` |
| **TCGA-LUAD** | 9.7% | 0.0% | 9.4% | 12.7% | 28.8% | **48.4%** | 0.6% | 9.8% | 17.1% | 30.3% | 37.2% | 87.3% | `0.9987` |
| **TCGA-UCEC** | 3.4% | 0.0% | 8.6% | **39.2%** | 0.0% | 22.6% | **29.6%** | 18.0% | 26.0% | 39.0% | 45.2% | 61.6% | `0.9906` |
| **TCGA-COAD** | 4.0% | 0.0% | 13.8% | **51.6%** | 0.0% | 23.6% | 11.0% | 19.1% | 27.7% | 39.1% | 46.8% | 61.4% | `0.9936` |
| **TCGA-GBM**  | 4.5% | 0.0% | 10.5% | **48.8%** | 0.0% | 25.6% | 15.0% | 21.0% | 28.7% | 46.9% | **54.9%** | 73.8% | `0.9676` |
| **TCGA-PAAD** | 5.3% | 0.0% | 6.8% | **47.7%** | 0.0% | 42.5% | 3.0% | 13.0% | 22.5% | 35.3% | 42.7% | 80.5% | `0.9999` |
| **TCGA-LIHC** | 5.3% | 0.0% | 26.1% | 6.9% | 25.4% | **41.7%** | 0.0% | 4.3% | 7.7% | 12.2% | 15.6% | 32.7% | `0.9998` |
| **TCGA-SKCM** | 16.0% | 0.0% | 0.0% | 11.3% | **78.2%** | 10.5% | 0.0% | 24.5% | 30.3% | 41.4% | 46.0% | 52.6% | `0.9595` |

*\*Physical upper cap $`\min(1, 1/\hat{a}_0)`$ of 4-point linear inverse regression.*

</details>

---

### 2. Exact 1/R²(n) Noise Collapse & Live Clinical POLE Proof

![Figure 2 — Finite-Sample R^2(n) Scaling Law and 12-Cohort Clinical Stop-Gained Mechanistic Atlas](results_onco/figures/fig_O4_scale12_r2_and_pole_stops.png)

- **Poisson Shot-Noise Collapse (Track O8):** In 4,096-dimensional adjacent triplet-pair space, finite-sample noise scales strictly as $`\mathcal{O}(1/n)`$. Deterministic nested prefixes $`n \in \lbrace 250, 500, 1000, 1500\rbrace `$ confirm $`1/R^2_{\mathrm{NNLS}}(n) = 1/R^2_\infty + c/n`$ with $`R^2_{\mathrm{fit}} \in [0.9595, 0.9999]`$ across **12/12** cohorts (`+8.0` to `+26.2` pp gain from $`n=500`$ to $`n=1{,}500`$).
- **Live Clinical Proof of Theorem O1 (Track O9, 658 Oriented Stops):** Across all 12 TCGA cohorts, `POLE SBS10a` coding `TCT>TAT` creates **strictly 0 clinical stops** vs **74 opposite `AGA>ATA` stops** ($`p = 1.06\times 10^{-22}`$; `UCEC = 23`, `COAD = 15`, `GBM = 12`). In exact antiphase, the coding `TCG>TTG` (`SBS10b`) channel creates **64 clinical stops** vs **0 opposite `CGA>CAA` stops**. Track O11B confirms the full Dual-Zero law in `UCEC + COAD`: `SBS10a` Syn `= 13/0`, Stop `= 0/38`; `SBS10b` Stop `= 21/0`.

---

### 3. Three-Layer Chiral Diode Rectification & Zero-APOBEC CpG Flip

![Figure 3 — Genetic-Code Chiral Diodes, 6/6 Hydropathy Mirror Law, 3-Layer Rectification, and Zero-APOBEC CpG Flip](results_onco/figures/fig_O5_chiral_diode_decoupler.png)

- **Three-Layer Diode Decoupler (Track O10, 11,475 Oriented Coding SNVs):** Benchmarking Synonymous (`n=2,960`), Missense (`n=7,857`), and Stop-Gained (`n=658`) layers against the exact in-frame 60-gene RefSeq 50/50 neutral baseline confirms:
  - Exact live $`k:0`$ stop diodes: `C>G/G>C` $`= \mathbf{50:0}`$ ($`p = 1.8\times 10^{-15}`$), `T>G/A>C` $`= \mathbf{7:0}`$ ($`p = 1.6\times 10^{-2}`$), and `T>C/A>G` $`= \mathbf{0:0}`$ across 1,088 coding hits.
  - **The Synonymous Cancellation Mirage & Residual Diode Amplification:** Raw smoking (`LUAD+LUSC`) synonymous `C>A/G>T` looks balanced (`71/75 = 0.95×`, $`p=0.80`$) only because strong physical `G>T` TC-NER (**`1.78×`** purine excess, $`\mathrm{OR}_{\mathrm{syn}} = 0.56\times`$) cancels the human exome's `1.69×` in-frame neutral synonymous baseline (`Amp = 1.50×`). In `C>T/G>A`, even after normalizing out the exome's **`2.74×`** built-in neutral stop asymmetry, spontaneous deamination retains strong residual stop-diode amplification: **`2.33×`** in `CpG_Clock`, **`2.23×`** in `APOBEC3`, and **`3.31×`** in `POLE_Endo` (vs `0.44×` in UV-driven `SKCM`).
- **Zero-APOBEC CpG-Clock Flip & Live Hydropathy Proof (Track O11A, `COAD+GBM+PAAD`, `SBS2 = 0.0%`):**
  - `TSG_20_CpG3` (`n=500`): `18.8%` stops, `C>T/G>A = 178/122` (`59.3%`), CpG `128/72`, $`\cos_{\mathrm{odd}}(\mathrm{SBS1}_+) = +0.128`$, empirical missense $`\overline{\Delta\mathrm{KD}}_{\mathrm{CT/GA}} = \mathbf{+1.72}`$.
  - `Onco_20_CpG3` (`n=500`): `1.8%` stops ($`p = 1.14\times 10^{-12}`$), `C>T/G>A = 80/196` (`29.0%`, $`p = 1.29\times 10^{-12}`$), CpG `46/64` ($`p = 2.03\times 10^{-4}`$), $`\cos_{\mathrm{odd}}(\mathrm{SBS1}_+) = -0.065`$, empirical missense $`\overline{\Delta\mathrm{KD}}_{\mathrm{CT/GA}} = \mathbf{-0.98}`$ ($`p = 4.86\times 10^{-10}`$).
  - Survives multi-gene leave-out ablation: excluding `KRAS` ($`p = 2.44\times 10^{-5}`$), `KRAS + IDH1` ($`p = 9.41\times 10^{-5}`$), or `TP53` ($`p = 1.52\times 10^{-12}`$).

---

### 4. 60-Gene Stop-Switch Atlas & Human d=12 Perez Resonance Control

![Figure 4 — 60-Gene BH-FDR Stop-Switch Atlas and Human Anti-A% Control for d=12 Perez Resonance](results_onco/figures/fig_O2_60genes_and_d12_control.png)

- **Irreducible Protein-Level Glutamine Window (Track O3):** Across 60 core human RefSeq genes (`20 TSGs / 20 Oncogenes / 20 Essentials`, with non-overlapping `SDHA NM_004168`), GC3-controlled synonymous O/E does not pass BH-FDR ($`q > 0.21`$). Instead, both TSGs (`4.56` Gln/100 codons, $`q_{\mathrm{BH}} = 2.00\times 10^{-3}`$) and oncogenes (`4.38`, $`q_{\mathrm{BH}} = 7.36\times 10^{-3}`$) carry an irreducible protein-level Gln (`CAA/CAG`) CBE stop-switch window above essentials (`3.31`), with TSGs carrying $`3.15\times`$ more APOBEC3 stop switches (`2.90` vs `0.92`, $`q_{\mathrm{BH}} = 1.33\times 10^{-3}`$).
- **Exact Degree-6 Finite-Dose Verification (Track O6):** Exact all-orders mutagenesis polynomials across all three 20-gene pools (`151,695` total triplet pairs) conserve probability mass to exact floating-point zero (`max err = 0.0`).
- **Human Anti-A% & Protein-Periodicity Control for $`d=12`$ Perez Resonance (Track O4):** HIV-1 HXB2 exhibits strong `Pos3` synonymous wobble excess (`+9.89`, raw `+10.29` vs null `+0.39`) and an anti-nucleosomal `AA(10)/AA(12)` inversion (`-1.67/+1.73`). A-rich human TSGs collapse (`BRCA2` `36.7% A`: `+0.56`; `APC` `34.4% A`: `+0.37`), while high raw peaks in `HSP90AA1` (`+21.50`) and `ACTB` (`+22.32`) are 100% protein-forced at `Pos2` (`Pos3` excess $`\le 0`$).

---

### 5. Comparative Oncology & Peto's Paradox Across 10 Vertebrates

![Figure 5 — Comparative Oncology and Peto's Paradox Across 10 Vertebrate Species](results_onco/figures/fig_O3_comparative_animals_peto.png)

Auditing 11–12 RefSeq orthologs across 10 vertebrates spanning 450 million years (from Zebrafish to Human, including African Elephant, Blue Whale, and Naked Mole-Rat) delivers three crisp verdicts:

1. **Universal Vertebrate Cancer > Essential Gln Law:** Holds in **10/10** species (median gap `+1.40` to `+2.08` Q/100 codons; exact sign-test $`p = 1.953\times 10^{-3}`$).
2. **Honest Negative Result for Codon-Level Peto's Paradox:** Cancer-resistant species (`Elephant`, `BlueWhale`, `NakedMoleRat`) do **not** purge TSG APOBEC3 stop-switches (`4.05` vs `4.00`/100 codons, $`p = 0.786`$; GC3-controlled `TCA` O/E `1.051` vs `1.086`, $`p = 1.000`$). Peto's Paradox is solved by cellular/copy-number defenses (e.g., `TP53` retrogenes), not synonymous codon recoding.
3. **450-Myr Conservation of the `PIK3CA` Dual Diode:** **10/10** species preserve the exact `DPLSEITEQEK` helical motif with armed `TGA` (`WGA`) APOBEC3 triggers on both `E542` and `E545` (`2/2` armed down to Zebrafish).

---

### 6. 20-Cohort Benign-vs-Malignant X-Ray, Guardian Trap, TGG Stop-Vise & Grantham–Hydropathy Paradox

![Figure 6 — 20-Cohort Benign/Indolent vs Aggressive X-Ray, 90-Gene Guardian/Immune Atlas, and Live Pan-TCGA Knockout](results_onco/figures/fig_O6_benign_vs_cancer_and_immune_xray.png)

- **The Guardian Trap & MHC-I Armor Split (Track O13A, 90 Disjoint RefSeq Genes):** `DNA_Repair_15` (canonical 760-aa `ERCC2 NM_000400`) matches `Essential_20` in GC3 (`57.4%` vs `58.5%`), breaking GC3 confounding while carrying **2.06× higher APOBEC3 stop density** (`1.90` vs `0.92`, $`p = 1.63\times 10^{-3}`$) and `1.35×` higher Gln density ($`p = 2.05\times 10^{-3}`$). `Immune_Vis_15` carries the highest Gln/CBE stop density (`5.52` / `6.08` per 100 codons), split internally between GC3-armored `HLA-A/B/C` (`GC3 = 75.5%`, `A3* = 1.10`) and exposed signaling/loading genes (`B2M`, `JAK1`, `CASP8`, `NLRC5`: `GC3 = 59.5%`, `A3* = 1.96`).
- **Static Tryptophan (`TGG`) Double Stop-Vise in `Immune_Vis_15` (Track O13A):** Complementing pyrimidine `Q+CGA` stops, 1-codon Tryptophan (`TGG`, purine `G>A→TGA/TAG` and opposite-strand `AID RGY>RAY`) is strongly enriched in `Immune_Vis_15` (median **`2.14`/100**, led by `HLA-A` `3.01`, `HLA-B` `2.76`, `IFNGR2` `2.67`, `CALR` `2.64`, `HLA-C` `2.46`, `TAPBP` `2.46`) vs `TSG_20` (`0.80`, `2.68×`, $`p = 5.28\times 10^{-5}`$) and `Essential_20` (`0.89`, `2.40×`, $`p = 2.01\times 10^{-4}`$), persisting strictly in GC3-matched genes ($`\mathrm{GC3} \ge 50\%`$: **`2.46`** vs `1.01` across all 39 non-immune genes, $`r_{\mathrm{rb}} = +0.716`$, $`p = 1.37\times 10^{-4}`$; total transition stops `Q+CGA+W` = **`7.37`** vs `4.62`, $`p = 6.16\times 10^{-4}`$). *(Strictly a static sequence/structural constraint; live `Immune_Vis_15` stops remain pyrimidine-skewed at $`\overline{\Delta\mathrm{KM}}_{\mathrm{stop}} = +0.4211`$.)*
- **Matched Anatomical Twins & Equal-Sample $`n=600`$ Control (Tracks O12 & O12-EQ600):**
  - Eye vs Skin melanoma: `TCGA-UVM` collapses to `UV7a = 2.9%` (`SBS1 = 84%`) vs `TCGA-SKCM` at `76.8%`.
  - Brain twins: `LGG` (indolent) vs `GBM` (lethal) share `SBS1` (`53%` vs `48%`), yet `GBM` carries higher structured mutagenesis even at matched $`n = 600`$ (`33.5%` vs `22.6%`).
  - B-cell lymphoma (`TCGA-DLBC`) blindly recovers `AID_SBS84 = 19.7%`.
  - Truncating all 20 cohorts deterministically to `snvs[:600]` confirms aggressive tumors (`n=14`) retain $`>2\times`$ the structured signal of benign/indolent tumors (`n=4`: $`R^2_8(600)`$ = **28.1%** vs **12.7%**, exact Mann–Whitney $`p = 4.64\times 10^{-2}`$).
- **The Grantham–Hydropathy Paradox (Track O13B):** In live Pan-TCGA tumors, `Onco_20_Pan` carries higher Grantham chemical loudness (`96.1` vs `TSG_20` `87.8`, $`p = 4.40\times 10^{-2}`$; `Immune_Vis_15` `77.6`, $`p = 2.60\times 10^{-6}`$) yet flips to **negative hydropathy** ($`\overline{\Delta\mathrm{KD}} = -0.30`$, lowest MHC-I anchor gain `+3.2%`, echoed by `BRAF`-driven `THCA` at `-0.54` / `-9.4%` anchors): activating switches (`BRAF V600E`, `KRAS G12D/G12R`) are electrostatically loud yet anchor-stealthy, whereas TSG/immune loss drives hydrophobic collapse (`+0.77` / `+7.6%` anchors).

---

### 7. Middle-Strand V₄ Phase X-Ray: H-Bond Melting, Steric dRY & 1-Bit Proton Flip

![Figure 7 — Middle-Strand Klein V_4 Interface, Matched Equal-Sample R^2(600), and 1-Bit Proton Order Parameter](results_onco/figures/fig_O7_middle_strand_v4_interface.png)

- **Universal Middle-Strand H-Bond Melting (Track O14A):** **20/20** human cancer and benign-like tumor cohorts melt triple-bonded `G:C` pairs into double-bonded `A:T` pairs ($`\overline{\Delta\mathrm{SW}} < 0`$, exact two-sided sign-test $`p = 1.91\times 10^{-6}`$), from `-0.2611` (`LIHC`) and `-0.2908` (`PCPG`) down to `-0.6838` (`GBM`) and `-0.8478` (`SKCM`, $`p = 1.3\times 10^{-292}`$).
- **Steric Ring-Flip Separation ($`\overline{\Delta\mathrm{RY}}`$, Track O14A):** Benign/indolent cohorts (`n=4`, all positive: `THCA +0.0883`, `PCPG +0.0336`, `THYM +0.0238`, `LGG +0.0151`; med **`+0.0287`**) separate cleanly from aggressive cancers (`n=14`, `12/14` negative, led by `LUAD -0.1531`, `LUSC -0.1229`, `LIHC -0.0830`; med **`-0.0505`**): $`r_{\mathrm{rb}} = -0.964`$, **`AUC = 0.982`**, $`p = 1.31\times 10^{-3}`$ (Bonferroni-adjusted across all 6 cohort metrics $`p_{\mathrm{Bonf}} = 7.8\times 10^{-3}`$; excluding `THCA` $`p = 5.88\times 10^{-3}`$; all 16 non-benign vs 4 benign $`p = 8.26\times 10^{-4}`$). The shift localizes to missense variants ($`p = 3.46\times 10^{-2}`$; synonymous $`p = 0.442`$), reflecting `R→Y` transversions and bulky-guanine `G>T` TC-NER on the small $`n=4`$ benign cohort.
- **1-Bit Proton Order Parameter Sign Flip (Track O14B):** Knowing **zero codons and zero amino acids**, the single-bit proton gate $`\Delta\mathrm{KM}`$ (`+1` on `C>T`, `-1` on `G>A`) flips sign cleanly between TSGs and oncogenes in every clinical stratum:
  - **APOBEC4:** `TSG_20` **`+0.1080`** vs `Onco_20` **`-0.1480`** (MW $`p = 1.01\times 10^{-5}`$).
  - **CpG3 (Zero-APOBEC):** `TSG_20` **`+0.1360`** vs `Onco_20` **`-0.2560`** (MW $`p = 1.82\times 10^{-12}`$).
  - **Pan-TCGA:** `TSG_20` **`+0.0680`** vs `Onco_20` **`-0.1760`** (MW $`p = 8.74\times 10^{-6}`$); `DNA_Repair_15` (`+0.0580`, $`p = 2.37\times 10^{-5}`$) and `Immune_Vis_15` (`0.0000`, $`p = 1.41\times 10^{-3}`$) also separate cleanly from `Onco_20`.
- **20/20 Layer Hierarchy & 50/50 Neutral Code Calibration (Track O14C, 18,000 SNVs):** Across **20/20** cohorts, $`\overline{\Delta\mathrm{SW}}(\mathrm{Stop}) < \overline{\Delta\mathrm{SW}}(\mathrm{Syn}) < \overline{\Delta\mathrm{SW}}(\mathrm{Mis}) < 0`$ (`20/20`) and the $`\overline{\Delta\mathrm{KM}}`$ V-dipole $`\mathrm{Syn} > \mathrm{Mis} < \mathrm{Stop}`$ (`20/20`) hold universally. Calibrating against the spectrum-matched 50/50 neutral 60-gene exome separates code geometry from somatic selection: the $`\Delta\mathrm{SW}`$ ladder is code-determined (neutral `-0.636 / -0.531 / -0.844` vs observed `-0.652 / -0.524 / -0.847`), whereas live tumors somatically amplify the $`\Delta\mathrm{KM}`$ V-dipole (`+0.083 / -0.052 / +0.293` $`\to`$ **`+0.169 / -0.068 / +0.401`**) and deepen missense/stop $`\Delta\mathrm{RY}`$ (`-0.032 / -0.087` $`\to`$ `-0.074 / -0.157`).

---

### 8. Zero-Parameter Per-Gene 1-Bit Classifier, Immune-Hot/Cold & ABE Re-Zipping Atlas

![Figure 8 — Per-Gene 1-Bit Classifier Benchmark, Immune-Hot vs Cold Knockout, and In Silico Zero-Stop-Risk ABE Re-Zipping Atlas](results_onco/figures/fig_O8_gene_roc_and_immune_hot.png)

- **Per-Gene 1-Bit $`\Delta\mathrm{KM}`$ Waterfall & Missense Boundary (Track O15A):** Ranking 38 genes ($`n \ge 5`$, disjoint `APOBEC4 + CpG3`) strictly by mean $`\Delta\mathrm{KM}`$ places truncating TSGs at the positive pole (`STK11 +0.700`, `APC +0.512`, `BAP1 +0.333`, `CDKN2A +0.257`, `ARID1A +0.236`) and point-mutated hotspot oncogenes at the deepest negative pole (`KRAS -0.620`, `BRAF -0.561`, `IDH1 -0.421`, `PIK3CA -0.359`, `NRAS -0.176`, `HRAS -0.167`). Across all SNVs, the zero-parameter 1-bit rule reaches `AUC = 0.622` ($`n \ge 5`$), `0.677` ($`n \ge 10`$), and `0.682` on the expanded all-cohort Pan-TCGA pool (`64.1%` natural $`\Delta\mathrm{KM} > 0`$ accuracy), trailing codon-aware `Stop%` (`AUC = 0.765–0.807`). Restricting to missense-only mutations drops per-gene $`\Delta\mathrm{KM}`$ to chance (`AUC = 0.457–0.515`), cleanly delimiting its scope.
- **Immune-Hot vs Immune-Cold Knockout (Track O15B):** `Immune_Vis_15` stop-gained share rises `4.3×` in 7 high-TMB cohorts (`6.8%`, `n=500`; `CASP8` 8 stops, `JAK1` 5, `STAT1` 4) vs 5 low-TMB cold cohorts (`1.6%`, `n=64`), though underpowered at `n=64` (Fisher $`p = 0.163`$, n.s.).
- **In Silico Zero-Stop-Risk ABE Re-Zipping Atlas (Track O15C):** Across 18,000 clinical SNVs, **50.9%** (`9,162/18,000`) of all somatic variants and **45.6%** (`305/669`) of all clinical stop-gained mutations are exact chemical inverses of zero-stop-risk `T>C / A>G` re-zipping — peaking at **90%** of stops in `SKCM`, **68%** in `PAAD`, and **57%** in `CESC` and `GBM`, and covering **53–69%** of clinical mutations in `CDKN2A` (`68.6%`), `IDH1` (`68.4%`), `ARID1A` (`67.3%`), `APC` (`64.3%`), `PIK3CA` (`57.9%`), `TP53` (`54.7%`), and `KRAS` (`53.2%`), contrasted against transversion controls `BRAF` (`19.5%`, `V600E T>A`) and smoking `LUAD` stops (`11%`), and bounded by the exact `1:1` initiator `ATG>ACG/GTG` start-loss risk (Theorem O10).

---

## Honest Scope: Six-Point Anti-Overclaim Firewall

Every negative and boundary control encountered in our zero-RNG execution log is preserved explicitly:

| # | Track | Control / Boundary | Observed Outcome | Scientific Interpretation |
|---|---|---|---|---|
| **1** | **O7** | Codon-level Peto's Paradox (10 vertebrates) | Resistant vs Prone `A3*` $`p = 0.786`$; `PIK3CA` armed `10/10` | **Honest negative:** Peto's Paradox operates at copy-number/apoptotic/tissue levels, not synonymous codon recoding. |
| **2** | **O3** | GC3-controlled synonymous O/E (`TCA`, `CGA`, `T\|Q`) | $`q_{\mathrm{BH}} > 0.21`$ across 60 core genes | Robust vulnerability is protein-level Gln (`Q`, $`q_{\mathrm{BH}} = 2.00\text{–}7.36\times 10^{-3}`$) + isochore GC (`DNA_Repair_15` breaks GC3 confounding at `57.4%` vs `58.5%`, $`p = 1.63\times 10^{-3}`$). |
| **3** | **O4** | Human $`d=12`$ adenine periodicity | `HSP90AA1` (`+21.50`), `ACTB` (`+22.32`) have `Pos3` excess $`\le 0`$; `BRCA2` $`= +0.56`$ | Cleanly separates HIV-1's synonymous wobble resonance (`+9.89` excess) from human protein-forced `Pos2` repeats. |
| **4** | **O15A** | Per-gene missense-only $`\Delta\mathrm{KM}`$ classifier | `AUC = 0.457–0.515` (chance) | Pooled $`\Delta\mathrm{KM}`$ flips at $`p = 1.82\times 10^{-12}`$, but per-gene signal requires stop-gain diodes (`+` pole) or point-mutated hotspot oncogenes (`-` pole), not amplification/fusion oncogenes (`MYC`, `ALK`, `MET`). |
| **5** | **O15B** | Immune-Hot (`n=500`) vs Cold (`n=64`) on `Immune_Vis_15` | `6.8%` vs `1.6%` stops, Fisher $`p = 0.163`$; $`\Delta\mathrm{KM}`$ $`p = 1.00`$ | Trend is `4.3×` higher in hot tumors, but low-TMB cold cohorts lack statistical power at `n=64`. |
| **6** | **O15C** | Transversion, ABE start-loss & translational boundary | `LUAD` stops `11%`, `BRAF` `19.5%`; `1:1` `ATG>ACG/GTG` | ABE (`T>C/A>G`, `0:0` stop-gain vs `C>T/G>A` `0:0` stop-loss ratchet) covers transition stops (`45.6%`) and `G>A` drivers, never transversions, and carries an exact `1:1` initiator `ATG` start-loss risk inside the editing window; all ABE/CBE findings are strictly *in silico*, not clinical protocols. |

---

## Reproducibility & Cryptographic Audit

The repository bundles the complete offline cache (`data_onco/cache/`) of all 90 RefSeq genes, 10 vertebrate species, and 20 TCGA cohorts so any reviewer or automated CI runner can reproduce **all 16 tracks (Track O0 + Tracks O1–O15), 40/40 algebraic proofs, and 8 300-DPI figures deterministically offline in ~77 seconds**:

```bash
git clone https://github.com/Dr-Logvinovich/onco-codon-torus.git
cd onco-codon-torus
pip install -r requirements.txt
python3 onco_torus_probe.py
```

- **Clean-Start Live Retrieval (NCBI / Ensembl `hg38` / NCI GDC):** Delete `data_onco/cache/` and run `python3 onco_torus_probe.py` (~75 min cold-start due to public API rate limits; cold-start receipt sealed under `v1.2.1`, UTC `2026-12-02T13:56:40Z`, `4,600.8 s`, SHA-256 `476029ff635f34cf`).
- **Final Sealed Full Run (`v1.2.4`):** Run start UTC `2026-12-02T19:58:20Z`, JSON/receipt seal UTC `2026-12-02T19:59:11Z` (`51.5 s` pre-figures; `76.9 s` total including all 8 300-DPI figures), **`40/40 PASS`**, `Zero-RNG = true`, `Zero-NMF = true`, `p = 0`, script SHA-256 prefix `c3cc9268f8f5b5e1`.
- **Fast Figure Re-Render (0 network calls):** `python3 onco_torus_probe.py --rerender-figs`.
- **Automated CI Verification:** Every push to `main` runs [`.github/workflows/verify.yml`](.github/workflows/verify.yml), enforcing zero `random`/`np.random` imports via AST audit, executing the full offline engine, and asserting `40/40 PASS` + all 8 figures + SHA-256 receipt integrity.

---

## Repository Structure

```text
onco-codon-torus/
├── onco_torus_probe.py                          # Main Zero-RNG, Zero-NMF Engine v1.2.4 (40/40 proofs, 16 tracks)
├── hiv_torus_engine.py                          # Companion Klein V_4 spectral kernel
├── onco_torus_paper.pdf                         # Compiled 28-page manuscript (8 embedded 300-DPI figures)
├── onco_torus_paper.tex                         # Full LaTeX manuscript source (0 warnings)
├── requirements.txt                             # Minimal dependencies (numpy, scipy, matplotlib)
├── CITATION.cff                                 # Machine-readable GitHub citation metadata
├── LICENSE                                      # MIT License
├── .github/workflows/verify.yml                 # Automated CI (Zero-RNG audit + full 16-track reproduction)
├── data_onco/cache/                             # Offline NCBI RefSeq, Ensembl hg38 & NCI GDC TCGA snapshot
└── results_onco/
    ├── ONCO_TORUS_MASTER_REPORT.md              # Auto-generated summary tables across all 16 tracks
    ├── ONCO_TORUS_FULL_RUN_LOG.txt              # Verbatim terminal audit transcript
    ├── onco_verification_receipt.json           # SHA-256 cryptographic receipt
    ├── onco_torus_probe_v12_4_results.json      # Machine-readable JSON output
    └── figures/
        ├── fig_O1_tcga_zero_nmf_and_chiral.png
        ├── fig_O2_60genes_and_d12_control.png
        ├── fig_O3_comparative_animals_peto.png
        ├── fig_O4_scale12_r2_and_pole_stops.png
        ├── fig_O5_chiral_diode_decoupler.png
        ├── fig_O6_benign_vs_cancer_and_immune_xray.png
        ├── fig_O7_middle_strand_v4_interface.png
        └── fig_O8_gene_roc_and_immune_hot.png
```

---

## Companion Repositories & Citation

- **Cellular Codon Torus (54 Species & Duplex-Safe Gene Compiler):** [Dr-Logvinovich/codon-torus-syntax](https://github.com/Dr-Logvinovich/codon-torus-syntax)
- **HIV-1 & Lentiviral Spectral Chirality (`hiv_torus_engine.py`):** [Dr-Logvinovich/hiv-codon-torus](https://github.com/Dr-Logvinovich/hiv-codon-torus)

```bibtex
@misc{LogvinovichPerez2026OncoTorus,
  author       = {Logvinovich, Victor and Perez, Jean-Claude},
  title        = {The Onco-Torus Framework: Exact Klein V4 Chirality, Genetic-Code Chiral Diodes, Zero-NMF Somatic Attribution, and the Middle-Strand Proton Interface Across 20 Human Cancer Cohorts},
  year         = {2026},
  month        = dec,
  howpublished = {\url{https://github.com/Dr-Logvinovich/onco-codon-torus}},
  note         = {Engine onco\_torus\_probe.py v1.2.4 (Zero-RNG, Zero-NMF, p = 0, 40/40 proofs)}
}
```

## License

Released under the [MIT License](LICENSE).
