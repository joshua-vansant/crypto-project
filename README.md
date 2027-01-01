# Cryptocurrency Data Analysis

A Flask web app that pulls cryptocurrency market data from the CoinGecko API, stores it in PostgreSQL, and turns it into interactive Plotly charts for Bitcoin, Ethereum, and Tether.

**Live demo:** [crypto-project-s986.onrender.com](https://crypto-project-s986.onrender.com/)
*(Hosted on Render's free tier, so the first load can take 30 to 60 seconds while the server wakes up. Data is refreshed manually rather than on a schedule.)*

## What it does

- **Candlestick charts** of daily open, high, low, and close prices, built by resampling raw price points with pandas
- **Line charts** comparing Bitcoin and Ethereum price trends over time
- **Rolling volatility** based on daily returns over a 30-day window, to compare how much each coin's price swings
- **Market-cap sunburst** showing how the top 10 coins split the market, grouped into the top 3 and everything else

## How it works

1. **Extract:** `data_manager.py` calls the CoinGecko API for 30 days of price history per coin, plus current market caps for the top 10 coins.
2. **Load:** The data is written to PostgreSQL through SQLAlchemy models (one table per coin, plus a sunburst table). Each run replaces the previous load.
3. **Transform:** `app/data_processing.py` reads from the database into pandas, combines the coins, resamples to daily OHLC, normalizes prices, and calculates rolling volatility.
4. **Visualize:** Flask routes in `app/routes.py` build Plotly figures and render them in Bootstrap templates.

```
CoinGecko API -> data_manager.py -> PostgreSQL -> pandas transforms -> Plotly charts -> Flask pages
```

## Tech stack

| Area | Tools |
|---|---|
| Backend | Python, Flask |
| Database | PostgreSQL, SQLAlchemy |
| Data processing | pandas, NumPy |
| Visualization | Plotly |
| Frontend | HTML, Bootstrap |
| Deployment | Render, Gunicorn |

## Run it locally

1. Clone the repo and create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate   # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
2. Create a `.env` file with a PostgreSQL connection string:
   ```
   DATABASE_URL=postgresql://user:password@localhost:5432/crypto
   ```
3. Load the data, then start the app:
   ```bash
   python data_manager.py
   python run.py
   ```
4. Open http://localhost:5000

## Project structure

```
app/
  __init__.py          Flask app factory
  database.py          SQLAlchemy models and engine
  data_processing.py   pandas transforms (resampling, normalization, volatility)
  routes.py            Pages and Plotly figure building
  templates/           Chart pages
data_manager.py        Pulls data from CoinGecko and loads PostgreSQL
run.py                 App entry point
```

## Contact

Joshua Van Sant · [LinkedIn](https://www.linkedin.com/in/joshua-vansant/) · joshua.vansant@outlook.com
