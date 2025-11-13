# 🚀 Quick Start Guide

## Installation (5 minutes)

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Start Jupyter
```bash
jupyter notebook
```

### Step 3: Open the Notebook
- Navigate to: `Data_Cleaning_Preprocessing.ipynb`
- Click to open

---

## Running the Notebook (10 minutes)

### Option A: Run All Cells
1. Click: `Cell → Run All`
2. Wait for completion
3. Check output for "PREPROCESSING COMPLETE!"

### Option B: Run Cells Sequentially
1. Click on first code cell
2. Press: `Shift + Enter` to run
3. Repeat for each cell
4. Read explanations between cells

### Option C: Run Specific Sections
1. Click on section you want
2. Run cells in that section
3. View results and visualizations

---

## Expected Output

After running all cells, you should see:

✅ **Dataset Overview**
- 891 rows × 11 columns loaded

✅ **Statistical Summary**
- Mean, median, min, max values displayed

✅ **Missing Values Analysis**
- Heatmap showing 177 missing values
- Bar chart of missing percentages

✅ **Imputation Results**
- Age: filled with 28.0
- Embarked: filled with 'S'
- Fare: filled with 14.45

✅ **Encoding Results**
- Sex: encoded to 0/1
- Embarked: one-hot encoded

✅ **Scaling Results**
- Before/after histograms
- Mean ≈ 0, Std ≈ 1

✅ **Outlier Removal**
- IQR method applied
- Z-score comparison
- Before/after distributions

✅ **Final Dataset**
- ~800 rows × 9 columns
- 0 missing values
- All numeric features
- Ready for ML

✅ **Export Complete**
- File: `Titanic-Dataset-Cleaned.csv` created

---

## Key Parameters

### Can Be Modified:

```python
# Change imputation strategy
median_age = df_clean['Age'].median()  # → try .mean()

# Change outlier threshold
threshold = 3  # → try 2 for stricter removal

# Change scaling method
StandardScaler()  # → try MinMaxScaler()

# Change encoding
drop_first=True  # → try False for all categories
```

---

## Troubleshooting

### Issue: Module not found
**Solution**: Run `pip install -r requirements.txt`

### Issue: File not found
**Solution**: Ensure CSV is in same directory as notebook

### Issue: Kernel dies
**Solution**: Restart kernel (Kernel → Restart)

### Issue: Slow performance
**Solution**: Close other applications, or run specific sections

### Issue: Plots not showing
**Solution**: Restart kernel and re-run cells

---

## Output Files Generated

After running the notebook:

| File | Size | Purpose |
|------|------|---------|
| `Titanic-Dataset-Cleaned.csv` | ~20KB | Cleaned dataset for ML |

---

## What You Can Do Next

1. **Load the cleaned data**:
   ```python
   df_clean = pd.read_csv('Titanic-Dataset-Cleaned.csv')
   df_clean.head()
   ```

2. **Train a model**:
   ```python
   from sklearn.ensemble import RandomForestClassifier
   model = RandomForestClassifier()
   model.fit(X_train, y_train)
   ```

3. **Make predictions**:
   ```python
   predictions = model.predict(X_test)
   ```

---

## Typical Execution Time

- Full notebook run: 2-3 minutes
- Just data loading: 5 seconds
- Visualizations: 1-2 minutes
- Export: 5 seconds

---

## Best Practices

✅ Run cells sequentially (don't skip)
✅ Read markdown sections for context
✅ Check statistics after each step
✅ Look at visualizations carefully
✅ Modify parameters thoughtfully
✅ Keep original data backup
✅ Export results regularly

---

## Getting Help

### In the Notebook:
- Read markdown explanations
- Check printed statistics
- Review visualization titles
- Look at section comments

### Online Resources:
- Pandas docs: https://pandas.pydata.org/
- Scikit-learn: https://scikit-learn.org/
- Stack Overflow: Search error messages
- Jupyter help: Kernel → Restart & Clear Output

---

## Common Customizations

### For a Different Dataset:
```python
# Change file path
df = pd.read_csv('your_file.csv')

# Adjust column names
df_clean['your_column'].fillna(strategy)

# Modify encoding
df_clean = pd.get_dummies(df_clean, columns=['your_cat'])
```

### For Different Thresholds:
```python
# More aggressive outlier removal
threshold = 2  # Instead of 3

# Less aggressive
threshold = 4
```

---

## Time-Saving Tips

⚡ Use keyboard shortcut: `Shift + Enter` to run cells
⚡ Jump to cell: `Ctrl + F` then search for section
⚡ Comment out code: `Ctrl + /` to disable visualizations
⚡ Save regularly: `Ctrl + S` to checkpoint progress
⚡ Run in background: Use Jupyter on server

---

## Success Checklist

Before using cleaned data:
- [ ] Notebook ran without errors
- [ ] "PREPROCESSING COMPLETE!" message shown
- [ ] Cleaned CSV file created
- [ ] 0 missing values reported
- [ ] All features are numeric
- [ ] No data loss detected

---

**Ready to begin? Open the notebook and run it!** 🎉

---

*Questions? Check README.md for detailed documentation*
