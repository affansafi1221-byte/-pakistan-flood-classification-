# Pakistan Natural Disaster Impact Classification (Flood Risk)

A classification project built in **Altair AI Studio** that predicts the impact level of natural disaster events in Pakistan (such as floods) from historical records.

> University term project (Data Mining / Machine Learning). Built entirely in Altair AI Studio, with no code.

---

## 1. Problem Statement

Pakistan is one of the countries most exposed to floods and other natural disasters (the 2022 floods affected over 30 million people). Given the basic details of a disaster event, can we predict how severe its human impact will be?

- **Task:** Classification
- **Target (label):** `Total_Affected`, converted into impact classes (**Low / Medium**) using equal-frequency discretization
- **Goal:** Help understand which event types, provinces and periods are linked to higher impact

## 2. Dataset

| Item | Detail |
|---|---|
| Source | EM-DAT, the International Disaster Database (https://www.emdat.be) |
| File | `emdat_pakistan_natural_disasters_2000_2025.csv` |
| Coverage | Natural disaster events in Pakistan, 2000-2025 |
| Key columns | Disaster_Type, Disaster_Subtype, Location, Start_Year, Start_Month, End_Year, Total_Deaths, Injured, Total_Affected, Total_Damage_USD_000 |

> **Note:** EM-DAT has its own terms of use. Download the data from the official website and place it in `data/raw/`. Check the terms before redistributing the raw file.

## 3. Tools

- Altair AI Studio (version 12.1)

## 4. Data Preprocessing

The full workflow is in `process/flood_classification.rmp`.

| Step | Operator | What it does |
|---|---|---|
| 1 | Read CSV | Loads the EM-DAT file |
| 2 | Filter Examples | Removes rows where `Total_Affected` is missing |
| 3 | Generate Attributes | Creates `Duration` (End_Year - Start_Year) and `Province` (from the Location text: Sindh, Punjab, KPK, Balochistan, Other) |
| 4 | Discretize (by frequency) | Splits `Total_Affected` into equal-frequency bins |
| 5 | Map | Renames the bins to **Low** and **Medium** |
| 6 | Set Role | Sets `Total_Affected` as the label |
| 7 | Replace Missing Values | Fills missing `Total_Deaths` with 0 |
| 8 | Select Attributes | Keeps: Disaster_Type, Disaster_Subtype, Duration, Start_Year, End_Year, Province, Total_Deaths |
| 9 | Write CSV | Saves the processed dataset |

## 5. Model Design

- **Algorithm:** Naive Bayes (Laplace correction enabled)
- **Validation:** 10-fold Cross Validation
- **Model storage:** the trained model is saved to the repository as `flood_model`
- **Prediction:** Apply Model produces predicted classes for the dataset

## 6. Evaluation

Metrics are produced by the **Performance (Classification)** operator.

| Metric | Result |
|---|---|
| Accuracy | _add your result here_ |
| Precision (per class) | _add your result here_ |
| Recall (per class) | _add your result here_ |
| Confusion matrix | see `results/confusion_matrix.png` |

## 7. Predictions

The predicted label for each event is saved in `results/predictions.csv`.

## 8. How to Run

1. Install Altair AI Studio.
2. Download the EM-DAT Pakistan data and save it in `data/raw/`.
3. Open `process/flood_classification.rmp` in AI Studio.
4. In the **Read CSV** operator, change the file path to the location of the CSV on your computer.
5. Click **Run** and check the Results tab.

## 9. Repository Structure

```
.
├── README.md
├── data/
│   ├── raw/              # original EM-DAT file (not committed if licence restricts)
│   └── processed/        # flood_predict.csv
├── process/
│   └── flood_classification.rmp
├── results/
│   ├── confusion_matrix.png
│   ├── performance.png
│   └── predictions.csv
└── docs/
    └── report.pdf        # optional project report
```

## 10. Limitations

- The dataset is small (a few hundred events), so results can vary between runs.
- `Total_Deaths` is closely related to `Total_Affected`, which can make the model look better than it really is.
- Only one algorithm (Naive Bayes) is used so far.
- The `Province` column is extracted from free text, so some events fall under "Other".

## 11. Future Work

- Compare Naive Bayes with Decision Tree, Random Forest and Gradient Boosted Trees
- Use three classes (Low / Medium / High)
- Add district-level rainfall and NDVI data (WFP, via HDX) as extra features
- Report precision, recall and F1 alongside accuracy

## 12. Author

**Your Name**, BS Computer Science
GitHub: `your-username`
