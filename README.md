# What Drives the Price of a Used Car?

This project analyzes a used car dataset to identify which vehicle attributes are most contributive to price. The goal is to assist a used car dealership to make better inventory and pricing decisions.

## Notebook

[View the Jupyter Notebook](./used_car_price_analysis.ipynb)

## Project Files

- `data/vehicles.csv` — used car dataset
- `images/` — saved project visualizations
- `used_car_price_analysis.ipynb` — full analysis notebook

## Summary of Findings

The best model was Ridge Regression with GridSearchCV, with a test RMSE. The strongest price-driving attributes were manufacturer, fuel type, cylinders, odometer, vehicle type, title status, condition, and car age (in that order). 

## Recommendation

With this report, I recommend the dealership prioritize vehicles with lower mileage, newer age, clean title status, and manufacturers or vehicle types that are associated with stronger resale values. Keep in mind that the fuel type matters.