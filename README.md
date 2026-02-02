# ML Model Comparison Using GEKKO-Generated Simulation Data

This project showcases an end-to-end workflow that combines mathematical simulation with machine learning. Synthetic data is generated using the GEKKO optimization library, after which multiple regression models are trained and evaluated to predict system outputs. The goal is to compare model performance and identify the best-performing algorithm using RMSE as the evaluation metric.

---

## 🚀 Project Overview

We simulate a simple mathematical relationship:

y = a × b

Using GEKKO, random values of parameters `a` and `b` are generated, and the resulting output `y` is computed. This simulated dataset is then used to train and compare several machine learning models.

The workflow includes:

- System modeling and data generation with GEKKO  
- Dataset creation (1000 samples)  
- Train-test split  
- Training multiple ML regression models  
- Performance evaluation using RMSE  
- Visualization of model comparison  

---

## 🧠 Models Implemented

The following models are trained and evaluated:

- Linear Regression  
- Decision Tree Regressor  
- Random Forest Regressor  
- Support Vector Regressor (SVR)  
- Gradient Boosting Regressor  

Each model predicts the output `y` from inputs `a` and `b`.

---

## 🛠️ Tech Stack

- Python  
- GEKKO (for simulation and data generation)  
- Pandas & NumPy (data handling)  
- Scikit-learn (machine learning models & metrics)  
- Matplotlib (visualization)  

---

## 📊 Methodology

1. **Simulation Setup**
   - A GEKKO model is created with parameters `a` and `b`.
   - The equation `y = a * b` defines the system.

2. **Data Generation**
   - Random values are sampled for `a` (0.5–2.0) and `b` (1.0–5.0).
   - GEKKO solves the model for each sample.
   - 1000 data points are collected into a DataFrame with columns:
     - `a`
     - `b`
     - `output`

3. **Train-Test Split**
   - Features: `a`, `b`
   - Target: `output`
   - Split: 80% training, 20% testing

4. **Model Training**
   - Each regression model is trained on the training set.

5. **Evaluation**
   - Predictions are made on the test set.
   - RMSE (Root Mean Squared Error) is computed for each model.

6. **Model Comparison**
   - RMSE scores are stored in a results table.
   - A bar chart visualizes performance across models.
   - The model with the lowest RMSE is selected as the best performer.

---

## 📈 Results

The project outputs:

- A comparison table of RMSE values for all models  
- Identification of the best-performing model  
- A bar graph showing RMSE vs Model  

Since the underlying relationship is simple and deterministic, tree-based and ensemble models typically achieve near-zero RMSE, demonstrating their ability to perfectly learn the simulated function.

---

## ▶️ How to Run

1. Clone this repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
