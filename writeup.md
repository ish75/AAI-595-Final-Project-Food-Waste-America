# Final Report Draft Scaffold

This file is a planning scaffold only.

Do not submit this as-is.
Your assignment says you are not allowed to use GenAI to write any portion of the report, so this file is meant to help you organize your own writing.

---

# Project Title

Replace with your final title.

Example prompt for yourself:
- What is the exact problem?
- What is the geographic scope?
- What is the modeling goal?

---

# 1. Introduction

Write 1-2 paragraphs in your own words covering:
- What problem you are studying
- Why it matters
- What data you used at a high level
- What modeling strategy you explored
- What your main takeaway was

Questions to answer:
- What is food loss, and why is it important in the U.S.?
- Why is predicting food loss difficult?
- What did your project try to do differently?

Notes from your project:
- You studied food loss in America using annual data.
- Targets included meat, vegetable, fruit, and dairy loss percentages.
- You started with broad macroeconomic variables, then moved to a time-series setup.
- Later, you added category-specific price features from BLS-based workbooks.
- A major conclusion was that persistence from prior years was the strongest signal.

---

# 2. Related Work

You need at least five scholarly references from journals or conferences in IEEE format.

For each source, take notes on:
- What problem they studied
- What data they used
- What methods they used
- What their main findings were
- How their work connects to your project

Suggested structure:
- Paragraph 1: prior work on food waste / food loss measurement
- Paragraph 2: prior work on agricultural or food-system forecasting
- Paragraph 3: prior work on time-series or ML approaches for economic/agricultural outcomes
- Paragraph 4: how your project differs

Reference checklist:
- [ ] At least 5 scholarly sources
- [ ] IEEE citation format
- [ ] Connected clearly to your own project

---

# 3. Your Solution

## 3.1 Description of the Dataset

Write this subsection in your own words.

Things to include:
- Data sources
- Time range
- Target variables
- Input features
- Why those data sources were chosen

Project-specific notes:
- Original merged dataset covered 1970-2019.
- Later modeling focused on 1980-2019 because of the category price files.
- Final modeling range became 1983-2019 after lag features were added.
- Targets:
  - Meat Loss %
  - Vegetable Loss %
  - Fruit Loss %
  - Dairy Loss %
- Original broad features included:
  - Unemployment rate
  - Food CPI
  - Precipitation
  - GDP per capita
  - Crude price
  - FAFH%
- Later feature set included category-specific annual price changes:
  - MeatPriceIndex YoY
  - DairyPriceIndex YoY
  - FruitPriceIndex YoY
  - VegetablePriceIndex YoY

Preprocessing notes to discuss:
- Converting monthly/raw datasets to annual features
- Merging all sources by year
- Creating lag features
- Creating rolling averages
- Creating year-over-year change features
- Dropping rows lost because of lag creation
- Scaling features before regression models

Figures you may want to reference:
- Feature distributions
- Correlation heatmaps
- Time-series plots of feature variables

## 3.2 Machine Learning Algorithms

Explain in your own words:
- Why you chose each model
- What role each model played
- Why regularized models made sense for a small dataset

Models used in your notebook:
- Linear Regression
- Ridge Regression
- Lasso Regression
- Elastic Net
- Decision Tree Regression
- Random Forest Regression
- XGBoost Regression
- Neural Network Regression

Important reasoning to mention:
- The dataset is very small, so simpler models are often more appropriate.
- Ridge, lasso, and elastic net help control overfitting.
- Tree-based models can capture nonlinear patterns.
- Neural networks were tested, but the dataset is probably too small for them to perform well.

## 3.3 Implementation Details

Describe your implementation choices:
- Python notebook workflow
- Data loading and merging
- Train/test split by year
- TimeSeriesSplit cross-validation
- Delta forecasting setup
- Reconstructing target levels from predicted year-over-year change

Important concrete details from your final notebook:
- Train years: 1983-2000
- Test years: 2001-2019
- Models predicted year-over-year change for each target
- Final predictions were reconstructed from lagged target values
- Baselines included lag-1 persistence and rolling 3-year averages

## 3.4 Novel Solution

Write clearly what was new about your approach.

Ideas from your project:
- Moving from same-year macro regression to time-series-aware forecasting
- Using lagged food-loss features as part of the model
- Building category-specific annual price composites from BLS item-level price data
- Comparing strong naive baselines against ML models instead of assuming ML would automatically outperform

Potential framing:
- The novelty is not inventing a new ML algorithm.
- The novelty is combining category-specific annual price features with lag-based time-series forecasting for food loss categories.

---

# 4. Results

Use both text and tables/figures.

Possible structure:
- First explain the baseline results
- Then explain the best trained-model results
- Then compare old and improved notebook behavior

Important results from your final notebook:

Lag-1 persistence baseline:
- Meat: R2 = 0.6022
- Vegetable: R2 = 0.4296
- Fruit: R2 = 0.8076
- Dairy: R2 = 0.5283

Best trained-model results in final notebook:
- Meat: Lasso / ElasticNet Delta, R2 = -6.6980
- Vegetable: Lasso / ElasticNet Delta, R2 = 0.4393
- Fruit: Ridge Delta, R2 = 0.7541
- Dairy: Lasso Delta, R2 = 0.6074

Interpretation notes:
- Vegetable and dairy improved most from category-specific price features.
- Fruit remained mostly dominated by persistence.
- Meat remained difficult.

Suggested table ideas:
- Table 1: dataset summary
- Table 2: baseline vs best trained model by target
- Table 3: model comparison across all targets

Suggested figures from the notebook:
- Time-series CV figure
- Ridge coefficient heatmap
- R2 bar charts with MAE labels
- Actual vs predicted plots for your best-performing models

Other metrics you may want to discuss:
- MAE
- RMSE
- Why R2 can be misleading when the target variance is very small

---

# 5. Discussion

This section should answer why the results looked the way they did.

Main discussion points from your project:
- The dataset is very small.
- The targets are highly persistent across time.
- For some targets, especially meat and dairy, year-to-year variation is tiny.
- That makes R2 harsh and unstable.
- The category-specific price features improved some targets because they were better matched to the food category.
- Regularized models often worked better because they handled the small-sample setting better.
- Neural networks underperformed because the problem is too small and smooth for that level of model complexity.

Key interpretation ideas:
- The project shows that persistence is the dominant signal.
- Category-specific prices help, but they do not completely replace the lag baseline.
- The strongest benefits were for vegetable and dairy loss.

---

# 6. Limitations and Future Work

Write honestly about limitations.

Limitations from your project:
- Very small annual dataset
- Only 18 training rows in the final 1983-2000 train split
- Some features are still broad proxies rather than direct causal drivers
- Meat appears especially hard to model because of extremely low variance
- Some BLS category price series have incomplete historical coverage
- Results depend heavily on persistence

Future work ideas:
- Add more direct meat-specific supply variables
- Add drought or climate stress indicators
- Add production/yield/inventory variables from USDA
- Add diesel or logistics cost measures
- Try residual modeling relative to the lag-1 baseline
- Use a target-specific modeling pipeline instead of one shared setup
- Explore quarterly or monthly data if a better target series can be found

---

# Figures To Consider

- Correlation heatmaps
- Time-series CV R2 plot
- Ridge coefficient heatmap
- R2 + MAE bar charts
- Actual vs predicted plots for the strongest models

---

# Tables To Consider

- Dataset/source summary
- Final feature summary
- Baseline vs best model comparison
- Full model comparison table

---

# Final Checklist

- [ ] Written fully in your own words
- [ ] Converted to IEEE template
- [ ] At least 6 pages excluding references
- [ ] At least 5 scholarly references
- [ ] All references formatted in IEEE style
- [ ] Results explained, not just shown
- [ ] Limitations and future work included
- [ ] PDF generated for submission
