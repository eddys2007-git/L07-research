# L07-research
L07. Modeling Housing Prices in an Emerging Market: VECM and Machine Learning Evidence from Indonesia

# Modeling Housing Prices in a Macro-Financial Framework: Data, Scripts, and Results

This repository provides the supporting materials for the study on housing price econometrics, including the dataset, analytical scripts, and empirical results used in the manuscript. The purpose of this repository is to improve transparency, reproducibility, and ease of verification for the empirical analyses reported in the paper.

## Repository Contents

The repository consists of three compressed archives:

- `dataset.zip`  
  Contains the dataset used in the study, including the housing price series and the selected macro-financial variables prepared for the empirical analysis.

- `scripts.zip`  
  Contains the scripts used for data preparation, econometric analysis, forecasting experiments, figure generation, and table construction.

- `results.zip`  
  Contains the main output files generated from the analysis, including estimation results, forecast evaluation outputs, tables, and figures.

## Study Scope

The repository supports the empirical investigation of housing prices within a macro-financial framework. The analysis combines descriptive time-series analysis, unit root testing, cointegration analysis, vector error correction modeling (VECM), dynamic shock analysis, structural-break diagnostics, and forecasting comparison across econometric and machine-learning models.

The materials in this repository are intended to accompany the manuscript and allow readers to inspect the data structure, analytical workflow, and reproduced outputs.

## General Reproducibility Workflow

A typical workflow for reproducing the analysis is as follows.

First, extract all ZIP files into the same root directory. Next, review the contents of the dataset folder to confirm that all required input files are available. Then, run the scripts in the scripts folder in the intended sequence. The scripts will read the prepared data, estimate the econometric and forecasting models, and generate outputs that are saved into the results folder.

Depending on the script design, some file paths may need to be adjusted to match the user’s local working environment.

## Software Environment

The scripts were developed in Python. Required packages may include standard data analysis, visualization, and econometric libraries such as:

pandas
numpy
matplotlib
statsmodels
scikit-learn

If additional libraries are required, please install them before running the scripts. It is recommended to use a clean virtual environment to ensure smoother reproduction.

## Notes on Data and Outputs

The dataset included in this repository is the processed dataset used for analysis. Any transformations applied in the manuscript, such as logarithmic conversion, differencing, quarterly aggregation, or forecast-target construction, are reflected either in the dataset files or in the accompanying scripts.

The results archive contains the generated empirical outputs used to support the manuscript, including model summaries, evaluation metrics, and visualizations. These files are provided to facilitate direct comparison with the reported findings.

## Citation

If you use this repository or refer to its materials, please cite the associated manuscript.

## Contact

For questions regarding the repository contents, analytical workflow, or reproduction of results, please contact the author.

## Suggested Extraction Structure

After downloading the repository, please extract the three ZIP files into the same working directory so that the folder structure becomes:

```text
project_root/
├── dataset/
├── scripts/
└── results/

This structure is recommended to ensure that file paths used in the scripts remain valid or require only minimal adjustment.

