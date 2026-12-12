# Data-Driven Production Recommendation System

## Abstract

Manufacturing companies must consider customer demand, inventory levels, and material availability when deciding which products to manufacture. In this project, we developed a data-driven production recommendation system using historical sales, existing demand forecasts, inventory records, production orders, and bill of materials data. We compared a rule-based scoring approach with a Random Forest classifier to determine production priorities and used mixed-integer linear programming to recommend feasible build quantities. The Random Forest outperformed the rule-based baseline, achieving an average ROC-AUC of 0.874 and an average precision of 0.510. However, scarcity stress testing showed that better production rankings do not necessarily result in different build recommendations, particularly when material shortages are severe. The system also identifies component bottlenecks that limit production. Our results highlight the importance of considering both product demand and material availability when making production decisions.

## Results

### Sample Output of Top 10 Production Recommended Item

![Production Recommendation Output](ProductionRecExample.png)

### Sample Output of Bottleneck Items

![Bottleneck Items Output](BottleneckProductionExample.png)

## Try it out yourself!

### Code and Implementation

The complete implementation of our production recommendation system and exploratory data analysis is provided through Google Colab.

### Production Recommendation System

The production recommendation model compares a rule-based scoring approach with a Random Forest model and incorporates an inventory-constrained optimization model to generate production recommendations.

[![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/orshoaf/CMDA3654FinalProject/blob/main/ProductionRecommendationCode.ipynb)

#### Instructions to Run

1. Connect to a Google Colab runtime.
2. Run the initial setup cells to clone the GitHub repository and install the required dependencies.
3. Execute the notebook cells sequentially using Runtime → Run all.

All required datasets are included in the `Project Data` folder of the GitHub repository.

**Source Code and Data:** [GitHub Repository](https://github.com/orshoaf/CMDA3654FinalProject)

## Conclusion

Our goal was to develop a production recommendation system that identifies which finished goods to prioritize and how many units can be built using available materials. We combined historical sales, existing demand forecasts, inventory levels, production history, and BOM data to address both parts of this problem.

The Random Forest performed better than the rule-based baseline, achieving an average ROC-AUC of 0.874 and an average precision of 0.510. However, the scarcity stress tests showed that better rankings do not always result in different production plans. Under severe material shortages, the number of units that can be built is limited regardless of product priority.

The bottleneck analysis is another useful part of the system because it identifies which components prevent additional production. This could help the company make more informed production and purchasing decisions.

### Limitations

One of our main limitations was the amount of historical data available. Since we only had a current inventory snapshot, we could not include historical inventory risk in the baseline evaluation. We also evaluated the model across only three test months, which limits our ability to generalize the results. Historical versions of demand forecasts were unavailable, so we could not fully verify that all forecast information used during evaluation would have been available at the time of each prediction.

Another limitation is that the Random Forest predicts historical production decisions rather than optimal production decisions. The model may therefore learn existing planning behaviors that are not necessarily ideal.

The optimization model also does not explicitly account for labor availability, machine capacity, or production lead times. As a result, recommended quantities are based primarily on the modeled inventory and material constraints.

### Future Work

If we continued this project, we would connect the recommendation system to live company data instead of relying on static, redacted spreadsheets. This would allow recommendations to reflect changes in demand, inventory, and material availability as they occur.

Having access to more historical sales and production records, along with historical inventory and forecast snapshots, would also allow us to improve model training and conduct a more extensive evaluation.

Another area for improvement would be developing a prediction target that better reflects actual production needs rather than relying on historical scheduling decisions.

Finally, we could incorporate additional manufacturing constraints, such as labor availability, machine capacity, and component lead times, to make the production recommendations more realistic.

## Paper & Presentation

[View the Final Presentation](CMDA3654FinalPresentation.pdf)

[Read the Final Paper](CMDA3654FinalPaper.pdf)
