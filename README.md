# Used Vehicle Price Analysis

Machine learning analysis of used vehicle listings to identify the key factors that influence resale prices and help dealers make better inventory and pricing decisions.

---

# Project Overview

Used vehicle pricing is influenced by multiple factors such as mileage, vehicle age, manufacturer, and condition.

This project analyzes a large dataset of used vehicle listings to determine which characteristics most strongly affect resale price.

The objective is to produce insights that help dealers:

- price vehicles more accurately  
- select inventory with stronger resale potential  
- evaluate trade-ins more effectively  
- understand depreciation patterns  

---

# Key Insights

The analysis identified several consistent patterns in used-vehicle pricing.

### Vehicles That Typically Sell for Higher Prices

Vehicles with the following characteristics tend to command higher resale prices:

- newer model years  
- lower mileage  
- well-known luxury manufacturers  
- specialty or performance models  

These vehicles typically retain value due to strong demand and brand reputation.

### Vehicles That Typically Sell for Lower Prices

Vehicles with the following characteristics tend to sell at lower prices:

- older vehicles  
- higher mileage  
- economy brands  

These vehicles depreciate more quickly and therefore command lower resale prices.

---

# Key Drivers of Price

Two factors show the strongest relationship with resale value.

## Mileage vs Price

Lower-mileage vehicles consistently sell for higher prices. As mileage increases, resale value generally declines.

![Used Vehicle Price vs Mileage](images/price_vs_odometer.png)

---

## Vehicle Age vs Price

Vehicle prices also decline as vehicles age due to depreciation.

![Average Used Vehicle Price by Vehicle Age](images/price_vs_age.png)

Understanding these patterns helps dealers estimate resale values and make more informed inventory decisions.

---

# Technical Approach

The project follows a typical machine learning workflow:

1. Data cleaning and preprocessing  
2. Feature engineering  
3. Model training and evaluation  
4. Interpretation of model results  
5. Translation of findings into business insights  

Several regression models were tested to predict vehicle prices using features such as:

- vehicle age  
- mileage (odometer)  
- manufacturer  
- condition  
- fuel type  

The best-performing model produced the most accurate price predictions.

---

# Repository Structure
