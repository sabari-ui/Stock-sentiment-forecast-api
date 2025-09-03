# Stock-sentiment-forecast-api
A FastAPI-based project that provides real-time stock prices, market sentiment analysis from news, and short-term price forecasts.
Built with FastAPI, yfinance, HuggingFace Transformers, and Prophet, deployed on AWS Lambda + API Gateway, and tested using Postman.

**Features**
🔹 Stock Price Fetching → Get latest stock prices using Yahoo Finance API.
🔹 Sentiment Analysis → Analyze news headlines with FinBERT / HuggingFace for bullish, bearish, or neutral sentiment.
🔹 Forecasting → Generate short-term stock price forecasts using Prophet (time series model).
🔹 Unified API → Access /price, /sentiment, /forecast, or /combined endpoints.
🔹 Deployment Ready → Optimized for AWS Lambda + API Gateway.


**Quickstart**

1️⃣ Clone the repo
git clone https://github.com/your-username/stock-sentiment-forecast-api.git
cd stock-sentiment-forecast-api

2️⃣ Setup environment
python -m venv venv
source venv/bin/activate   # (Linux/Mac)
venv\Scripts\activate      # (Windows)
pip install -r requirements.txt

3️⃣ Run API locally
uvicorn main:app --reload

 API runs at: http://127.0.0.1:8000

**API Endpoints**
Endpoint	Description	Example
/	Health check	/
/price?ticker=AAPL	Get latest stock price	/price?ticker=AAPL
/sentiment?ticker=AAPL	Get sentiment score	/sentiment?ticker=AAPL
/forecast?ticker=AAPL	Get forecast	/forecast?ticker=AAPL
/combined?ticker=AAPL	Get price + sentiment + forecast	/combined?ticker=AAPL

**Testing with Postman**
Import the endpoints into Postman.
Test with different tickers (e.g., TSLA, AAPL, INFY).

**Deployment (Planned)**
AWS Lambda + API Gateway (serverless, free-tier friendly).
Future options: Firebase Functions, Dockerized deployment.

**Tech Stack**
Backend: FastAPI (Python)
Finance Data: yfinance
Sentiment Analysis: HuggingFace Transformers (FinBERT)
Forecasting: Prophet / ARIMA
Deployment: AWS Lambda + API Gateway
Testing: Postman, Pytest

**Author**
Sabari.G
Full-time AI-ML Engineer @ Viyona Fintech Pvt. Ltd.
Pursuing PGDM in Finance at Great Lakes Institute of Management.
Passionate about Finance | AI/ML | Cloud | Fitness | Travel.
