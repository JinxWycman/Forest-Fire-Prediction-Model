# 🔥 Forest Fire Prediction

A Flask web app that predicts the **probability of a forest fire** from three environmental readings: oxygen, temperature and humidity.

## Features

- Web form built with Materialize CSS
- **Logistic Regression** model returns the probability of fire
- Probability above 0.5 is reported as **"in danger"**, otherwise **"safe"**

## Dataset

`Forest_fire.csv` is a small sample dataset (about 40 rows) with columns `Area`, `Oxygen`, `Temperature`, `Humidity` and `Fire Occurrence` (0 or 1). It is meant for learning, not real-world forecasting.

## Tech stack

Python · Flask · scikit-learn · NumPy · pandas · Materialize CSS

## Project structure

```
Forest-Fire-Prediction-Website-master/
├── app.py               Flask app: form page and /predict route
├── forest_fire.py       trains the model and saves model.pkl
├── model.pkl            trained Logistic Regression model
├── Forest_fire.csv      training data
├── requirements.txt
├── app.yaml             Google App Engine config
├── templates/           forest_fire.html (main page)
└── static/              CSS and JavaScript (Materialize)
```

## Getting started

```bash
git clone https://github.com/JinxWycman/Forest-Fire-Prediction-Model.git
cd Forest-Fire-Prediction-Model/Forest-Fire-Prediction-Website-master

python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install flask numpy pandas scikit-learn

python forest_fire.py             # optional: retrain and overwrite model.pkl
python app.py
```

Open http://127.0.0.1:5000, enter whole numbers for oxygen, temperature and humidity, and click **Predict**.

> `requirements.txt` pins old Flask 1.1 packages and leaves out scikit-learn, NumPy and pandas. The install command above uses current versions instead. If loading `model.pkl` fails with your scikit-learn version, run `python forest_fire.py` to retrain it.

## Credits

Built on an open-source Forest Fire Prediction Website tutorial project, licensed under **GPL-3.0** (see [`LICENSE`](Forest-Fire-Prediction-Website-master/LICENSE)). The original instructions and video link are in the [project README](Forest-Fire-Prediction-Website-master/README.md).

## Author

[JinxWycman](https://github.com/JinxWycman)
