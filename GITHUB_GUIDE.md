# 🚀 GitHub & Deployment Guide

Complete step-by-step instructions to publish this project and deploy the Streamlit app.

---

## 📁 Part 1 — Push to GitHub

### Step 1: Create the repository on GitHub

1. Go to [github.com/new](https://github.com/new)
2. **Repository name**: `salary-prediction-ml`
3. **Description**: `AI-powered salary predictor using XGBoost with 97.9% accuracy. Trained on 250k job records. Includes Streamlit web app.`
4. Set to **Public** (for portfolio visibility)
5. **Do NOT** check "Add README" — we have our own
6. Click **Create repository**

---

### Step 2: Initialize Git in your project folder

```bash
# Navigate to your project folder
cd salary_prediction_project

# Initialize git
git init

# Add all files
git add .

# First commit
git commit -m "feat: initial project setup with EDA, model training, and Streamlit app"
```

---

### Step 3: Connect to GitHub and push

```bash
# Replace YOUR_USERNAME with your GitHub username
git remote add origin https://github.com/YOUR_USERNAME/salary-prediction-ml.git

# Rename main branch
git branch -M main

# Push to GitHub
git push -u origin main
```

---

### Step 4: Good commit message examples

```bash
# After adding new features
git commit -m "feat: add XGBoost model with 97.9% R² score"

# After fixing bugs
git commit -m "fix: handle missing values in preprocessing pipeline"

# After updating docs
git commit -m "docs: add model performance table to README"

# After adding the Streamlit app
git commit -m "feat: add Streamlit web app with salary prediction UI"

# After adding visualizations
git commit -m "viz: add 7 EDA plots for salary analysis"
```

---

## 🌐 Part 2 — Deploy to Streamlit Community Cloud (Free)

### Step 1: Make sure your model is in the repo

The `models/salary_model.pkl` file must be committed to GitHub.

```bash
git add models/salary_model.pkl
git commit -m "feat: add trained XGBoost model"
git push
```

> **Note**: If the file is > 100MB, use [Git LFS](https://git-lfs.com/) or regenerate the model at startup.

---

### Step 2: Deploy on Streamlit Cloud

1. Visit [share.streamlit.io](https://share.streamlit.io)
2. Sign in with GitHub
3. Click **"New app"**
4. Select:
   - **Repository**: `YOUR_USERNAME/salary-prediction-ml`
   - **Branch**: `main`
   - **Main file path**: `app.py`
5. Click **Deploy!**

Your live URL will be:
```
https://YOUR_USERNAME-salary-prediction-ml-app-XXXX.streamlit.app
```

---

## 🏷️ Part 3 — GitHub Repository Metadata

### Recommended Repository Name
```
salary-prediction-ml
```

### Professional Description
```
AI-powered tech salary predictor using XGBoost (R²=0.979). Trained on 250,000 job records. Features Streamlit web app, full EDA pipeline, and sklearn preprocessing pipelines.
```

### GitHub Topics / Tags
```
machine-learning  salary-prediction  xgboost  streamlit  python
scikit-learn  data-science  eda  regression  portfolio-project
pandas  numpy  matplotlib  seaborn  end-to-end-ml
```

To add topics: Go to your repo → ⚙️ gear icon next to "About" → Add topics

---

## 📌 Part 4 — Portfolio Summary

Add this to your portfolio website or LinkedIn:

> **AI Salary Predictor** | Python · XGBoost · Streamlit
>
> Built an end-to-end ML pipeline trained on 250,000 job records to predict tech salaries with 97.9% accuracy (R²). Implemented 4 regression models (XGBoost, Linear Regression, Random Forest, Decision Tree), automated model selection, and deployed a live Streamlit web app. Features full EDA with 7 visualizations and sklearn Pipeline-based preprocessing.

---

## ✅ Post-Launch Checklist

- [ ] Star your own repository
- [ ] Add the live Streamlit URL to your GitHub repo description
- [ ] Share on LinkedIn with a demo screenshot
- [ ] Add the project link to your resume/CV
- [ ] Tag it: `#MachineLearning #Python #DataScience #OpenSource`
