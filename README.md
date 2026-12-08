# CarSafetyClassifier

A notebook that predicts how safe a car is from its listed features.

## Overview

CarSafetyClassifier uses a Kaggle car evaluation dataset with features such as buying cost, maintenance, doors, capacity, luggage boot size and safety. It encodes the categorical columns and trains Random Forest classifiers to predict car safety.

## Features

- Cleaning and preparation of the raw dataset
- Ordinal encoding of categorical columns with `category_encoders.OrdinalEncoder`
- Random Forest classifier with 100 trees, reaching 94.57% accuracy
- Comparison of the model with and without specific features
- Feature importance visualizations

## Tech Stack

- **Language:** Python
- **Framework:** scikit-learn
- **Tools:** Jupyter, Pandas, NumPy, Matplotlib, Seaborn, category_encoders

## Architecture

One notebook, `CarClassification.ipynb`, reads `car_evaluation.csv`, encodes the features, trains and evaluates the models and plots feature importance.

## Getting Started

### Prerequisites

- Python 3
- Jupyter
- pandas, numpy, scikit-learn, matplotlib, seaborn, category_encoders

### Installation

```sh
git clone https://github.com/aprameyak/CarSafetyClassifier.git
cd CarSafetyClassifier
pip install jupyter pandas numpy scikit-learn matplotlib seaborn category_encoders
```

### Usage

```sh
jupyter notebook CarClassification.ipynb
```

Run the cells in order.

## License

MIT. See [LICENSE](LICENSE).
