
# ✈️ Flight Price Prediction – EDA & Feature Engineering

## 📌 Project Overview
This project focuses on **Exploratory Data Analysis (EDA)** and **Feature Engineering**
to understand the key factors influencing flight ticket prices and to prepare
a clean, model-ready dataset for predictive modeling.

---

## 🎯 Objective
- Analyze pricing patterns across airlines and routes
- Identify important features affecting ticket prices
- Engineer meaningful variables for machine learning models

---

## 📊 Dataset Description
The dataset contains flight booking details including:
- Airline
- Source and Destination
- Total Stops
- Journey Date
- Departure and Arrival Time
- Duration
- Ticket Price (Target Variable)

---

## 🔧 Data Cleaning & Preprocessing
- Removed irrelevant columns
- Converted date and time features into numerical components
- Standardized duration into hours and minutes
- Handled categorical variables
- Ensured data consistency

---

## 📈 Exploratory Data Analysis
- Airline-wise price comparison
- Effect of total stops on ticket pricing
- Duration vs price trends
- Time-based and seasonal pricing patterns

---

## 🧠 Feature Engineering
- Extracted journey day and month from date
- Converted duration into numerical features
- Encoded categorical variables
- Created a model-ready feature set

---

## 🔍 Key Insights
- Flights with more stops generally have higher prices
- Certain airlines consistently operate in premium price ranges
- Longer duration flights tend to be more expensive
- Travel timing significantly influences ticket pricing

---

## 🏢 Business Use Case
This analysis can be leveraged by:
- Airline aggregators for optimized recommendations
- Travel platforms for dynamic pricing strategies
- Customers to identify cost-effective travel options

---

## 🚀 Project Status & Next Steps
**Status:** EDA and Feature Engineering completed  
**Next Steps:**
- Train regression models for price prediction
- Perform feature importance analysis
- Deploy the solution using Flask or Streamlit

---

## 🛠️ Tools & Technologies
- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

---

## 📂 Repository Structure
```
flight-price-prediction/
│
├── flight_price_prediction.ipynb
├── README.md
└── data/
```
