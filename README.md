# Apple Watch Sleep Analysis

## Dataset

 - Walch, O. (2019). Motion and heart rate from a wrist-worn wearable and labeled sleep from polysomnography (version 1.0.0). [PhysioNet](https://physionet.org/content/sleep-accel/1.0.0/). RRID:SCR_007345. https://doi.org/10.13026/hmhs-py35. 

Raw dataset excluded due to its size (550.1 MB compressed and 2.2 GB uncompressed)

Processed dataset is included in `data/processed`

The processed data and derived results contain information from [PhysioNet's sleep-accel dataset (v1.0.0)](https://physionet.org/content/sleep-accel/1.0.0/), made available under the [Open Data Commons Attribution License v1.0 (ODC-BY)](https://opendatacommons.org/licenses/by/1-0/). The processed CSV is a derivative of that dataset; its data remain subject to the source license.

Original research publication: [Walch et al. (2019), *Sleep stage prediction with raw acceleration and photoplethysmography heart rate data derived from a consumer wearable device*](https://doi.org/10.1093/sleep/zsz180).


## Project structure
```text
apple-watch-sleep-analysis/
├── README.md
├── data
│   └── processed
│       └── apple_watch_sleep_dataset.csv
├── environment.yml
├── figures
│   ├── classification_performance.pdf
│   ├── confusion_matrices.pdf
│   ├── correlations.pdf
│   ├── hypnogram.pdf
│   ├── participant_distributions.pdf
│   ├── participant_heatmaps.pdf
│   ├── pooled_distributions.pdf
│   └── stage_distribution.pdf
├── notebooks
│   ├── analysis.ipynb
│   ├── classification.ipynb
│   └── preprocessing.ipynb
├── reports
│   ├── Report.pdf
│   ├── references.bib
│   └── report.tex
└── results
    ├── classification_cv_summary.csv
    ├── classification_fold_results.csv
    ├── classification_results.csv
    ├── correlations.csv
    ├── fusion_comparison.csv
    ├── hr_summary.csv
    ├── motion_summary.csv
    ├── stage_summary.csv
    ├── statistical_tests.csv
    └── subject_correlations.csv
```

## Environment setup
Dependencies provided in environment.yml. Create the environment yourself with:
```
conda env create -f environment.yml
conda activate dhhb

cd notebooks
jupyter notebook
```

If you do not use Anaconda or Miniconda, use `pip` or `uv` to install the libraries yourself.


## How to run
If you do not want to download the raw data, ignore `preprocessing.ipynb`, then run `analysis.ipynb` and `classification.ipynb`.

Otherwise, download the raw dataset [here](https://physionet.org/content/sleep-accel/1.0.0/), create a new folder `data/raw`, extract raw data there and run all three notebooks in the order `preprocessing.ipynb`, `analysis.ipynb`, and `classification.ipynb`.

No specific execution instruction for any notebook. Open it, select the correct environment, and press "Run all".