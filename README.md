# Customer Churn Prediction in Telecom Industry

A machine learning project that predicts whether a telecom customer will churn (leave the service). It includes a Jupyter notebook for exploration and model building, and a Django web app for visualizing the data and predicting churn on uploaded customer files.

## Features

- Data exploration and visualization of customer data
- Random Forest classifier trained on customer attributes (contract, tenure, charges, services, etc.)
- Web interface to upload a CSV of customers and get churn predictions

## Project Structure

```
Churn/          Django project settings and URLs
ChurnApp/       Django app (views, templates, static files)
Dataset/        Customer_Data.csv (training data), testData.csv (sample for prediction)
ChurnPrediction.ipynb   Notebook with analysis and model building
ChurnPrediction.html    HTML export of the notebook
manage.py
requirements.txt
```

## Setup

Python 3.7 is recommended (the pinned package versions target it).

```bash
python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate
pip install -r requirements.txt
```

## Run the web app

```bash
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000/ in your browser. On the Predict page, upload `Dataset/testData.csv` to try it.

Optional environment variables: `DJANGO_SECRET_KEY`, `DJANGO_DEBUG` (`True`/`False`).

## Run the notebook

```bash
jupyter notebook
```

Then open `ChurnPrediction.ipynb`.
