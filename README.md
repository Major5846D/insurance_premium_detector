# Insurance Premium Predictor

A machine learning API that predicts an insurance premium category (**Low**, **Medium** or **High**) from a few personal details. Built with FastAPI and scikit-learn, with a web page and a Docker image.

![Premium Predictor home page](images/hero.png)

## Features

- Random Forest classifier in a scikit-learn pipeline
- **Accuracy: 90%** on a held-out test set
- `/predict` endpoint with input validation using Pydantic
- Returns the category, confidence and class probabilities
- Web frontend (`frontend.html`, made with AI assistance) with prediction history and an English/Hindi toggle
- Dockerized

## Demo

![Prediction result](images/result.png)

## Data

The dataset is from Kaggle and is included in `training/` for reproducibility.

## Inputs

| Field | Type | Notes |
|---|---|---|
| `age` | integer | 1 to 119 |
| `weight` | number | kg |
| `height` | number | **metres** (for example 1.75) |
| `income_lpa` | number | annual income in lakhs |
| `smoker` | boolean | `true` or `false` |
| `city` | string | for example `Mumbai` |
| `occupation` | string | `retired`, `freelancer`, `student`, `government_job`, `business_owner`, `unemployed`, `private_job` |

The API derives `bmi`, `age_group`, `lifestyle_risk` and `city_tier` from these before predicting.

## Run with Docker

```bash
docker run -p 8000:8000 major5846d/insurance-premium-api
```

Then open http://127.0.0.1:8000 for the web page, or http://127.0.0.1:8000/docs for the API docs.

## Run locally

Use Python 3.11 or 3.12.

```powershell
git clone https://github.com/Major5846D/insurance_premium_detector.git
cd insurance_premium_detector
python -m venv myenv
.\myenv\Scripts\Activate.ps1
pip install -r requirements.txt
python -m uvicorn app:app --reload
```

On macOS or Linux, activate with `source myenv/bin/activate`.

Then open http://127.0.0.1:8000 to use the web page. Don't open frontend.html by double-clicking it, because it needs the running server to reach /predict.

## Example

Request to `POST /predict`:

```json
{
  "age": 30,
  "weight": 65.0,
  "height": 1.7,
  "income_lpa": 10.5,
  "smoker": false,
  "city": "Mumbai",
  "occupation": "private_job"
}
```

Response format (values are illustrative):

```json
{
  "predicted_category": "Low",
  "confidence": 0.91,
  "class_probabilities": { "High": 0.03, "Low": 0.91, "Medium": 0.06 }
}
```

## Project structure

```
app.py               FastAPI app
config/              city tier lists
model/               trained model and prediction code
schema/              input validation
training/            notebook and dataset
images/              README screenshots
frontend.html        web page
Dockerfile
requirements.txt
```

## Limitations

- This is a learning project. Its predictions are not real insurance quotes.
- The labels come from the training data, not from real insurer pricing.
- The model only knows the cities and occupations in its lists. Other values may be handled poorly.
- Confidence is the model's probability for a class, not a guarantee.
