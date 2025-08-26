# 🏠 Bangalore House Price Prediction using Machine Learning & Flask

This is a web application that predicts the price of a house in Bangalore based on features like location, total square feet, number of bedrooms (BHK), and bathrooms. The app uses a trained machine learning model and is served using a Flask backend with a Bootstrap-powered frontend.

---

## 📁 Project Structure

```

BHP/
│
├── client/                      # (Optional: for frontend assets if extended)
│
├── model/                      # Model training and artifacts
│   ├── bangalore\_home\_price\_model.pickle
│   ├── columns.json
│   └── price\_predict\_notebook.ipynb
│
├── server/                     # Flask application
│   ├── artifacts/              # Saved model & columns for serving
│   │   ├── bangalore\_home\_price\_model.pickle
│   │   └── columns.json
│   ├── templates/
│   │   └── index.html          # Frontend form
│   ├── util.py                 # Model loading and prediction logic
│   └── server.py               # Flask routes and API
│
├── venv/                       # Virtual environment (not pushed to GitHub)
│
├── Bengaluru\_House\_Data.csv    # Original dataset used
├── price\_predict\_notebook.ipynb # Model training notebook
├── requirements.txt            # Python dependencies

````

---

## 🚀 Features

- Predicts house prices in different Bangalore locations
- Interactive form built with Bootstrap 5
- RESTful API for backend communication
- Lightweight and easy to run locally
- Model trained using scikit-learn

---

## 🔧 Installation

1. **Clone the Repository**
   ```bash
   git clone https://github.com/najibulazam/House-Price-Prediction-using-Machine-Learning
   cd bangalore-house-price-predictor
    ````

2. **Create Virtual Environment (Optional)**

   ```bash
   python -m venv venv
   source venv/bin/activate      # On Windows: . venv\Scripts\activate
   ```

3. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Run Flask App**

   ```bash
   cd server
   python server.py
   ```

5. Open your browser and go to:

   ```
   http://127.0.0.1:5000/
   ```

---

## 🧠 Model Information

* **Algorithm**: Linear Regression
* **Training Notebook**: `price_predict_notebook.ipynb`
* **Features Used**: `total_sqft`, `bath`, `bhk`, and one-hot encoded `location`

---

## 📦 API Endpoints

| Method | Endpoint              | Description                        |
| ------ | --------------------- | ---------------------------------- |
| GET    | `/get_location_names` | Returns all available locations    |
| POST   | `/predict_home_price` | Returns estimated price from input |

Example POST payload:

```json
{
  "total_sqft": 1000,
  "location": "Indira Nagar",
  "bhk": 2,
  "bath": 2
}
```

---

## 📌 Future Improvements

* Add model versioning and re-training pipeline
* Location search autocomplete
* Deploy to Render/Heroku
* Add user-friendly error handling and validations

---


## 🙌 Acknowledgements

* Dataset from Kaggle: [Bangalore House Price Data](https://www.kaggle.com/datasets/amitabhajoy/bengaluru-house-price-data)
* Developed using Python, Flask, scikit-learn, and Bootstrap

```

---

Let me know if you'd like a Bengali version or to auto-generate the `requirements.txt` for you.
```
