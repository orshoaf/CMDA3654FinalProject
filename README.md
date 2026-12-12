# Data-Driven Production Recommendation System

## Introduction 

Manufacturing companies must balance product demand with available inventory and resources when making production decisions. Overproduction can lead to excess inventory and higher storage costs, while underproduction can cause shortages and unmet customer demand. These decisions become more complex when finished goods share raw materials and sub-assemblies across multi-level Bills of Materials (BOMs). As a result, producing one item may limit the availability of materials needed to produce another. Although historical sales and demand forecasts help us understand which products are likely to experience higher demand, these factors alone are not sufficient to determine production priorities. A product with high forecasted demand may already have sufficient inventory, while a product with lower demand may face an upcoming shortage. Additionally, identifying which products need to be manufactured does not necessarily indicate whether production is feasible given existing material constraints. The objective of this project is to develop a data-driven production recommendation system that identifies which finished goods should be prioritized for production and recommends feasible build quantities. Using historical sales, existing demand forecasts, inventory levels, production orders, and BOM data, we compare a rule-based scoring approach with a Random Forest model to determine production priorities. These priorities are then incorporated into an inventory-constrained optimization model that accounts for material availability and competing production requirements. The resulting system provides a prioritized list of finished goods, recommended production quantities, and insights into component bottlenecks. By combining predictive analytics with optimization, this project aims to support more informed production decisions that consider both product demand and manufacturing feasibility.

## Code and Implementation

The complete implementation of our production recommendation system and exploratory data analysis is provided through Google Colab.

Both notebooks can be opened and executed using Google Colab.

### Exploratory Data Analysis

The exploratory data analysis notebook contains the preliminary data exploration and analysis used to understand the datasets.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/orshoaf/CMDA3654FinalProject/blob/main/ExploratoryDataAnalysis.ipynb)

### Production Recommendation System

The production recommendation model compares a rule-based scoring approach with a Random Forest model and incorporates an inventory-constrained optimization model to generate production recommendations.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/orshoaf/CMDA3654FinalProject/blob/main/ProductionRecommendationCode.ipynb)

### Instructions to Run

1. Click the appropriate Google Colab button to open a notebook.
2. Connect to a Google Colab runtime.
3. Run the initial setup cells to clone the GitHub repository and install the required dependencies.
4. Execute the notebook cells sequentially using Runtime → Run all.

All required datasets are included in the `Project Data` folder of the GitHub repository.

**Source Code and Data:** [GitHub Repository](https://github.com/orshoaf/CMDA3654FinalProject)
