# Privacy-Preserving Federated Learning for Mental Health Prediction

A federated learning system that predicts DASS-21 mental health outcomes using Paillier Homomorphic Encryption and SHAP Explainability — without sharing patient data.

---

## Project Overview

- **Goal**: Predict DASS-21 mental health condition (Normal / Not Normal)
- **Approach**: Federated Learning across 3 simulated hospital clients
- **Privacy**: Paillier Homomorphic Encryption on all model updates
- **Explainability**: SHAP feature importance analysis
- **Dataset**: 1026 patients, 20 features after SHAP selection

---

## Results

| Metric           | Value                              |
|------------------|------------------------------------|
| Average Accuracy | 75.44%                             |
| Average PR-AUC   | 57.64%                             |
| PR-AUC vs Random | 2.8x better than random (20%)      |
| Top Feature      | Disease_No                         |

---

## Requirements

```
Python 3.8+
pandas
numpy
scikit-learn
phe (Paillier encryption)
shap
matplotlib
joblib
```

---

## How to Run

### Step 1 — Open in Google Colab

Upload the following files to your Colab session:

```
project.ipynb
dataset.xlsx
```

### Step 2 — Install Required Libraries

```python
pip install phe shap 
```

### Step 3 — Run Cells in Order

| Block               | Description                                      |
|---------------------|--------------------------------------------------|
| 1. Preprocessing    | Load dataset, clean, encode, scale              |
| 2. Feature Selection| SHAP top 20 feature selection                   |
| 3. Federated Training| Train across 3 clients with encryption         |
| 4. SHAP Explanation | Global feature importance plot                  |
| 5. Metrics          | Results table and performance plots             |
| 6. Sample Prediction| Predict on a patient row with SHAP              |

---


## Project Structure

```
project/
│
├── project.ipynb
├── dataset.xlsx
└── README.md
```

---

## How Federated Learning Works

```
3 Clients (Hospitals) train locally
        ↓
Each client encrypts weight updates
using Paillier Homomorphic Encryption
        ↓
Server aggregates encrypted updates
without seeing individual values
        ↓
Server decrypts final sum and updates global model
        ↓
Updated model sent back to clients
        ↓
Repeat for 50 rounds × 5 folds
```

---

## Key Findings

- **Disease_No** is the strongest predictor of DASS-21
- Physically healthy patients show higher mental health risk patterns
- Blood pressure, age, and physiological markers are important predictors
- Model achieves **75.44% accuracy** with full privacy preservation

---

## Future Enhancements

- Deploy on real distributed systems
- Apply SMOTE for class balancing
- Build Streamlit interface for doctors
- Add differential privacy
- Use larger dataset

---

## Technologies Used

| Technology     | Purpose                      |
|----------------|------------------------------|
| Python         | Core programming language    |
| Scikit-learn   | Machine learning             |
| Paillier (phe) | Encryption                   |
| SHAP           | Explainability               |
| Pandas/NumPy   | Data processing              |
| Matplotlib     | Visualization                |
| Joblib         | Model saving                 |
| Google Colab   | Development environment      |

---
