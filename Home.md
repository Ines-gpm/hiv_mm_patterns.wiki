Welcome to the documentation repository for the HIV multimorbidity patterns project. This repository contains a reproducible analytical pipeline designed to identify, score, and clinically validate multimorbidity patterns and disease clustering among people living with HIV (PLWH) compared to matched control cohorts. Crucially, this project aims to validate the results obtained from prior factorial analysis.

## Pipeline Overview

The analysis follows a sequential, modular pipeline performed from a centralized configuration to final visualizations. Below is the complete architecture and data flow representing the execution stages across all scripts:  
  
<img width="371" height="411" alt="pipeline_execution_flow drawio" src="https://github.com/user-attachments/assets/9480de4e-3c8c-4798-aa7b-016dec01f92e" />  
  
---

## Quick Navigation

The documentation is divided into the following core sections:

* **[1. General Setup and Repository Architecture](#)**: Details on directory organization, environment initialization (`00_config.R`), and relative path management using `here`.
* **[2. Analysis Pipeline](#)**: Step-by-step documentation of unsupervised hierarchical clustering (`Script 01`), patient-level pattern scoring (`Script 02`), and validation via conditional logistic regression (`Script 03`).
* **[3. Visualization](#)**: Explanation of the automated rendering process (`Script 04`) for stratified heatmaps partitioned by sex, age and HIV status groups.