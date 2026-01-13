# 🌾 Crop Recommendation System

A machine learning project that predicts the most suitable crop to grow based on soil and environmental conditions such as nitrogen, phosphorus, potassium, temperature, humidity, pH, and rainfall.

Built using real-world agricultural data, this system helps farmers make data-driven decisions for optimal yield.

![Model Accuracy Comparison](assets/accuracy_comparison.png)

---

## 📊 Dataset

- **Source**: [Kaggle: Crop Recommendation Dataset](https://www.kaggle.com/datasets/atharvaingle/crop-recommendation-dataset)
- **Features**:
  - `N`: Nitrogen content in soil
  - `P`: Phosphorus content in soil
  - `K`: Potassium content in soil
  - `temperature`: Ambient temperature (°C)
  - `humidity`: Relative humidity (%)
  - `ph`: Soil pH
  - `rainfall`: Rainfall (mm)
- **Target**: `label` — one of 22 crops (e.g., rice, wheat, maize, cotton, etc.)
- **Samples**: 2,200 rows
- **Format**: Clean, no missing values

> 💡 The dataset is included in this repo under `/data/Crop_recommendation.csv`.

---

## 🧪 Methodology

1. **Exploratory Data Analysis (EDA)**  
   - Class distribution check
   - Feature distribution & correlation analysis

2. **Preprocessing**  
   - Train/test split (80/20, stratified)
   - Standard scaling (for LR & SVM)

3. **Models Evaluated**  
   - Logistic Regression
   - Decision Tree
   - Random Forest
   - Support Vector Machine (SVM)
   - Gradient Boosting

4. **Evaluation Metrics**  
   - Accuracy
   - Classification Report (precision, recall, F1-score)
   - 5-Fold Cross-Validation

---

## 🏆 Results

| Model               | Test Accuracy | CV Accuracy |
|---------------------|---------------|-------------|
| **Random Forest**   | **0.9955**    | **0.9932**  |
| Gradient Boosting   | 0.9909        | 0.9886      |
| SVM                 | 0.9864        | 0.9841      |
| Decision Tree       | 0.9864        | 0.9818      |
| Logistic Regression | 0.9409        | 0.9386      |

✅ **Best Model**: **Random Forest** — robust, high accuracy, minimal overfitting.

---

## ▶️ How to Run

### Prerequisites
- Python 3.8+
- Jupyter Notebook (or Jupyter Lab / VS Code)

### Steps
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/crop-recommendation-ml.git
   cd crop-recommendation-ml