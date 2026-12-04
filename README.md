# AI-Final-Project

# White Wine Quality Classification (PyCaret 4.0)

## Video Presentation
Watch the 5-minute walkthrough here: https://youtu.be/DgLYTlhcgmQ

## Abstract
Wine quality certification is an important process used by winemakers and distributors to evaluate product value and maintain consistent standards. Assessing wine quality is a complicated task that traditionally relies on human sensory experts, making it subjective, time-consuming, and dependent on multiple interacting chemical factors. This project applies several machine learning classification algorithms using PyCaret 4.0 to predict white wine quality ratings. These methods are implemented on the UCI White Wine Quality dataset, which consists of 4,898 wine samples and 11 physicochemical attributes. Results show that tree-based ensemble methods consistently outperform linear and distance-based models in predicting wine quality, with Random Forest achieving the highest 3-fold cross-validation accuracy of 63.33% (AUC: 0.8119, Weighted F1: 0.6151) and 67.28% accuracy (Weighted F1: 0.6618, AUC: 0.8501) on the unseen holdout test set. Furthermore, Random Forest handles non-linear chemical interactions effectively across imbalanced quality classes without requiring manual feature engineering.
