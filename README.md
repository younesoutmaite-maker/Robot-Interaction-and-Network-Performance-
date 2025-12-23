# Robot-Interaction-and-Network-Performance-
A machine learning project that predicts the complexity level of robotic tasks in 6G-enabled industrial environments. The system analyzes robotic interaction data and network performance metrics to classify tasks, enabling optimized resource allocation and workflow management in smart factories and automated facilities

##  Project Overview
**A machine learning system that predicts robotic task complexity (Simple/Medium/Complex) in 6G-enabled industrial environments.**  
The system analyzes robotic interaction data and network performance metrics to enable optimized resource allocation and workflow management in smart factories.

##  Key Results
- **Final Accuracy**: 98.85% on test set
- **Best Model**: Optimized Logistic Regression (Grid Search optimized)
- **Feature Selection**: 15/25 features selected using ANOVA + Mutual Information
- **Dataset**: 10,876 samples, perfectly balanced classes

##  Project Structure
The project follows a systematic 6-block approach:

### **Block 1: Data Loading & Initial Exploration**
- Loaded robot_interaction_dataset.csv (10,876 samples × 21 features)
- Initial data inspection, descriptive statistics, and column analysis

### **Block 2: Exploration and Preprocessing**
- **Target Analysis**: Encoded 'Task Complexity' (Simple → 2, Medium → 1, Complex → 0)
- **Feature Selection**: Excluded non-predictive columns (Robot ID, timestamps, performance_score to avoid data leakage)
- **Preprocessing**: 
  - Numerical features: StandardScaler
  - Categorical features: OneHotEncoder (4 variables → 13 encoded features)
- **Train-Test Split**: 80/20 stratified split (8,700 train / 2,176 test samples)

### **Block 3: Feature Selection (ANOVA + Mutual Information)**
- **Methods**: ANOVA F-test (linear relationships) + Mutual Information (non-linear relationships)
- **Results**: Selected top 15 features from original 25
- **Key Features Selected**: Throughput, Latency, Action Duration, AI Decision Time, Model Accuracy, and categorical encodings

### **Block 4: Basic Modeling (3 Models)**
1. **Decision Tree**: 77.67% accuracy (baseline)
2. **Logistic Regression**: 97.89% accuracy (best baseline)
3. **SVM (RBF)**: 96.92% accuracy

### **Block 5: Optimization & Ensemble Methods**
- **Grid Search for Logistic Regression**: Optimized hyperparameters (C=100, solver='sag')
- **Ensemble Methods Tested**: Random Forest, AdaBoost, Gradient Boosting, XGBoost, Stacking
- **Best Model**: Optimized Logistic Regression (98.90% accuracy)
- **Comparison**: Tested 9 models total, Logistic Regression outperformed complex ensembles

### **Block 6: Advanced Evaluation & Complete Pipeline**
- **Advanced Metrics**: ROC/AUC curves (99.91% macro-average AUC)
- **Confusion Matrix**: Minimal errors (24/2,176 misclassifications)
- **Production Pipeline**: Complete preprocessing + feature selection + classification pipeline
- **Cross-Validation**: 95.60% ± 0.62% (5-fold stratified)

##  How to Use This Code
Each block is self-contained and can be run sequentially:
1. Start with Block 1 for data loading
2. Run each block in order (1 → 2 → 3 → 4 → 5 → 6)
3. The final pipeline is saved in `/robot_task_complexity_models/`

##  Key Insights
1. **Linear Separability**: Logistic Regression outperformed non-linear models, suggesting strong linear relationships
2. **Feature Importance**: Throughput, Latency, and Action Duration are most predictive
3. **Data Quality**: Perfect class balance and clean data contributed to exceptional performance
4. **Production Ready**: Complete pipeline created for deployment

##  Technologies Used
- **Python**: pandas, numpy, scikit-learn, matplotlib, seaborn
- **Machine Learning**: Logistic Regression, SVM, Decision Tree, Random Forest, XGBoost, Stacking
- **Feature Selection**: ANOVA, Mutual Information, SelectKBest
- **Optimization**: Grid Search with 5-fold cross-validation

##  Generated Files
- **Models**: 6 trained models saved in `/robot_task_complexity_models/`
- **Visualizations**: 8 comprehensive plots generated throughout analysis
- **Results**: Complete model comparison table with all metrics

##  Business Value
This system enables:
- **Predictive resource allocation** in smart factories
- **Real-time complexity assessment** for robotic tasks
- **6G network optimization** based on task requirements
- **Workflow automation** with complexity-aware scheduling

---
*Project completed as part of Machine Learning coursework - Demonstrating complete ML pipeline from data exploration to production-ready deployment.*
