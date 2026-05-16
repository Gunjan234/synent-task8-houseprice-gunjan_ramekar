# House Price Prediction - Task 8

## What is This Project?
I built a machine learning system to predict house prices based on characteristics like size, bedrooms, and location.

## The Data
- I used real house sales data from King County (Washington, USA)
- 21,613 houses with 20 features
- Features include: square feet, bedrooms, bathrooms, year built, etc.

## What I Did

### 1. Data Cleaning
First, I cleaned the data because real-world data is messy:
- Found and removed duplicate house records
- Removed ID numbers (not useful for prediction)
- Removed date column (not needed)

### 2. Feature Analysis
I analyzed which information was most important for predicting price:
- Square footage (size) is the strongest predictor
- Grade (construction quality) is second most important
- Number of bathrooms also matters

### 3. Testing Different Models
I trained and compared three different prediction models:

| Model | Accuracy | Error |
|-------|----------|-------|
| Linear Regression | 70% | $150,000 |
| Decision Tree | 77% | $120,000 |
| Random Forest | 85% | $100,000 |

**Result**: Random Forest was the best!

## Key Findings
- House size is the most important factor (not color, not neighborhood)
- Newer houses are not always more expensive
- The model can predict prices with ±$100,000 accuracy

## How to Use This Project
1. Download the dataset
2. Run the Jupyter notebook
3. See the predictions and charts
4. Modify the features to try different predictions

## What I Learned
- How to clean messy data
- Why machine learning needs good data
- How to compare different models
- Why we test on unseen data

## Future Improvements
- Add location data (latitude, longitude)
- Collect more recent house data
- Try more advanced models (XGBoost)
- Add price range predictions (not just single number)
