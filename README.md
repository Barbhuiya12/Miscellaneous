# Machine Learning Notebooks - Google Colab Ready

A comprehensive collection of Google Colab–ready Jupyter notebooks that teach classic machine learning and time-series workflows. Each notebook is a self-contained tutorial that demonstrates complete machine learning pipelines from data loading to model evaluation.

## 🚀 Featured End-to-End ML Pipeline Notebook

### **K-Nearest Neighbors Classification**
Our flagship notebook demonstrates a complete machine learning workflow using the K-NN algorithm for social media ad prediction. This notebook serves as the perfect entry point for understanding the full ML pipeline.

**Dataset:** Social Network Ads dataset - predicts car purchasing behavior based on user demographics and salary data.

**Key Features:**
- 📊 **Complete Data Pipeline**: Import, preprocessing, and exploratory data analysis
- 🔧 **Data Preprocessing**: Feature scaling and train/test splitting
- 🤖 **Model Training**: K-NN classifier implementation with hyperparameter tuning
- 📈 **Evaluation Metrics**: Confusion matrix, accuracy score, and classification report
- 🎨 **Visualization**: Decision boundary visualization and performance plots
- 💾 **Model Persistence**: Save and load trained models for deployment

**[Open in Google Colab](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/K_nearest_neighbors_Classification.ipynb)**

### Required Packages
```bash
pip install numpy pandas matplotlib scikit-learn
```

---

## 📚 Complete Notebook Collection

### 📈 **Regression Notebooks**
| Notebook | Algorithm | Dataset | Key Features |
|----------|-----------|---------|--------------|
| [Simple Linear Regression](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Simple_linear_regression.ipynb) | Linear Regression | Salary vs Experience | Basic regression concepts, visualization |
| [Multiple Linear Regression](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Multiple_linear_Regression.ipynb) | Multiple Linear Regression | 50 Startups | Feature selection, model evaluation |
| [Polynomial Regression](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Polynomial_regression.ipynb) | Polynomial Regression | Position Salaries | Non-linear relationships, degree selection |
| [Support Vector Regression](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Support_vector_regression.ipynb) | SVR | Position Salaries | Kernel tricks, hyperparameter tuning |
| [Random Forest Regression](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Random_forest_regression.ipynb) | Random Forest | Position Salaries | Ensemble methods, feature importance |

### 🎯 **Classification Notebooks**
| Notebook | Algorithm | Dataset | Key Features |
|----------|-----------|---------|--------------|
| [K-Nearest Neighbors](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/K_nearest_neighbors_Classification.ipynb) | K-NN | Social Network Ads | **Complete pipeline**, feature scaling, visualization |

### ⏰ **Time Series Analysis Notebooks**
| Notebook | Algorithm | Dataset | Key Features |
|----------|-----------|---------|--------------|
| [AR, ARMA, ARIMA](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/AR,ARMA,ARIMA.ipynb) | ARIMA Models | Time Series Data | Stationarity testing, model selection, forecasting |
| [Hidden Markov Models](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Application_of_Hidden_Marcov_Model.ipynb) | HMM | Sequential Data | State modeling, sequence prediction |

### 🔬 **Specialized Applications**
| Notebook | Domain | Key Features |
|----------|--------|--------------|
| [Oil and Gas Prediction](https://colab.research.google.com/github/Barbhuiya12/Machine-Learning-/blob/main/Oil_and_Gas_Prediction%20%20Project_0.5%20.ipynb) | Energy | Nonlinear parameter optimization, gekko solver |

---

## 🛠️ Common Features Across All Notebooks

### **Data Handling**
- **Import & Loading**: pandas for CSV files and data manipulation
- **Preprocessing**: Feature scaling, encoding, missing value handling
- **Train/Test Splits**: Proper data splitting for model validation

### **Model Development**
- **Algorithm Implementation**: scikit-learn for most ML algorithms
- **Hyperparameter Tuning**: Grid search and manual optimization
- **Model Selection**: Comparison of different approaches

### **Evaluation & Visualization**
- **Performance Metrics**: Accuracy, MSE, R², confusion matrices
- **Data Visualization**: matplotlib for plots and charts
- **Result Interpretation**: Clear explanations of model outputs

### **Model Persistence**
- **Save/Load Models**: pickle or joblib for model serialization
- **Deployment Ready**: Trained models ready for production use

---

## 🚀 Getting Started

### **Option 1: Start with the Complete Pipeline**
Begin with the **K-Nearest Neighbors Classification** notebook for a comprehensive understanding of the entire ML workflow.

### **Option 2: Choose Your Algorithm**
Select a specific algorithm notebook based on your learning goals:
- **Beginners**: Start with Simple Linear Regression
- **Intermediate**: Try Multiple Linear Regression or K-NN Classification  
- **Advanced**: Explore ARIMA time series or Random Forest

### **Option 3: Follow the Learning Path**
1. **Regression Fundamentals**: Simple → Multiple → Polynomial
2. **Advanced Regression**: SVR → Random Forest
3. **Classification**: K-Nearest Neighbors
4. **Time Series**: ARIMA → Hidden Markov Models

---

## 📦 Installation Requirements

Most notebooks work with Google Colab's pre-installed packages. For additional packages:

```bash
# Core ML packages
pip install numpy pandas matplotlib scikit-learn

# Time series analysis
pip install pmdarima statsmodels

# Optimization (for Oil & Gas notebook)
pip install gekko
```

---

## 🎯 Learning Outcomes

After completing these notebooks, you will master:
- **Data Preprocessing**: Cleaning, scaling, and feature engineering
- **Model Selection**: Choosing the right algorithm for your problem
- **Hyperparameter Tuning**: Optimizing model performance
- **Evaluation Techniques**: Proper model validation and metrics
- **Visualization**: Communicating results effectively
- **Model Deployment**: Saving and using trained models

---

## 📖 Dataset Sources

- **Social Network Ads**: Synthetic dataset for classification
- **Position Salaries**: Salary progression data for regression
- **50 Startups**: Business metrics for multiple regression
- **Time Series**: Various time series datasets for forecasting
- **Oil & Gas**: Domain-specific prediction data

---

## 🤝 Contributing

This repository is designed for educational purposes. Feel free to:
- Use notebooks for learning and teaching
- Suggest improvements or new algorithms
- Report issues or unclear explanations

---

## 📄 License

This project is open source and available for educational use.

---

**Start your machine learning journey today! Click any notebook link above to begin learning in Google Colab.** 🚀