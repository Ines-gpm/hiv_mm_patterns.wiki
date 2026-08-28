Welcome to the documentation repository for the HIV multimorbidity patterns project. This repository contains a reproducible analytical pipeline designed to identify and characterize multimorbidity patterns among people living with HIV (PLWH) and matched controls (PNLWH), and to assess whether the identified disease patterns differ between both populations. Crucially, this project aims to validate the results obtained from prior factorial analysis.

## Pipeline Overview

The analysis follows a sequential, modular pipeline performed from a centralized configuration to final visualizations.  
  
The analysis combines two complementary unsupervised approaches:  
1. **Hierarchical clustering** of diseases, followed by patient-level pattern scoring and epidemiological validation. 
2. **Latent Class Analysis (LCA)** performed independently within demographic and HIV-status strata.

The two approaches are currently implemented as parallel methodological branches. They use the same underlying diagnostic and demographic data but do not exchange outputs with each other.
  