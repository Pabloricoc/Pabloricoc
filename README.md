# Pablo Rico Cabello

**Final-year Computer Science student · Machine Learning Engineering · MLOps · FinTech**

I'm a final-year Computer Science student at the University of Castilla-La Mancha (UCLM), based in Madrid, Spain. I build machine learning systems end to end: temporal evaluation without leakage, models that hold up on unseen periods, and services that can be deployed and monitored.

### Featured projects

**[Elliptic ML Fraud Detection](https://github.com/Pabloricoc/elliptic-ml-fraud-detection)**: Bitcoin anti-money-laundering triage on the Elliptic transaction graph

- Asks *what the information is worth, and when it is available*. It compares confirmation-time scoring with end-of-step batch triage under separate feature contracts.
- Uses walk-forward validation on development steps and a **pre-registered, single-use test evaluation** with a holdout access ledger.
- On the held-out steps, mean AP per step rose from **0.117 to 0.446**, and the 50-per-step review queue found **98 known illicit transactions instead of 5** (15× random review).
- Serves both models through FastAPI and Docker, with SHAP explanations per queued transaction, Prometheus metrics, label-free drift monitoring and a measured load test.
- Documents negative results honestly: a regime change after step 43 and a drift detector that did not flag it.

**[Customer Churn Prediction](https://github.com/Pabloricoc/customer-churn-ml)**: end-to-end churn model with cross-validation, decision threshold optimisation, model interpretation and error analysis.

### Technical skills

- **Programming:** Python, SQL, Java, C
- **Machine learning:** scikit-learn, XGBoost, LightGBM, Optuna, SHAP, pandas, NumPy
- **Evaluation:** temporal and walk-forward validation, leakage control, imbalanced metrics (AP, precision@K), bootstrap intervals
- **MLOps and serving:** FastAPI, Docker, MLflow, Prometheus metrics, GitHub Actions CI
- **Data and tools:** Git, Linux, Power BI, AWS EC2, Spring Boot

### Interests

AI Engineering · Machine Learning Engineering · Financial crime detection · Risk analytics

📫 [LinkedIn](https://www.linkedin.com/in/pablo-rico-cabello/)
