# RedBus Data Scraping and Filtering Dashboard

End-to-end data project: scrape bus listings from RedBus, store them in MySQL, and explore them in a Streamlit app.

## What it does
- **Scraping** (`datasraping.ipynb`): collects route, bus type, price, rating and seat availability
- **Storage**: loads the cleaned data into a MySQL `redbus` database
- **Dashboard** (`streamlit.py`): filter by route, bus type, price range, rating and seats available

## Stack
Python · Selenium / web scraping · Pandas · MySQL · Streamlit

## Run
```bash
pip install streamlit pandas mysql-connector-python
export DB_USER=... DB_PASSWORD=...   # see .env.example (PowerShell: $env:DB_USER="...")
streamlit run streamlit.py
```
