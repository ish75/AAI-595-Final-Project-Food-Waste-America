# Changelog

## 2026-04-27

Today I spent time going through `595_Final_Project_Code.ipynb` and trying to figure out why the results were so weak. The main problem was that the original notebook was using really broad macroeconomic features and same-year relationships, which did not seem to explain the food loss targets very well. Most of the models were ending up with negative `R2` values, especially for meat and dairy.

After that, I created and kept improving `new_595_Final_Project_Code.ipynb` so it would work more like a time-series forecasting notebook instead of just a regular regression notebook. I added lag features, rolling features, baseline comparisons, and changed the setup so the models predict year-over-year change first and then reconstruct the final level. I also had to make a bunch of compatibility fixes so the old plotting cells would still run correctly.

One of the most important things I added was a better baseline section. I compared a lag-1 persistence baseline and a rolling 3-year baseline, which made it much clearer that the biggest signal in this dataset is just that each year looks a lot like the previous year. This was especially true for fruit and dairy.

Later on, I checked the new BLS price files: `meatCost.xlsx`, `dairyCost.xlsx`, `fruitCost.xlsx`, and `vegCost.xlsx`. These ended up being useful because they are much more specific than a general food CPI and they match the target categories better. Since they cover `1980-2019`, they also fit the time range I wanted to work with.

To make those price files easier to understand, I created `supplementary_apu_lookup.csv`. This file matches the `APU...` series IDs to actual item names wherever I could identify them from the BLS documentation. That way the data is a lot easier to read and filter.

I also made `selected_price_series.csv` to keep track of which price series I actually wanted to use. Then I built `annual_series_price_features.csv`, which turns the selected monthly BLS price data into annual series, and `annual_category_price_features.csv`, which creates category-level annual price features for meat, dairy, fruit, and vegetables.

After that, I merged `annual_category_price_features.csv` into `new_595_Final_Project_Code.ipynb`. In the updated version of the notebook, I replaced the broad `Food CPI` forecasting signal with category-specific annual price change features:

- `MeatPriceIndex YoY`
- `DairyPriceIndex YoY`
- `FruitPriceIndex YoY`
- `VegetablePriceIndex YoY`

Then I reran the notebook all the way through. The final trained model results were better in some areas, especially for vegetables and dairy. The best trained-model results in the final version were:

- Meat: `Lasso/ElasticNet Delta`, `R2 = -6.6980`
- Vegetable: `Lasso/ElasticNet Delta`, `R2 = 0.4393`
- Fruit: `Ridge Delta`, `R2 = 0.7541`
- Dairy: `Lasso Delta`, `R2 = 0.6074`

Even with those improvements, the lag-1 baseline was still really strong:

- Meat: `R2 = 0.6022`
- Vegetable: `R2 = 0.4296`
- Fruit: `R2 = 0.8076`
- Dairy: `R2 = 0.5283`

So overall, the main takeaway from today is that the project is still very persistence-driven, but adding category-specific price features definitely helped the analysis make more sense. The biggest improvements were for vegetable and dairy loss. Fruit was still mostly explained by persistence, and meat was still the hardest one to model because it barely changes from year to year and probably needs more direct meat-industry variables.
