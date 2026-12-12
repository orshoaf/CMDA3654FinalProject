# Data-Driven Production Recommendation System

## Introduction 

Manufacturing companies must balance product demand with available inventory and resources when making production decisions. Overproduction can lead to excess inventory and higher storage costs, while underproduction can cause shortages and unmet customer demand. These decisions become more complex when finished goods share raw materials and sub-assemblies across multi-level Bills of Materials (BOMs). As a result, producing one item may limit the availability of materials needed to produce another. Although historical sales and demand forecasts help us understand which products are likely to experience higher demand, these factors alone are not sufficient to determine production priorities. A product with high forecasted demand may already have sufficient inventory, while a product with lower demand may face an upcoming shortage. Additionally, identifying which products need to be manufactured does not necessarily indicate whether production is feasible given existing material constraints. The objective of this project is to develop a data-driven production recommendation system that identifies which finished goods should be prioritized for production and recommends feasible build quantities. Using historical sales, existing demand forecasts, inventory levels, production orders, and BOM data, we compare a rule-based scoring approach with a Random Forest model to determine production priorities. These priorities are then incorporated into an inventory-constrained optimization model that accounts for material availability and competing production requirements. The resulting system provides a prioritized list of finished goods, recommended production quantities, and insights into component bottlenecks. By combining predictive analytics with optimization, this project aims to support more informed production decisions that consider both product demand and manufacturing feasibility.

## Instructions to Run

1. Download the Production Recommendation Code
2. Download the data files included in the Repo
3. Run as a Jupyter Notebook
   
