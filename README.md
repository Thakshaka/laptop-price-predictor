# laptop-price-predictor

## Steps
1. Identify the problem
2. Organize the dataset in a way that it can be feed to a machine learning model. Because there can be missing values, some columns might not correlate with the label (we can remove them), some columns might have to be transformed to a different format, and etc. Therefore, we need to analyze and preprocess the dataset.
3. Then we need to find the best machine learning algorithm with the best accuracy to solve the problem by training different models with different algorithms (linear regression, lasso regression, decision tree, random forest, etc.), tune the hyperparameters of the best model, and evaluate it.
4. Finally, we can build the web application.

## Commands

```bash
cd website
```
```bash
python -m venv env
```
```bash
.\env\Scripts\activate
```
```bash
pip install -r requirements.txt
```
```bash
python app.py
```
