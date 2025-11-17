# Child-Labour-Risk-Assessment-for-HACE
This repository contains a cleaned and confidentiality‑safe version of my Child Labour Risk Assessment project.  
All code has been preserved in full, while all raw datasets, extracted disclosures, and generated outputs from the industry partner have been removed to respect ethical and confidentiality requirements.

## Overview
The project evaluates child labour risk across countries by combining:
- Text mining and keyword scoring of disclosure documents  
- Country‑level socioeconomic indicators  
- Machine learning–based feature weighting  
- Risk score normalisation and aggregation  

This GitHub version includes:
- Full Jupyter notebook code (outputs removed)
- All Python scripts used for cleaning, merging and modelling
- A list of omitted confidential data files
- Instructions for replacing missing datasets with your own

## Data Confidentiality Notice
This repository does **not** include any of the original datasets provided by the industry partner.  
To re‑run the notebooks, provide your own data files following the schema described inside the notebooks.

## How to Use This Repository
1. Insert your own datasets into the correct folders (see notebooks for paths).
2. Run notebooks sequentially to reconstruct the pipeline:
   - CleanCountries → EDA → Merge → Weighting → Normalisation → Risk Score  
3. Adjust models if using new or different data sources.

## Omitted Data Files
All CSV, XLSX and other raw files originally included in the coursework environment were removed.  
Refer to the notebook paths for expected filenames.

## License
Released purely for educational and portfolio display purposes.
