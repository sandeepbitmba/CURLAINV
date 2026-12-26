# An Uncertainty-Aware Two-Layer CURLIA–MCDM Framework for Sustainable and Risk-Adjusted Inventory Selection

## Overview

This repository presents an exploratory two-layer decision-support framework for inventory selection using objective criteria weighting and multi-criteria decision-making (MCDM) techniques. The framework combines alternative weighting strategies with multiple ranking methods to examine how inventory alternatives perform under different operational and scenario-based criteria.

The study uses the **UCI Online Retail dataset** to demonstrate how transaction-level information can be transformed into inventory-selection indicators. The proposed architecture integrates Equal Weighting, Entropy Weighting, and CRITIC Weighting in the first layer, followed by TOPSIS, VIKOR, and WASPAS ranking methods in the second layer.

The framework is designed to support comparative inventory evaluation by considering demand, revenue, demand stability, price-related characteristics, and scenario-based delivery and sustainability indicators.

## Research Objectives

The main objectives of this research are:

1. To develop a structured two-layer framework for inventory selection using objective criteria weighting and MCDM ranking.
2. To derive operational inventory indicators from transaction-level retail data.
3. To compare equal, Entropy, and CRITIC weighting approaches.
4. To evaluate inventory alternatives using TOPSIS, VIKOR, and WASPAS.
5. To examine ranking agreement and the sensitivity of results to alternative weighting configurations.
6. To explore how scenario-based operational and sustainability indicators can be incorporated into inventory decision-making.

## Dataset

The empirical demonstration uses the **Online Retail dataset** made available through the UCI Machine Learning Repository.

**Dataset source:**  
Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository.

**DOI:** https://doi.org/10.24432/C5BW33

The dataset contains retail transaction records, including product codes, quantities, unit prices, invoice information, and transaction dates.

### Data preprocessing

The following preprocessing operations are applied:

- Removal of cancelled transactions identified by cancellation invoice records.
- Exclusion of records with non-positive quantities or unit prices.
- Removal of records with missing stock codes or transaction dates.
- Aggregation of transaction quantities and revenue at product level.
- Selection of the 80 leading stock-code alternatives based on aggregate quantity.

The resulting analytical dataset contains 530,104 cleaned transaction records before product-level aggregation.

## Framework Architecture

The proposed framework follows two analytical layers.

### Layer 1: Objective Criteria Weighting

Three weighting approaches are implemented:

- **Equal Weighting:** Assigns identical importance to all criteria.
- **Entropy Weighting:** Estimates criteria weights from the distribution of observed information.
- **CRITIC Weighting:** Considers both criteria variability and inter-criteria correlation.

An integrated weighting vector is obtained by taking the arithmetic mean of the three weighting vectors:

\[
w_j^{I}=\frac{w_j^{E}+w_j^{En}+w_j^{C}}{3}
\]

where:

- \(w_j^{E}\) represents the equal weight;
- \(w_j^{En}\) represents the entropy weight;
- \(w_j^{C}\) represents the CRITIC weight;
- \(w_j^{I}\) represents the integrated weight of criterion \(j\).

### Layer 2: Multi-Criteria Ranking

The integrated weights are used in three MCDM ranking methods:

1. **TOPSIS** – ranks alternatives according to their relative closeness to the ideal solution.
2. **VIKOR** – evaluates alternatives through a compromise-ranking approach.
3. **WASPAS** – combines weighted sum and weighted product aggregation.

The final consensus ranking is obtained using the average rank across the three methods:

\[
R_i^{C}=\frac{R_i^{T}+R_i^{V}+R_i^{W}}{3}
\]

where \(R_i^{T}\), \(R_i^{V}\), and \(R_i^{W}\) represent the TOPSIS, VIKOR, and WASPAS ranks, respectively.

A lower average rank indicates a stronger overall position.

## Inventory Selection Criteria

Six criteria are considered in the experimental framework.

| Criterion | Operationalisation | Data basis |
|---|---|---|
| Demand | Mean weekly product quantity | Transaction-derived |
| Revenue | Aggregate quantity multiplied by unit price | Transaction-derived |
| Demand Stability | Inverse transformation of the coefficient of variation of weekly demand | Transaction-derived |
| Price Competitiveness | Inverse transformation of quantity-weighted average unit price | Transaction-derived |
| Delivery Reliability | Scenario values generated within a predefined interval | Simulated proxy |
| Sustainability | Scenario values generated within a predefined interval | Simulated proxy |

**Important methodological note:** Demand, revenue, demand stability, and the price-related indicator are derived from the retail transaction data. Delivery reliability and sustainability are simulated scenario proxies generated using a fixed random seed. They are not observed supplier-performance or environmental measurements from the UCI dataset. Consequently, results involving these two criteria should be interpreted as exploratory scenario-based evaluations rather than empirical validation of delivery or sustainability performance.

The price-related criterion is an inverse-price proxy; it does not measure actual market competitiveness against external competitors.

## Experimental Workflow

The implementation follows these steps:

1. Load the Online Retail dataset.
2. Clean and preprocess the transaction records.
3. Aggregate product-level demand and revenue.
4. Construct the six inventory-selection criteria.
5. Generate the equal, Entropy, and CRITIC weighting vectors.
6. Calculate the integrated criteria weights.
7. Apply TOPSIS, VIKOR, and WASPAS.
8. Generate individual and consensus inventory rankings.
9. Examine correlations among the criteria.
10. Conduct weighting sensitivity analysis.
11. Compare ranking agreement using Kendall's rank correlation coefficient.
12. Export the resulting tables, figures, and processed data.

## Sensitivity and Ranking Validation

The sensitivity analysis examines alternative combinations of Entropy and CRITIC weights. The mixing parameter is varied across:

\[
\alpha \in \{0,\ 0.25,\ 0.50,\ 0.75,\ 1.00\}
\]

The combined weighting vector is represented as:

\[
w_j(\alpha)=\alpha w_j^{En}+(1-\alpha)w_j^{C}
\]

This analysis examines whether changes in the relative contribution of the two weighting approaches affect the leading inventory alternative.

Kendall's rank correlation coefficient is used to assess the degree of agreement among TOPSIS, VIKOR, and WASPAS rankings.

## Repository Structure

The repository contains the computational notebook and the associated framework materials.

```text
CURLAINV/
│
├── CURLA.ipynb
│
└── CURLIA_Inventory_Framework/
    ├── notebook/
    │   └── CURLIA_Inventory_Framework_Colab.ipynb
    │
    ├── data/
    │   └── Online_Retail.xlsx
    │
    └── outputs/
        ├── Processed_Inventory_Input.csv
        ├── Run_Metadata.csv
        │
        ├── figures/
        │   ├── Figure1_Criteria_Profile.png
        │   ├── Figure2_Weighting_Comparison.png
        │   ├── Figure3_Inventory_Ranking.png
        │   ├── Figure4_Correlation_Heatmap.png
        │   └── Figure5_Sensitivity_Analysis.png
        │
        ├── tables/
        │   ├── Table1_Descriptive_Statistics.csv
        │   ├── Table2_Weighting_Comparison.csv
        │   ├── Table3_Inventory_MCDM_Ranking.csv
        │   ├── Table4_Criteria_Correlation.csv
        │   ├── Table5_Sensitivity_Analysis.csv
        │   └── Additional_Ranking_Validation.csv
        │
        └── model/
            └── model_configuration.txt
```

*The structure above describes the computational project files; folder or notebook names may vary slightly between repository versions.*

## Tools and Technologies

The framework is implemented in Python and is intended for execution in Google Colab or a compatible Jupyter environment.

Key technologies and libraries include:

- Python
- Pandas
- NumPy
- SciPy
- Scikit-learn
- Matplotlib
- Seaborn
- OpenPyXL
- Jupyter Notebook / Google Colab

## Running the Notebook

The notebook can be executed in Google Colab.

1. Open the repository: https://github.com/sandeepbitmba/CURLAINV
2. Open the available `.ipynb` notebook.
3. Select **Open in Colab**, or upload the notebook to Google Colab.
4. Upload or make the Online Retail dataset available at the path specified in the notebook.
5. Execute the cells sequentially.
6. Review the generated ranking results, sensitivity analysis, tables, and figures.

Ensure that the dataset path in the notebook matches the location of the uploaded Excel file.

## Research Outputs

The computational outputs support the following analyses:

- Descriptive analysis of inventory-selection criteria.
- Comparison of Equal, Entropy, CRITIC, and integrated weights.
- Product-level ranking through TOPSIS, VIKOR, and WASPAS.
- Consensus ranking of inventory alternatives.
- Correlation analysis among the decision criteria.
- Sensitivity analysis under alternative weighting configurations.
- Statistical comparison of ranking agreement.

The results are intended to demonstrate the operation of the framework and the effects of alternative weighting and ranking configurations.

## Limitations and Interpretation

This repository provides an exploratory computational implementation rather than a field-validated inventory management system.

The following limitations should be considered:

1. The analysis is based on historical retail transactions and does not directly incorporate inventory holding costs, stockout costs, lead times, or actual replenishment records.
2. Delivery reliability and sustainability are simulated proxies rather than observed operational measurements.
3. The inverse-price indicator should not be interpreted as a direct measure of external market competitiveness.
4. The sensitivity analysis evaluates a limited set of weighting configurations.
5. The framework's rankings are dependent on the selected criteria, normalisation procedures, weighting methods, and ranking algorithms.

Further research can incorporate actual supplier delivery records, environmental measurements, inventory carrying costs, stockout information, and additional retail datasets to assess practical applicability.

## Reproducibility

The repository provides the computational notebook, processed inventory inputs, model configuration, result tables, and visual outputs to facilitate inspection and reproducibility.

A fixed random seed is used for the scenario-based criteria so that the generated proxy values can be reproduced under the same implementation settings.

## Citation

If you use this repository or build upon its computational workflow, please cite the repository:

**Bhattacharjee, S.** (n.d.). *An uncertainty-aware two-layer CURLIA–MCDM framework for sustainable and risk-adjusted inventory selection*. GitHub. https://github.com/sandeepbitmba/CURLAINV

Please also cite the original dataset:

Chen, D. (2015). *Online Retail* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5BW33

## Author

**Sandeep Bhattacharjee**  
Assistant Professor  
Amity University, Kolkata, India

- GitHub: https://github.com/sandeepbitmba
- ORCID: https://orcid.org/0000-0002-6686-3947
- Google Scholar: https://scholar.google.com/citations?user=V5t98P4AAAAJ

## Disclaimer

This repository is intended for academic research, methodological exploration, and reproducibility. The computational rankings should not be treated as direct procurement recommendations without validation using organisation-specific inventory, supplier, financial, and sustainability data.
