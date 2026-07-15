# CROP-RECOMMENDATION-USING-ENSEMBLE-LEARNING
# 🌱 Crop Recommendation System Using Machine Learning

## 📌 Project Overview

The **Crop Recommendation System** is a Machine Learning project designed to recommend the most suitable crop based on soil nutrients and environmental conditions. This project utilizes advanced boosting algorithms to improve prediction accuracy and assist farmers in making informed agricultural decisions.

The project compares the performance of three powerful ensemble learning algorithms:

- 🚀 XGBoost Classifier
- 🐱 CatBoost Classifier
- 💡 LightGBM Classifier

The objective is to identify the best-performing model for accurate crop prediction.

---

## 📂 Dataset

**Dataset Name:** `Crop_recommendation.csv`

The dataset contains agricultural parameters that influence crop growth.

### Dataset Features

| Feature | Description |
|---------|-------------|
| N | Nitrogen content in soil |
| P | Phosphorus content in soil |
| K | Potassium content in soil |
| temperature | Temperature (°C) |
| humidity | Relative Humidity (%) |
| ph | Soil pH value |
| rainfall | Rainfall (mm) |
| label | Recommended Crop (Target Variable) |

---

## 🎯 Project Objectives

- Analyze agricultural data.
- Preprocess and clean the dataset.
- Train multiple boosting models.
- Compare model performance.
- Recommend the most suitable crop based on environmental conditions.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- CatBoost
- LightGBM
- Joblib

---

## 📁 Project Structure

```
Crop-Recommendation-System/
│
├── Crop_recommendation.csv
├── Crop_Recommendation.ipynb
├── trained_model.pkl
├── README.md
├── requirements.txt
└── images/
```

---

## ⚙️ Project Workflow

### 1️⃣ Data Collection

- Load the crop recommendation dataset.

### 2️⃣ Data Preprocessing

- Check missing values
- Remove duplicate records
- Explore dataset statistics
- Encode target labels
- Train-Test Split
- Feature Scaling (if required)

### 3️⃣ Exploratory Data Analysis (EDA)

- Correlation Heatmap
- Distribution Plots
- Box Plots
- Feature Importance

### 4️⃣ Model Training

The following Machine Learning models were implemented:

- XGBoost Classifier
- CatBoost Classifier
- LightGBM Classifier

### 5️⃣ Prediction

The trained model predicts the most suitable crop based on the user's input values.

### 6️⃣ Model Evaluation

Performance comparison using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

---

## 🤖 Machine Learning Models

### 🚀 XGBoost Classifier

- Gradient Boosting Framework
- Handles overfitting effectively
- High prediction accuracy
- Optimized for speed and performance

---

### 🐱 CatBoost Classifier

- Handles categorical features efficiently
- Minimal preprocessing required
- Reduces prediction bias
- Excellent performance on structured datasets

---

### 💡 LightGBM Classifier

- Fast training speed
- Low memory usage
- High accuracy
- Efficient with large datasets

---

## 📊 Model Evaluation Metrics

The models were evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-Score
- Confusion Matrix
- Classification Report

The best-performing model was selected based on overall prediction performance.

---

## 📈 Results

The project compares the prediction performance of:

- XGBoost Classifier
- CatBoost Classifier
- LightGBM Classifier

The model with the highest accuracy and balanced evaluation metrics is chosen for crop recommendation.

---

## 🚀 Installation

### Clone the Repository

```bash
git clone https://github.com/your-username/Crop-Recommendation-System.git
```

### Navigate to the Project Folder

```bash
cd Crop-Recommendation-System
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

### Open Jupyter Notebook

```bash
jupyter notebook
```

Open:

```
Crop_Recommendation.ipynb
```

Or run the Python script:

```bash
python crop_recommendation.py
```

---

## 📦 Required Libraries

```text
numpy
pandas
matplotlib
seaborn
scikit-learn
xgboost
catboost
lightgbm
joblib
```

Install manually:

```bash
pip install numpy pandas matplotlib seaborn scikit-learn xgboost catboost lightgbm joblib
```

---

## 📊 Sample Input

| Feature | Example |
|----------|---------|
| Nitrogen | 90 |
| Phosphorus | 42 |
| Potassium | 43 |
| Temperature | 20.8 |
| Humidity | 82 |
| pH | 6.5 |
| Rainfall | 202 |

### Sample Output

```
Recommended Crop:
Rice
```

---

## 🌾 Applications

- Smart Farming
- Precision Agriculture
- Crop Yield Optimization
- Agricultural Decision Support Systems
- Farmer Advisory Systems

---

## 🔮 Future Enhancements

- Hyperparameter Optimization
- Cross Validation
- Feature Selection
- Web Application using Flask or Streamlit
- Cloud Deployment
- Mobile Application Integration

---

## 🤝 Contribution

Contributions are welcome!

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push to your branch.
5. Open a Pull Request.

---

## 📜 License

This project is developed for educational and research purposes.

---

## 👩‍💻 Author

**Kandela Navya**

Final Year B.Tech Student

**Skills:** Machine Learning | Data Science | Python | XGBoost | CatBoost | LightGBM

---

## ⭐ If you found this project useful, don't forget to star ⭐ the repository!
