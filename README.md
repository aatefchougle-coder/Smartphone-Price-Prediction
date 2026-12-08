<div align="center">

# 📱 Smartphone Price Prediction

### Predict smartphone prices in Indian Rupees using Multiple Linear Regression

An end-to-end machine learning project that explores smartphone specifications, trains a regression model, and turns it into an interactive **Streamlit** application.

<br/>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-Data_Analysis-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-Machine_Learning-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-Web_App-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)

<br/>

**[📂 View Repository](https://github.com/aatefchougle-coder/Smartphone-Price-Prediction)**

</div>

---

## ✨ Project Overview

Smartphone prices vary according to hardware specifications, performance, and brand. This project uses **Multiple Linear Regression** to estimate a smartphone's price from its specifications.

The project includes:
- Exploratory Data Analysis (EDA) to understand the dataset and relationships between features.
- Data preprocessing and categorical encoding.
- Model training and evaluation using Scikit-learn.
- An interactive Streamlit app where users can configure a phone and receive an estimated price.
- Visual explanations showing how model features contribute to the prediction.

## 🎯 Objectives

- Explore the relationship between smartphone specifications and their prices.
- Build a regression model to predict prices in INR.
- Evaluate model performance on unseen test data.
- Make the trained model accessible through a simple interactive interface.
- Interpret the model's coefficients and price contributions.

## 📊 Dataset

The dataset contains **500 smartphone records** and 12 columns, including the phone identifier, brand, technical specifications, and selling price.

| Column | Description |
|---|---|
| `phone_id` | Unique smartphone identifier |
| `brand` | Smartphone brand |
| `ram_gb` | RAM capacity in GB |
| `storage_gb` | Internal storage in GB |
| `battery_mah` | Battery capacity in mAh |
| `screen_inches` | Screen size in inches |
| `refresh_rate_hz` | Display refresh rate in Hz |
| `rear_camera_mp` | Rear camera resolution in MP |
| `front_camera_mp` | Front camera resolution in MP |
| `antutu_score_k` | AnTuTu benchmark score (thousands) |
| `has_5g` | 5G support (1 = Yes, 0 = No) |
| `price_inr` | Smartphone price in Indian Rupees (target) |

**Brands represented:** Apple, OnePlus, Realme, Samsung, Vivo, and Xiaomi.

### Dataset snapshot

| Dataset detail | Value |
|---|---:|
| Total records | 500 |
| Total columns | 12 |
| Missing values | 0 |
| Duplicate records | 0 |
| Target variable | `price_inr` |

## 🧠 Machine Learning Workflow

1. **Load the data** using Pandas.
2. **Inspect and clean** the dataset by checking its shape, missing values, duplicates, and descriptive statistics.
3. **Explore the data** with price distributions, brand-wise price comparisons, a correlation heatmap, and feature-versus-price scatter plots.
4. **Prepare features** by removing `phone_id` and one-hot encoding `brand` with `drop_first=True`.
5. **Split the dataset** into training and testing sets using an 80:20 split (`random_state=42`).
6. **Train the model** using Scikit-learn's `LinearRegression`.
7. **Evaluate performance** using MSE, RMSE, and R² score.
8. **Deploy the model** in a Streamlit application for interactive predictions.

### Model features

The model uses these smartphone attributes:

- Brand (one-hot encoded; Apple is the baseline category)
- RAM and storage
- Battery capacity
- Screen size and refresh rate
- Rear and front camera resolution
- AnTuTu benchmark score
- 5G support

**Target:** `price_inr`

## 📈 Model Performance

The notebook reports the following results on the test set:

| Evaluation metric | Result |
|---|---:|
| Mean Squared Error (MSE) | 33,104,965 |
| Root Mean Squared Error (RMSE) | ₹5,754 |
| R² Score | **97.17%** |

> The R² score indicates that the model explains approximately 97.17% of the variation in smartphone prices in this test split. RMSE represents the typical scale of prediction error in rupees; it is not a guarantee for every prediction.

## 🖥️ Interactive Streamlit Application

The Streamlit app lets users build a phone configuration and estimate its price.

### What the app includes

- **Phone configuration:** Choose a brand and adjust RAM, storage, battery, screen size, refresh rate, camera specifications, benchmark score, and 5G support.
- **Price prediction:** Displays the estimated price in Indian currency formatting.
- **Price category:** Classifies the estimate as Budget, Mid-range, Premium, or Flagship.
- **Price breakdown:** A diverging bar chart shows feature contributions to the prediction.
- **Model interpretation:** A second tab displays the estimated coefficient for each feature, with brand coefficients compared against Apple as the baseline.

The app applies a ₹5,000 display floor to predictions below that value.

## 🗂️ Repository Structure

```text
Smartphone-Price-Prediction/
│
├── app.py                              # Streamlit prediction application
├── MLR (Multiple Linear Regression).ipynb  # EDA, preprocessing, training & evaluation
├── smartphone_prices_mlr.csv           # Smartphone dataset
├── model.joblib                        # Trained model required by app.py
├── requirements.txt                    # Python dependencies
└── README.md                           # Project documentation
```

`model.joblib` and `requirements.txt` are runtime files expected by the application. Add them to the repository before running the app. The notebook currently contains the model training workflow; the export step below creates the model artifact expected by `app.py`.

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone https://github.com/aatefchougle-coder/Smartphone-Price-Prediction.git
cd Smartphone-Price-Prediction
```

### 2. Create and activate a virtual environment (recommended)

```bash
python -m venv venv
```

**Windows**
```bash
venv\Scripts\activate
```

**macOS / Linux**
```bash
source venv/bin/activate
```

### 3. Install dependencies

Create a `requirements.txt` file with:

```text
pandas
numpy
matplotlib
seaborn
scikit-learn
streamlit
altair
joblib
notebook
```

Then run:

```bash
pip install -r requirements.txt
```

### 4. Train and save the model

Run the notebook **from the project directory**. In the data-loading cell, use the repository-relative path:

```python
df = pd.read_csv("smartphone_prices_mlr.csv")
```

After fitting the model, save it as `model.joblib` so that `app.py` can load it:

```python
import joblib

joblib.dump(model, "model.joblib")
```

Make sure the saved model was trained with the same feature columns and one-hot encoding expected by `app.py`.

### 5. Launch the application

From the project directory, run:

```bash
streamlit run app.py
```

Streamlit will display a local URL in the terminal. Open that URL in your browser to use the predictor.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Pandas & NumPy | Data handling and numerical operations |
| Matplotlib & Seaborn | Exploratory data visualisation |
| Scikit-learn | Linear regression, train-test split, and evaluation |
| Streamlit | Interactive web application |
| Altair | Interactive-style feature contribution charts |
| Joblib | Saving and loading the trained model |
| Jupyter Notebook | Model development and experimentation |

## 🔮 Future Improvements

- Compare Linear Regression with Ridge, Lasso, Random Forest, and other regression models.
- Add cross-validation and residual analysis.
- Improve generalisation by testing on a larger, more diverse dataset.
- Add model versioning and a reproducible training pipeline.
- Deploy the Streamlit app publicly.

## ⚠️ Disclaimer

This project is intended for learning and demonstration. Predictions depend on the dataset and the trained model, and should be treated as estimates rather than actual market quotes. Model performance on the test split does not guarantee the same performance on new or real-world smartphone listings.

---

<div align="center">

### ⭐ If you find this project useful, consider giving the repository a star!

**Developed by [Aatef Chougle](https://github.com/aatefchougle-coder)**

</div>
