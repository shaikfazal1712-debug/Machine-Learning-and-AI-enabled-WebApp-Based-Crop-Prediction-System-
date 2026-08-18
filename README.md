# CropWise — Smart Crop Recommendation

A Flask web app built on the crop recommendation model from
`Fazal_Code_Final.ipynb`. It offers two ways to get crop recommendations:

1. **Manual Input** — enter N, P, K, temperature, humidity, pH and rainfall
   directly; the trained Random Forest returns the top crops with confidence.
2. **AI Assistant** — type a location and season; OpenAI estimates the soil and
   climate conditions, which are then fed into the same model.

## Setup

```bash
# 1. Install dependencies
pip install -r requirements.txt

# 2. Configure environment
cp .env.example .env
#    then edit .env and set OPENAI_API_KEY (only needed for the AI section)

# 3. Run
python app.py
```

Open http://localhost:5000 in your browser.

## Notes

- The model artifacts (`crop_recommendation_model.pkl`, `scaler.pkl`,
  `label_encoder.pkl`) are loaded from the project root. They must be present.
- `OPENAI_MODEL` defaults to `gpt-5.4-mini`; change it in `.env` if you prefer
  another model.
- The AI estimates are approximations. The app clamps them to the ranges seen
  in the training data before prediction.
- The "Manual Input" section works without an OpenAI API key.
