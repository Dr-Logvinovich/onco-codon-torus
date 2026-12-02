# Onco-Torus Framework (`onco-codon-torus`)

[![Verify Onco-Torus Engine (36/36 Proofs & 15 Tracks)](https://github.com/Dr-Logvinovich/onco-codon-torus/actions/workflows/verify.yml/badge.svg)](https://github.com/Dr-Logvinovich/onco-codon-torus/actions/workflows/verify.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Zero-RNG](https://img.shields.io/badge/Zero--RNG-100%25%20Deterministic-brightgreen.svg)](#reproducibility--offline-verification)
[![Zero-NMF](https://img.shields.io/badge/Zero--NMF-p%20%3D%200-purple.svg)](#core-results)
[![Theorems O0--O10](https://img.shields.io/badge/Algebraic%20Proofs-36%2F36%20PASS-success.svg)](#theorems-o0o10-3636-machine-verified)

**Exact Klein $V_4$ Chirality, Genetic-Code Chiral Diodes, Zero-NMF Somatic Attribution, and the Middle-Strand Proton Interface Across 20 Human Cancer Cohorts**

**Authors:** Victor Logvinovich ([ORCID: 0009-0007-2040-6955](https://orcid.org/0009-0007-2040-6955)) & Jean-Claude Perez ([ORCID: 0000-0001-6446-2042](https://orcid.org/0000-0001-6446-2042))
**Paper (28 pp., 8 300-DPI figures):** [`onco_torus_paper.pdf`](onco_torus_paper.pdf) · [`onco_torus_paper.tex`](onco_torus_paper.tex)
**Engine:** [`onco_torus_probe.py`](onco_torus_probe.py) (`v1.2.2`, SHA-256: `2a620d88036fe078`) importing the verified Klein $V_4$ kernel from [`hiv_torus_engine.py`](hiv_torus_engine.py)

---

## Overview

The **Onco-Torus Framework** unifies antiviral innate immunity (HIV-1 APOBEC3 / ZAP restriction) and human somatic oncogenesis within a single **simulation-free, zero-free-parameter ($p = 0$), Zero-RNG, Zero-NMF** operator algebra on the double-stranded codon torus $T_4^3 = (\mathbb{Z}/4\mathbb{Z})^3$.

Decomposing $64 	imes 64$ adjacent triplet-pair transition operators under the Klein four-group $V_4 = \{I, T, R, S\}$ splits somatic mutagenesis into four orthogonal Frobenius subspaces ($W_{++}, W_{+-}, W_{-+}, W_{--}$), recovering clinical tumor etiology without empirical COSMIC NMF fitting and exposing how the Standard Genetic Code acts as an asymmetric **chiral diode** across mirror DNA strands.

---

## Theorems O0–O10 (36/36 Machine-Verified)

Every theorem is proved deterministically over finite combinatorial spaces ($4^8$ 8-mers, $64$ codons, $96$ COSMIC channels, $12$ single-base substitutions) in **Track O0**:

| Theorem | Exact Algebraic Law | Verified Result |
|---|---|---|
| **O0** | Rational de novo chirality in $W_{--}$ & HIV↔Cancer cross-talk | $\mathrm{SBS2} = 23/2^{22}$, $\mathrm{SBS13} = 7/2^{20}$, $\cos(\mathrm{SBS2}_{(-)}, \mathrm{A3F}) = +\sqrt{32/69}$, $\cos(\mathrm{UV\ 7a}, \mathrm{A3G}) = -1/\sqrt{3}$ |
| **O1** | POLE exonuclease Dual-Zero & Antiphase Stop-Codon Law | `SBS10a`: `TCT>TAT` = **0 stops / 3 syn** vs `AGA>ATA` = **2 stops / 0 syn**; `SBS10b`: `TCG>TTG` = **1 stop** vs `CGA>CAA` = **0 stops** |
| **O2** | Universal punctuation parity violation & Alanine uniqueness | **0/54** symmetric stop-gain channels; `C>G`/`G>C` & `T>G`/`A>C` = **32:0** one-way diodes; **Ala (`GCN`)** = unique 100% mirror-symmetric AA (`12/12`) |
| **O3** | Exact Two Antipodal Dual Diodes (out of 96 channels) | `TCA>T / TGA>A` (APOBEC3 / `PIK3CA E542K/E545K`) and `TCG>T / CGA>A` (CpG `SBS1` / `POLE SBS10b`) |
| **O4** | Universal $6/6$ Kyte–Doolittle hydropathy mirror polarity | All 6 canonical classes flip $\overline{\Delta\mathrm{KD}}$ sign across strands (`C>T`: $+3.274$ vs `G>A`: $-1.232$) |
| **O5** | AID antibody-safety & $6/6$ MHC-I anchor mirror law | B-cell `AID (RCY>RTY)` = **0 coding stops**; `C>T` ($+208$ anchors) & `G>T` ($+160$) immune-loud vs `G>A` ($-64$) stealthy |
| **O6–O8** | Middle-strand $V_4$ $\delta$-ladder, XOR synergy & Walsh dipole | $\delta = (3\log_2 3 - 2)/64$; $I(\mathrm{AA};\mathrm{SW}) = I(\mathrm{AA};\mathrm{KM}) = rac{73}{32} - rac{9}{32}\log_2 3 pprox 1.8355	ext{ b}$; $+13.0\%$ XOR synergy; **93.53%** odd dipole in Pos-2 KD |
| **O9** | Exact $V_4$ zero-crosstalk orthogonality | $\mathbf{M}^T\mathbf{M} = 8 I_3$ over all 12 ordered substitutions $(\Delta\mathrm{SW}, \Delta\mathrm{RY}, \Delta\mathrm{KM})$ |
| **O10** | Unique zero-stop-risk re-zipping class (ABE) | `T>C / A>G` ($\Delta\mathrm{SW} = +1$) is the **unique 0/0 stop-gain risk** class on both strands and exact inverse of all 5 transition stops & 7 `G>A` hotspot codon transitions |

---

## Core Results

Audited across **90 human RefSeq genes**, **10 vertebrate species**, and **20 live NCI GDC TCGA cohorts** (**22,800** cohort SNVs + **4,564** targeted functional-panel SNVs, all anchored to Ensembl `hg38`):

1. **Zero-NMF Blind Pan-Cancer Attribution (Tracks O2 & O8):** Exact global active-set NNLS ($2^6$ and $2^8$ exhaustive subsets) recovers cohort etiology blindly (`BLCA` 57.0% APOBEC3, `SKCM` 78.0% UV, `LUAD` 48.6% smoking, `UCEC` 29.6% POLE) with exact finite-sample scaling $1/R^2(n) = 1/R^2_\infty + c/n$ ($R^2_{\mathrm{fit}} = 0.958	ext{--}0.9999$).
2. **Live Clinical Confirmation of Theorem O1 & Chiral Diodes (Tracks O9 & O10):** Across 658 oriented clinical stops, `POLE SBS10a` yields **0 coding vs 74 opposite stops** ($p = 1.06	imes 10^{-22}$), `SBS10b` yields **64 vs 0**, `C>G` yields **50:0** ($p = 1.8	imes 10^{-15}$), and neutral-normalized decoupling reveals **$1.69	imes$** physical smoking TC-NER bias alongside **$6.39	ext{--}9.48	imes$** true `C>T` stop-diode amplification.
3. **Bidirectional Coding-Strand Flips (Tracks O5A, O5A-SENS & O11A):** Tumor suppressors (`TSG_20`) and oncogenes (`Onco_20`) flip to opposite DNA strands in both APOBEC4 tumors (`TCW/WGA` $p = 2.67	imes 10^{-12}$) and strictly zero-APOBEC CpG-clock tumors (`COAD+GBM+PAAD`: `C>T/G>A` $p = 1.29	imes 10^{-12}$; live empirical missense $\overline{\Delta\mathrm{KD}} = +1.72$ vs $-0.98$, $p = 4.86	imes 10^{-10}$).
4. **Universal Middle-Strand H-Bond Melting & 1-Bit Proton Order Parameter (Track O14):** **20/20** human tumor cohorts melt double-strand H-bonds ($\overline{\Delta\mathrm{SW}} < 0$, $p = 1.91	imes 10^{-6}$), while the single-bit proton gate $\Delta\mathrm{KM}$ flips sign between TSGs ($+0.136$) and oncogenes ($-0.256$, $p = 1.82	imes 10^{-12}$).
5. **90-Gene Guardian/Immune Atlas & Benign-vs-Malignant X-Ray (Tracks O3, O12 & O13):** `DNA_Repair_15` breaks GC3 confounding (`54.7%` vs `Essential_20` `53.9%`, $2.27	imes$ higher APOBEC3 stop density, $p = 2.84	imes 10^{-3}$); matched equal-sample $n = 600$ control confirms higher structured mutagenesis in aggressive vs benign/indolent cohorts ($R^2_8(600) = 27.9\%$ vs $12.6\%$, $p = 4.64	imes 10^{-2}$).
6. **In Silico Zero-Stop-Risk ABE Re-Zipping Atlas (Track O15C):** **50.9%** (`9,162/18,000`) of pan-cancer SNVs and **45.6%** (`305/669`) of clinical stops (up to **90%** in `SKCM` and **68%** in `PAAD`) are exact chemical inverses of zero-stop-risk `T>C / A>G` re-zipping.

### Six-Point Anti-Overclaim Firewall (Explicit Negative & Boundary Controls)
- **Track O7 (Peto's Paradox — Honest Negative):** Cancer-resistant vertebrates (Elephant, Blue Whale, Naked Mole-Rat) do *not* purge TSG APOBEC3 stop-switches ($p = 0.786$) or disarm `PIK3CA E542/E545` (`TGA` armed in `10/10` species down to Zebrafish).
- **Track O3 (GC3-Controlled Synonymous Null):** GC3-conditioned synonymous O/E (`TCA`, `CGA`, `T|Q`) does not pass BH-FDR ($q > 0.21$); the robust window is protein-level Gln (`Q`, $q = 1.64	ext{--}2.83	imes 10^{-3}$).
- **Track O4 (Human $d=12$ Control):** `HSP90AA1` ($+21.50$) and `ACTB` ($+22.32$) are 100% Pos-2 protein-forced (`Pos3` excess $\le 0$), whereas A-rich `BRCA2` ($36.7\%$ A) collapses to $+0.56$.
- **Track O15A (Per-Gene Missense Limit):** Individual-gene missense-only $\Delta\mathrm{KM}$ drops to chance ($\mathrm{AUC} = 0.457	ext{--}0.515$); amplification/fusion oncogenes (`MYC`, `ALK`, `MET`) lack purine hotspot polarity.
- **Track O15B (Immune-Hot vs Cold Power Limit):** Low-TMB cold cohorts yield $n = 64$ SNVs on `Immune_Vis_15` ($6.8\%$ vs $1.6\%$ stops, Fisher $p = 0.163$, n.s.).
- **Track O15C (Transversion Boundary & Scope):** ABE cannot invert transversions (`BRAF V600E`, `KRAS G12V`, smoking `LUAD` stops = `11%`). All ABE/CBE windows are strictly *in silico* computational findings.

---

## Reproducibility & Offline Verification

The repository includes the complete cached snapshot (`data_onco/cache/`) of all 90 RefSeq genes, 10 vertebrate species, and 20 NCI GDC TCGA cohorts so any reviewer can reproduce **all 15 tracks, 36/36 proofs, and 8 300-DPI figures offline in ~107 seconds**:

```bash
git clone https://github.com/Dr-Logvinovich/onco-codon-torus.git
cd onco-codon-torus
pip install -r requirements.txt
python3 onco_torus_probe.py
```

* **Clean-start live retrieval from NCBI / Ensembl / NCI GDC:** delete `data_onco/cache/` and run `python3 onco_torus_probe.py` (cold-start retrieval takes ~75 min due to NCBI/Ensembl rate limits).
* **Instant 0-network proof & figure audit:** `python3 onco_torus_probe.py --rerender-figs`.
* **Cryptographic audit:** Every run seals SHA-256 hashes of the engine, core kernel, and all 8 figures in [`results_onco/onco_verification_receipt.json`](results_onco/onco_verification_receipt.json) alongside the verbatim transcript [`results_onco/ONCO_TORUS_FULL_RUN_LOG.txt`](results_onco/ONCO_TORUS_FULL_RUN_LOG.txt).

---

## Repository Structure

```text
onco-codon-torus/
├── onco_torus_probe.py                          # Main Zero-RNG, Zero-NMF Engine v1.2.2 (36/36 proofs, 15 tracks)
├── hiv_torus_engine.py                          # Companion Klein V_4 spectral kernel
├── onco_torus_paper.pdf                         # Compiled 28-page manuscript (8 embedded 300-DPI figures)
├── onco_torus_paper.tex                         # Full LaTeX manuscript source (0 warnings)
├── requirements.txt                             # Minimal dependencies (numpy, scipy, matplotlib)
├── CITATION.cff                                 # Machine-readable citation metadata
├── LICENSE                                      # MIT License
├── .github/workflows/verify.yml                 # Automated CI (Zero-RNG audit + full 15-track reproduction)
├── data_onco/cache/                             # Offline NCBI RefSeq, Ensembl hg38 & NCI GDC TCGA snapshot
└── results_onco/
    ├── ONCO_TORUS_MASTER_REPORT.md              # Auto-generated summary tables across all 15 tracks
    ├── ONCO_TORUS_FULL_RUN_LOG.txt              # Verbatim terminal audit transcript
    ├── onco_verification_receipt.json           # SHA-256 cryptographic receipt
    ├── onco_torus_probe_v12_1_results.json      # Machine-readable JSON output
    └── figures/                                 # 8 publication-ready 300-DPI PNG figures (fig_O1..fig_O8)
```

---

## Companion Repositories

* **Cellular Codon Torus (54 Species & Duplex-Safe Gene Compiler):** [Dr-Logvinovich/codon-torus-syntax](https://github.com/Dr-Logvinovich/codon-torus-syntax)
* **HIV-1 & Lentiviral Spectral Chirality (`hiv_torus_engine.py`):** [Dr-Logvinovich/hiv-codon-torus](https://github.com/Dr-Logvinovich/hiv-codon-torus)

## License

Released under the [MIT License](LICENSE).

