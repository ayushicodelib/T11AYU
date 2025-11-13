# Titanic Data Cleaning & Preprocessing - Complete Guide

## 📋 Project Overview

This project is a comprehensive guide to data cleaning and preprocessing using the Titanic dataset. It demonstrates best practices for preparing raw data for machine learning applications.

## 📁 Files Included

### Main Notebook
- **`Data_Cleaning_Preprocessing.ipynb`** - Complete Jupyter notebook with all preprocessing steps

### Dataset Files
- **`Titanic-Dataset.csv`** - Original raw dataset (891 passengers, 11 features)
- **`Titanic-Dataset-Cleaned.csv`** - Output: Cleaned and preprocessed dataset (ready for ML)

## 🎯 What You'll Learn

### 1. Data Exploration (Section 1-2)
- Load and inspect datasets
- Check data types and structures
- Analyze missing values
- Generate statistical summaries

### 2. Missing Value Imputation (Section 3)
- Identify columns with missing data
- Apply median imputation for numerical features
- Apply mode imputation for categorical features
- Drop irrelevant/sparse columns
- Verify completeness

### 3. Categorical Encoding (Section 4)
- Label encode binary features (Sex: 0/1)
- One-hot encode nominal categories (Embarked: S/C/Q)
- Create dummy variables
- Verify encoding results

### 4. Feature Scaling (Section 5)
- Apply standardization (Z-score normalization)
- Visualize before/after scaling
- Ensure features have mean=0, std=1
- Prepare features for ML algorithms

### 5. Outlier Detection & Removal (Section 6)
- Visualize outliers with boxplots
- Apply IQR (Interquartile Range) method
- Apply Z-score method as alternative
- Compare statistics before/after removal
- Remove anomalous records

### 6. Final Analysis & Export (Section 7-8)
- Generate comprehensive statistics
- Create correlation analysis
- Export cleaned dataset to CSV
- Document all changes

## 🚀 How to Use

### Prerequisites
```bash
pip install pandas numpy matplotlib seaborn scikit-learn scipy
```

### Running the Notebook

1. **Open Jupyter**:
   ```bash
   jupyter notebook
   ```

2. **Navigate to the notebook**:
   - Open `Data_Cleaning_Preprocessing.ipynb`

3. **Execute cells sequentially**:
   - Run each cell from top to bottom
   - Read markdown explanations for context
   - Observe visualizations and statistics

### Alternative: Run in Google Colab
1. Upload the notebook to Google Colab
2. Upload the CSV file
3. Update the file path in the first code cell
4. Run all cells

## 📊 Dataset Information

### Original Dataset (Titanic-Dataset.csv)
| Metric | Value |
|--------|-------|
| Rows | 891 |
| Columns | 11 |
| Missing Values | 177 |
| Data Types | 5 object, 5 numeric, 1 integer |

### Cleaned Dataset (Titanic-Dataset-Cleaned.csv)
| Metric | Value |
|--------|-------|
| Rows | ~800 (outliers removed) |
| Columns | 9 |
| Missing Values | 0 |
| Data Types | All numeric |

### Features in Original Dataset
- **PassengerId**: Passenger ID (removed)
- **Survived**: Target variable (0=No, 1=Yes)
- **Pclass**: Ticket class (1st, 2nd, 3rd)
- **Name**: Passenger name (removed)
- **Sex**: Gender (encoded: 0/1)
- **Age**: Age in years (median imputed)
- **SibSp**: Number of siblings/spouses
- **Parch**: Number of parents/children
- **Ticket**: Ticket number (removed)
- **Fare**: Ticket fare (median imputed)
- **Cabin**: Cabin number (dropped - 77% missing)
- **Embarked**: Port of embarkation (encoded: S/C/Q)

## 📈 Key Preprocessing Decisions

### Why Median Imputation for Age?
- Median is robust to outliers
- Better for skewed distributions
- More reliable than mean for this dataset

### Why Drop Cabin Column?
- 77% of values are missing
- Insufficient data for reliable imputation
- Sparse features hurt model performance

### Why Standardize Features?
- ML algorithms perform better with normalized scales
- Prevents high-magnitude features from dominating
- Improves convergence in gradient-based methods

### Why Remove Outliers?
- Improved model generalization
- Cleaner distribution for training
- Reduced noise in predictions

## 🔍 Validation Metrics

After preprocessing, the dataset has:
- ✅ **100% data completeness** - Zero missing values
- ✅ **All numerical features** - Ready for ML algorithms
- ✅ **Standardized features** - Mean=0, Std=1
- ✅ **No outliers** - IQR method applied
- ✅ **Balanced encoding** - Categorical→Numerical
- ✅ **Quality verified** - Correlation analysis complete

## 📝 Code Structure

### Setup Cell (Lines 1-27)
- Import libraries
- Configure visualization settings
- Load dataset

### Analysis Cells (Lines 28-150)
- Statistical summary
- Missing value analysis
- Data type investigation

### Preprocessing Cells (Lines 151-400)
- Handle missing values
- Encode categorical features
- Scale numerical features
- Detect and remove outliers

### Finalization Cells (Lines 401-450)
- Generate final statistics
- Create visualizations
- Export cleaned dataset

## 🎓 Learning Outcomes

After completing this notebook, you will:
1. ✓ Understand data preprocessing fundamentals
2. ✓ Know multiple strategies for handling missing data
3. ✓ Apply categorical encoding techniques
4. ✓ Normalize/standardize features properly
5. ✓ Detect and handle outliers effectively
6. ✓ Validate data quality comprehensively
7. ✓ Export clean data ready for ML modeling

## 🔧 Customization

### For Your Own Dataset:
1. Replace the CSV file path
2. Adjust column names in preprocessing steps
3. Modify imputation strategies based on your data
4. Adjust outlier thresholds (IQR, Z-score)
5. Verify encoding methods match your needs

### Common Adjustments:
```python
# Change file path
df = pd.read_csv('your_dataset.csv')

# Adjust imputation columns
cols_to_impute = ['your_col1', 'your_col2']

# Change outlier threshold
threshold = 2  # Instead of 3 for stricter removal

# Adjust scaling
from sklearn.preprocessing import MinMaxScaler
scaler = MinMaxScaler()
```

## 📚 Further Reading

- [Pandas Documentation](https://pandas.pydata.org/)
- [Scikit-learn Preprocessing](https://scikit-learn.org/stable/modules/preprocessing.html)
- [Feature Engineering Guide](https://machinelearningmastery.com/feature-engineering/)
- [Outlier Detection Methods](https://en.wikipedia.org/wiki/Anomaly_detection)

## ✅ Verification Checklist

Before using the cleaned dataset, verify:
- [ ] All missing values are handled
- [ ] All categorical features are encoded
- [ ] All numerical features are scaled
- [ ] Outliers are removed
- [ ] Dataset shape matches expectations
- [ ] No data leakage between train/test
- [ ] Target variable is untouched
- [ ] Output file is created successfully

## 📞 Support

If you encounter issues:
1. Check that all libraries are installed: `pip install -r requirements.txt`
2. Verify file paths are correct
3. Ensure sufficient disk space for exports
4. Review error messages carefully
5. Check data format consistency

## 📄 License

This project uses the Titanic dataset from Kaggle.

---

**Last Updated**: November 13, 2025
**Status**: ✅ Complete and Ready for Use
