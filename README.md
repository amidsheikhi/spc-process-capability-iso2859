# SPC Process Capability & ISO 2859-1 Sampling Analysis

This repository contains statistical quality control analyses evaluating process leak rates ($10^{-7} \text{ mbar}\cdot\text{l/s}$) against upper specification limits, alongside lot sampling parameter summaries per ISO 2859-1.

## Repository Contents
* `ISO_2859_1_Sampling_Plan_Summary.xlsx`: Sampling parameters for lot inspection (Figure 2).
* `process_capability_analysis.ipynb`: Analysis notebook calculating $\sigma_{\text{within}}$, $\sigma_{\text{overall}}$, $C_{pk}$, and $P_{pk}$.
* `process_capability_cp_cpk.png`: Generated capability distribution and density plot.

## Process Metrics Overview
* **Upper Specification Limit (USL)**: $5.00 \times 10^{-7} \text{ mbar}\cdot\text{l/s}$
* **Evaluated Metrics**: $C_{pu} / C_{pk}$, $P_{pu} / P_{pk}$, Moving Range ($\bar{MR}$)
* **Status**: Excellent Capability ($C_{pk} > 1.33$)
