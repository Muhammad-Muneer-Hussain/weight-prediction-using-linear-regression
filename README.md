# weight-prediction-using-linear-regression
A simple machine learning project that predicts weight based on height and gender using Linear Regression.
# Weight Prediction using Linear Regression

This project demonstrates a simple machine learning model that predicts **weight** based on **height** and **gender** using **Linear Regression**.

## 📌 Project Overview

* Input: Height (in cm), Gender (Male/Female)
* Output: Predicted Weight (in kg)
* Algorithm: Linear Regression (from scikit-learn)

This project is meant for beginners to understand how to apply regression on a small dataset and make predictions.

---

## 📂 Project Structure

```
weight-prediction-using-linear-regression/
│── data/                # Dataset (if available)
│── model/               # Saved trained model
│── notebooks/           # Jupyter notebooks for experiments
│── src/                 # Source code
│   ├── train.py         # Code for training the model
│   ├── predict.py       # Code for making predictions
│── requirements.txt     # List of dependencies
│── README.md            # Project documentation
```

---

## ⚙️ Installation

Clone this repository:

```bash
git clone https://github.com/<your-username>/weight-prediction-using-linear-regression.git
cd weight-prediction-using-linear-regression
```

Install the required packages:

```bash
pip install -r requirements.txt
```

---

## ▶️ Usage

### Train the model

```bash
python src/train.py
```

### Make predictions

```bash
python src/predict.py
```

---

## 📊 Example

```python
from src.predict import predict_weight

print(predict_weight(height=170, gender="Male"))
# Output: ~65.4 kg
```

---

## ✅ Requirements

* Python 3.8+
* pandas
* numpy
* scikit-learn

---

## 🚀 Future Improvements

* Add more features (age, lifestyle, etc.)
* Try other algorithms (Ridge, Lasso, Decision Trees)
* Deploy as a web app using Flask/Streamlit

---

## 🤝 Contributing

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.

---

## 📜 License

This project is licensed under the MIT License.

