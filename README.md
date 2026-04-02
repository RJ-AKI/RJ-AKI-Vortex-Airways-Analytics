# Vortex Airways — Business Analytics & Predictive Modelling

## Project Overview
Business analytics project for Vortex Airways tackling two real 
operational challenges:
1. **Flight Price Prediction** — predict ticket prices to support 
   dynamic pricing strategy
2. **Employee Resignation Analysis** — identify factors driving 
   workforce attrition

Both datasets were cleaned, explored, and modelled using Python 
in Google Colab.

## Datasets
**Flight Dataset** — 14,000+ records with 10 variables:
- Features: airline, source/destination city, departure/arrival time, 
  stops, class, duration, days left before departure
- Target variable: **Price**

**Employee Dataset** — 10,000 records with 20 variables:
- Features: department, age, salary, performance score, overtime hours, 
  satisfaction score, remote work frequency, promotions
- Target variable: **Resigned** (boolean)

## Tools & Methods
- **Python**: pandas, numpy, matplotlib, seaborn, statsmodels, sklearn
- **Google Colab**: full analysis environment
- **EDA**: distribution plots, correlation heatmaps, outlier detection,
  categorical value exploration
- **Data Cleaning**: duplicate handling, column engineering, 
  type formatting
- **Regression Models**: 
  - Linear Regression (flight price prediction) — R² ≈ 0.95
  - Logistic Regression (employee resignation prediction)

## Key Findings

### Flight Price Model
- **R² = 0.95** — model explains 95% of price variance, 
  strong predictive power
- **Ticket class** is the strongest price driver — business 
  class significantly more expensive than economy
- **Days left before departure** has a clear inverse relationship 
  with price — earlier bookings = lower prices
- **Number of stops and duration** have relatively small effects 
  on price, giving route planning flexibility
- Source and destination city have minimal impact — supports 
  transparent, route-agnostic pricing

### Employee Resignation Model
- **Class imbalance identified**: 90% non-resigned vs 10% resigned
- Only 5 significant predictors found: Engineering, Legal, 
  Marketing departments, Gender_Other, Job_Title_Specialist
- Model accuracy 90.8% but misleading — model predicts only 
  majority class (non-resigned)
- AUC = 0.51 — model lacks discriminative power, dataset 
  insufficient for robust prediction
- **Conclusion**: dataset lacks variables needed to reliably 
  predict resignation — recommended collecting richer HR data

## Managerial Recommendations
- Implement dynamic pricing based on booking window and ticket class
- Offer early-booking discounts and loyalty rewards to fill flights 
  in advance
- Segment marketing by class: affordability messaging for economy, 
  premium perks for business
- Collect richer employee data (exit interview reasons, manager 
  ratings) to build a reliable attrition model

## Files
- `Vortex_Airways_Analysis.pdf` — Full Python notebook with code, 
  outputs, and charts
- `Vortex_Airways_Report.docx` — Full written report with findings 
  and managerial implications

## Content
Group 6 — Term Project | Dokuz Eylul University |  Business Analytics Course (QMT 2005) | December 2024
```
