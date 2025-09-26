# 🍷 Wine Yield & Quality Prediction

Machine Learning–based prediction of **wine yield** and **wine quality** using multiple regression algorithms and a Streamlit interface.

---

## 📑 Abstract
Quality evaluation and yield prediction play critical roles in the wine industry’s increasing adoption of technology to boost sales and productivity.  
This project explores and compares the efficacy of various regression algorithms in predicting wine yield and assessing wine quality.  
By leveraging real-time analytical data from **Grover Zampa Vineyards**, the goal is to provide vine growers with an early-stage tool to save time and improve the quality of the final product.

Key findings include:
- **Gradient Boosting Regressor** achieved an MSE of **1.69**, an R² of **0.75**, and an MAE of **0.97**.
- **Random Forest Regressor** achieved an MSE of **1.94**, an R² of **0.71**, and an MAE of **1.11**.

These results highlight the potential of **ensemble learning techniques** in accurately predicting yield and assessing wine quality, ultimately enhancing product quality and market competitiveness.

---

## ⚡ Features
- Implementation of **11 multiple regression algorithms** for comparison.
- **Streamlit web app** for easy user interaction and predictions.
- Reproducible workflow for training and evaluating ML models.

---
| Model                                          | MSE  | R²   | MAE  |
| ---------------------------------------------- | ---- | ---- | ---- |
| Gradient Boosting Regressor                    | 1.69 | 0.75 | 0.97 |
| Random Forest Regressor                        | 1.94 | 0.71 | 1.11 |
| *(Full comparison available in the notebook.)* |      |      |      |

🙌 Acknowledgments

Grover Zampa Vineyards for providing real-time analytical data.
Python libraries: scikit-learn, pandas, numpy, streamlit, and more.

💡 Future Work

Incorporate additional vineyard features such as climate and soil data.
Deploy the Streamlit app to a cloud platform for public access.
