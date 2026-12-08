# Predicting Diabetes Prevalence Across U.S. Counties

**IS 451: Business Data Analytics | University of Washington, Foster School of Business**  
Angelina Pham · Abdullah Al Mamun Kamal · Rumaisa Khaliqdina · Sahil Dang

## Project overview

How well can county health indicators predict adult diabetes prevalence, and which counties have higher prevalence than their indicators would suggest? We analyze the CDC's 2025 PLACES county data using linear regression, a CART decision tree, and a random forest. The goal is to help public health teams spot geographic patterns and prioritize counties for further investigation.

### Research questions

1. How accurately do six health indicators predict county-level diabetes prevalence?
2. Which indicators and combinations of indicators are associated with higher prevalence?
3. Which counties have higher prevalence than the model predicts?

## Data

**Source:** [CDC PLACES: County Data (GIS Friendly Format), 2025 release](https://data.cdc.gov/500-Cities-Places/PLACES-County-Data-GIS-Friendly-Format-2025-releas/i46a-9kgh). The [original CSV in this repository](PLACES__County_Data_%28GIS_Friendly_Format%29%2C_2025_release_20261208.csv) is the project's data snapshot.

The original file has **3,143 county or county-equivalent rows and 167 columns**. We selected three county identifiers and seven crude-prevalence estimates. After removing 187 rows with missing health measures, the [cleaned dataset](CDC_Diabetes_Cleaned.csv) contains **2,956 rows and 10 columns**. All excluded rows are from Kentucky (120) or Pennsylvania (67). `CountyFIPS` is kept as text to preserve leading zeroes.

| Field | Role | Meaning |
| --- | --- | --- |
| `StateAbbr`, `CountyName`, `CountyFIPS` | Identifiers | State, county name, and five-digit county code |
| `DIABETES_CrudePrev` | Target | Estimated adult diabetes prevalence |
| `OBESITY_CrudePrev` | Predictor | Estimated obesity prevalence |
| `LPA_CrudePrev` | Predictor | Estimated leisure-time physical inactivity |
| `CSMOKING_CrudePrev` | Predictor | Estimated current smoking |
| `SLEEP_CrudePrev` | Predictor | Estimated insufficient sleep |
| `BINGE_CrudePrev` | Predictor | Estimated binge drinking |
| `MHLTH_CrudePrev` | Predictor | Estimated frequent poor mental health |

The seven health measures are percentages. The notebook uses an **80/20 random split** (`random_state=42`): 2,364 counties for training and 592 for testing. CART and random forest settings are selected using a validation subset of the training data.

## Methods and results

All three models use the same six predictors and held-out test counties. MAE and RMSE are in **percentage points of diabetes prevalence**; lower is better.

| Model | Test R² | Test MAE | Test RMSE |
| --- | ---: | ---: | ---: |
| Linear regression | 0.8384 | 0.9077 | 1.1352 |
| CART decision tree | 0.8216 | 0.9149 | 1.1929 |
| **Random forest** | **0.8734** | **0.7780** | **1.0049** |

**Random forest performed best** on this test split. Physical inactivity had the highest random forest feature importance (about 70%), followed by binge drinking (about 21%). These scores describe the model's use of predictors; they do not establish causes or the direction of an effect.

We also ranked test counties by **actual minus predicted** prevalence. The five largest positive residuals were Greene County, AL (3.44 percentage points), San Augustine County, TX (3.14), Darlington County, SC (3.00), Marion County, TX (2.71), and East Baton Rouge Parish, LA (2.55). These are candidates for follow-up analysis, not a definitive ranking of public health need.

## Repository contents

| File | Description |
| --- | --- |
| [`Final code.ipynb`](Final%20code.ipynb) | Data cleaning, exploration, model training, evaluation, feature importance, and residual analysis |
| [`PLACES__County_Data_(GIS_Friendly_Format),_2025_release_20261208.csv`](PLACES__County_Data_%28GIS_Friendly_Format%29%2C_2025_release_20261208.csv) | Original CDC PLACES snapshot |
| [`CDC_Diabetes_Cleaned.csv`](CDC_Diabetes_Cleaned.csv) | Selected and cleaned county data |
| [`IS451_Diabetes_Project_Report_Group2 (1).docx.pdf`](IS451_Diabetes_Project_Report_Group2%20%281%29.docx.pdf) | Project report, detailed findings, and references |
| [`IS451_Final_Presentation_Diabetes_Prevalence.pptx`](IS451_Final_Presentation_Diabetes_Prevalence.pptx) | Final presentation |

## Run the analysis

1. Open [`Final code.ipynb`](Final%20code.ipynb) in **Google Colab**.
2. Upload the original `PLACES__County_Data_(GIS_Friendly_Format),_2025_release_20261208.csv` file to the Colab session's `/content` directory. The first notebook cell searches for a single `PLACES*.csv` file; remove other matching files from the session first.
3. Run the notebook cells **in order**. If Colab does not already have a package, install it in a cell with `!pip install pandas numpy matplotlib seaborn scikit-learn statsmodels` and restart or rerun as prompted.
4. The cleaning section writes `CDC_Diabetes_Cleaned.csv`, `CDC_Diabetes_Train.csv`, and `CDC_Diabetes_Test.csv` to the notebook's current directory and downloads them as `CDC_Diabetes_CSVs.zip`. The latter two CSVs and ZIP are generated outputs; they are not included in this repository.

The notebook includes `google.colab.files.download`, so its download cell is intended for Colab. Model comparison and county residual outputs appear near the end of the notebook.

## Interpretation and limitations

PLACES values are **modeled county-level estimates**, not direct counts of diagnosed individuals. Results describe associations across counties and cannot establish individual diabetes risk or causality. The cleaned data excludes 187 rows; the six predictors omit possible demographic, economic, and healthcare-access factors. Counties are weighted equally, and the random test split does not demonstrate performance on a different year's data. The negative fitted relationship for binge drinking in the linear model should **not** be interpreted as a protective effect.

See the [full report](IS451_Diabetes_Project_Report_Group2%20%281%29.docx.pdf) for variable definitions, analysis, references, and the project's GenAI acknowledgment.
