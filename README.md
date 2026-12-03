# ITSC_3153_Final_Project

# Predicting PGA Tour Golf Scores Using Machine Learning

## Project Overview
This project investigates whether historical PGA Tour performance
statistics can be used to predict a golfer's average score per round
in a future tournament using Linear Regression and Random Forest
Regression.

## Dataset
- Source: [Kaggle PGA Tour Golf Data (2015-2022)](https://www.kaggle.com/datasets/robikscube/pga-tour-golf-data-20152022)
- Original observations: 36,864
- Final observations: 34,239
- Unique golfers after preprocessing: 426
- Prediction features: 7

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Model Results

| Model | MAE | RMSE | R² |
|---|---:|---:|---:|
| Mean Baseline | 1.9351 | 2.4843 | -0.0028 |
| Historical Average | 1.9740 | 2.4969 | -0.0130 |
| Linear Regression | 1.8636 | 2.3980 | 0.0657 |
| Random Forest | 1.8837 | 2.4151 | 0.0523 |

Linear Regression achieved the best performance across all
three evaluation metrics.

## Installation and Usage

Clone the repository:

```bash
git clone https://github.com/aiden-orr/ITSC_3156_Final_Project.git
cd ITSC_3156_Final_Project/golf-score-prediction
```

Install the required libraries:

```bash
pip install -r requirements.txt
```

Download the dataset from Kaggle and place the tournament-level
CSV file inside the data folder.

Open golf_prediction.ipynb in VS Code or Jupyter Notebook
and run all cells.

## Conclusion
Historical golf performance provides some predictive value.
However, additional variables such as course difficulty and
weather conditions may improve prediction accuracy.

## Acknowledgments
Course materials, previous homework assignments, Python library
documentation, and ChatGPT assisted with the development,
organization, and documentation of this project.
