# Machine Learning Internship - Elevvo Pathways

This project is a part of my **Machine Learning Internship** at **Elevvo Pathways**, Egypt.

## Internship Details

- **Company:** Elevvo Pathways, Egypt
- **Internship Period:** July - August 2025

# Student Score Prediction Project

## 📋 Task Objective

This project implements a comprehensive machine learning analysis to predict students' exam scores based on various performance factors. The primary goal is to build predictive models that can estimate final exam scores using study hours and other educational factors, providing insights into what drives academic performance.

Predicting student performance on exams can help educators, institutes and colleges identify candidates who need extra support. 

### Key Objectives:
- **Primary**: Build a linear regression model to predict exam scores based on study hours
- **Secondary**: Explore the impact of additional factors on academic performance
- **Advanced**: Implement polynomial regression and feature combination experiments
- **Analysis**: Perform comprehensive data cleaning, visualization, and model evaluation

## 📊 Dataset Used

### Dataset: StudentPerformanceFactors.csv
- **Source**: Kaggle Student Performance Factors Dataset - https://www.kaggle.com/datasets/lainguyn123/student-performance-factors
- **Size**: 6,607 student records with 20 features
- **Target Variable**: `Exam_Score` (range: 55-101 points)

### Features Included:
**Numerical Features (7):**
- `Hours_Studied`: Study time in hours
- `Attendance`: Attendance percentage
- `Sleep_Hours`: Hours of sleep per night
- `Previous_Scores`: Previous academic performance
- `Tutoring_Sessions`: Number of tutoring sessions
- `Physical_Activity`: Physical activity hours per week
- `Exam_Score`: Target variable (final exam score)

**Categorical Features (13):**
- `Parental_Involvement`: Low/Medium/High
- `Access_to_Resources`: Low/Medium/High
- `Extracurricular_Activities`: Yes/No
- `Motivation_Level`: Low/Medium/High
- `Internet_Access`: Yes/No
- `Family_Income`: Low/Medium/High
- `Teacher_Quality`: Low/Medium/High
- `School_Type`: Public/Private
- `Peer_Influence`: Positive/Neutral/Negative
- `Learning_Disabilities`: Yes/No
- `Parental_Education_Level`: High School/College/Postgraduate
- `Distance_from_Home`: Near/Moderate/Far
- `Gender`: Male/Female

## 🤖 Models Applied

### 1. **Simple Linear Regression (Primary Task)**
- **Features**: Hours_Studied only
- **Equation**: `Exam_Score = 0.2857 × Hours_Studied + 61.5112`
- **Performance**: R² = 0.2320, RMSE = 3.29
- **Statistical Significance**: p < 0.001 (highly significant)

### 2. **Multiple Linear Regression (All Features)**
- **Features**: All 19 features (encoded categorical variables)
- **Performance**: R² = 0.6888, RMSE = 2.10
- **Improvement**: 197% better than single-feature model

### 3. **Polynomial Regression (Bonus)**
- **Degrees Tested**: 2, 3, and 4
- **Best Performance**: Degree 3 (R² = 0.2328)
- **Finding**: Minimal improvement over linear model

### 4. **Feature Combination Experiments (Bonus)**
Tested 6 different feature combinations:

| Combination | Features | R² Score | Performance |
|-------------|----------|----------|-------------|
| **Academic + Support** | Hours_Studied, Attendance, Previous_Scores, Tutoring_Sessions, Teacher_Quality | **0.6433** | Best |
| Top Correlated | Attendance, Hours_Studied, Previous_Scores, Tutoring_Sessions, Physical_Activity | 0.6422 | 2nd Best |
| Core Academic | Hours_Studied, Attendance, Previous_Scores | 0.6223 | 3rd Best |
| Family Factors | Hours_Studied, Parental_Involvement, Family_Income, Parental_Education | 0.2322 | 4th Best |
| Study + Sleep | Hours_Studied, Sleep_Hours | 0.2290 | 5th Best |
| Lifestyle | Hours_Studied, Sleep_Hours, Physical_Activity, Extracurricular_Activities | 0.2282 | 6th Best |

## 🔍 Key Results and Findings

### **Correlation Analysis**
- **Strongest Predictor**: Attendance (correlation: 0.581)
- **Second Strongest**: Hours_Studied (correlation: 0.446)
- **Weakest Predictor**: Sleep_Hours (correlation: -0.017)

### **Model Performance Comparison**

| Model | R² Score | RMSE | MAE | Improvement |
|-------|----------|------|-----|-------------|
| **All Features** | **0.6888** | **2.10** | **1.02** | **Best** |
| Academic + Support | 0.6433 | 2.25 | 1.26 | 2nd Best |
| Hours Studied Only | 0.2320 | 3.29 | 2.45 | Baseline |

### **Practical Insights**

1. **Study Time Impact**: Each additional hour studied increases exam score by approximately 0.29 points
2. **Attendance Critical**: Attendance has the strongest correlation with exam performance
3. **Support Systems Matter**: Academic support features (tutoring, teacher quality) significantly improve predictions
4. **Diminishing Returns**: Polynomial models show minimal improvement over linear relationships

### **Statistical Significance**
- **Hours_Studied coefficient**: 0.2857 ± 0.008 (95% CI: [0.270, 0.302])
- **P-value**: < 0.001 (highly statistically significant)
- **Confidence**: Strong evidence that study hours predict exam scores

### **Feature Importance (Top 5)**
1. **Internet_Access** (coefficient: 0.968)
2. **Learning_Disabilities** (coefficient: -0.875)
3. **Extracurricular_Activities** (coefficient: 0.569)
4. **Peer_Influence** (coefficient: 0.533)
5. **Tutoring_Sessions** (coefficient: 0.502)

## 📈 Data Quality and Preprocessing

### **Data Cleaning Performed**
- **Missing Values**: 235 total missing values handled
- **Duplicates**: 0 duplicate records found
- **Outliers**: Detected and analyzed using IQR method
- **Encoding**: Categorical variables encoded using LabelEncoder

### **Data Distribution**
- **Target Variable**: Exam scores range from 55-101 (mean: 67.24, std: 3.89)
- **Study Hours**: Range from 4-31 hours (mean: 19.5 hours)
- **Attendance**: Range from 60-100% (mean: 82.3%)

## 🎯 Recommendations

### **For Educators**
1. **Focus on Attendance**: Implement strategies to improve student attendance
2. **Study Time Optimization**: Encourage effective study habits and time management
3. **Support Systems**: Invest in tutoring programs and quality teaching
4. **Resource Access**: Ensure students have access to necessary resources

### **For Students**
1. **Consistent Attendance**: Regular attendance is the strongest predictor of success
2. **Balanced Study**: Quality study time is more important than quantity
3. **Seek Support**: Utilize tutoring and teacher resources when needed
4. **Extracurricular Balance**: Participate in activities but maintain academic focus

### **For Model Deployment**
1. **Use Multi-Feature Model**: Provides 197% better predictions than single-feature model
2. **Monitor Key Features**: Track attendance, study hours, and support utilization
3. **Regular Updates**: Retrain models with new data for better accuracy
4. **Interpretability**: Focus on actionable insights rather than just predictions

## 🛠️ Technical Implementation

### **Libraries Used**
- **Data Manipulation**: pandas, numpy
- **Visualization**: matplotlib, seaborn
- **Machine Learning**: scikit-learn
- **Statistical Analysis**: scipy

### **Key Techniques**
- **Train-Test Split**: 80-20 split with random_state=42
- **Cross-Validation**: Model evaluation on separate test set
- **Feature Engineering**: Polynomial features and categorical encoding
- **Model Evaluation**: MAE, MSE, RMSE, R² metrics

## 📁 Project Structure

```
Student-Score-Prediction/
├── student_score_prediction.ipynb    # Main analysis notebook
├── StudentPerformanceFactors.csv     # Dataset
└── README.md                         # This file
```

## 🚀 Getting Started

1. **Clone/Download** the project files
2. **Install Dependencies**:
   ```bash
   pip install pandas numpy matplotlib seaborn scikit-learn scipy
   ```
3. **Run the Notebook**:
   ```bash
   jupyter notebook student_score_prediction.ipynb
   ```

## 📊 Model Performance Summary

| Metric | Hours Only | All Features | Best Combo |
|--------|------------|--------------|------------|
| **R² Score** | 0.2320 | **0.6888** | 0.6433 |
| **RMSE** | 3.29 | **2.10** | 2.25 |
| **MAE** | 2.45 | **1.02** | 1.26 |
| **Interpretability** | **High** | Medium | Medium |

**Conclusion**: The multi-feature linear regression model provides the best balance of performance and interpretability, explaining 68.9% of the variance in exam scores while maintaining reasonable complexity.

---

*This project demonstrates comprehensive machine learning analysis, from basic linear regression to advanced feature engineering, providing actionable insights for educational improvement.*
