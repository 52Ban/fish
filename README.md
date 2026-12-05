# Predicting Freshwater Fish Abundance Using Machine Learning

This project compares Poisson Regression, Negative Binomial Regression, Random Forest and Gradient Boosting using the Environment Agency's Freshwater Fish Counts (NFPD) dataset.

## Requirements

- Google Colab and Google Drive
- Python libraries: pandas, NumPy, matplotlib, seaborn, scikit-learn, statsmodels and joblib (normally available in Colab).
- `FW_Fish_Counts.csv` (extract it from `FW_Fish_Counts.zip` or obtain it from the [Environment Agency](https://environment.data.gov.uk/ecology/explorer/downloads/)).

## How to run

1. Open `Fish_count_charts__fixed.ipynb` in Google Colab.
2. Create a folder named `Fish_data` in Google Drive (My Drive).
3. Upload `FW_Fish_Counts.csv` to this folder.
4. For the first run, set `RELOAD_MODELS = False` in the first code cell and `REUSE_SECTION5 = False` in the Section 5 setup cell.
5. Select **Runtime > Run all** and authorise Google Drive access when prompted.

The notebook performs exploratory data analysis, preprocessing, model training, cross-validation, hyperparameter tuning, feature ablation and testing. Training and validation may take a considerable amount of time.

## Running again

After a successful first run, set both `RELOAD_MODELS = True` and `REUSE_SECTION5 = True`, then select **Runtime > Run all**. This restores saved baseline models and reuses available Section 5 experiments. Predictions and figures are regenerated. Keep the dataset and software versions unchanged when reusing saved models; if either the dataset or model configuration changes, set both flags to `False` to rerun the experiments. Only load trusted model files.

## Outputs

Results are saved in `MyDrive/Fish_data/`:

- `Saved_Models/` – trained baseline models and preprocessing files.
- `EDA_Figures/` and `Model_Figures/` – generated figures.
- `Experimental_Results/` – experimental setup outputs.
- `Section_5/` – evaluation results, figures and optimised model.
- 'FW_Fish_Counts/' - this is the dataset table used in the model but was zip file as it was too large otherwise 

## Data attribution

Source: Environment Agency, Freshwater Fish Surveys (NFPD), licensed under the [Open Government Licence v3.0](https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/).

© Environment Agency copyright and/or database right 2020. All rights reserved.
