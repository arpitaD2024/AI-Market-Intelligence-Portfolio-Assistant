# Financial Market Analysis System

A web application for analysing stocks and commodities using financial news sentiment, historical market data, technical indicators, and AI-generated recommendations. It also includes portfolio tracking, user accounts, and scheduled analysis.

## Features

- Financial news sentiment analysis using FinBERT
- Historical price analysis with technical indicators
- Gemini-based analysis and BUY/SELL/HOLD recommendations
- Portfolio tracking, holdings, transactions, and P&L
- Risk assessment, stop-loss, target-price, and position-size suggestions
- Scheduled analysis with email notifications
- Web dashboard and command-line analysis

## Architecture

### Application overview

```mermaid
flowchart TD
    U[User] --> WEB[Flask Web App]
    WEB --> AUTH[Authentication and Portfolio]
    WEB --> PIPE[Analysis Pipeline]

    PIPE --> NEWS[News Sources]
    NEWS --> SENT[FinBERT Sentiment]
    PIPE --> MARKET[Market Data]
    MARKET --> TECH[Technical Analysis]

    SENT --> AI[Gemini Analysis]
    TECH --> AI
    AUTH --> AI

    AI --> RESULT[Recommendations and Risk Details]
    RESULT --> WEB

    WEB --> DB[(Database)]
    SCHED[Scheduler] --> PIPE
    RESULT --> EMAIL[Email Notifications]
```

### Analysis flow

```mermaid
sequenceDiagram
    participant User
    participant App as Flask App
    participant Pipeline as Analysis Pipeline
    participant News as News Sources
    participant Market as Market Data
    participant FinBERT
    participant Gemini
    participant Portfolio

    User->>App: Request asset analysis
    App->>Pipeline: Start analysis
    Pipeline->>News: Fetch relevant articles
    News-->>Pipeline: Articles
    Pipeline->>FinBERT: Analyse article sentiment
    FinBERT-->>Pipeline: Sentiment results
    Pipeline->>Market: Fetch historical prices
    Market-->>Pipeline: Price data
    Pipeline->>Pipeline: Calculate indicators
    Pipeline->>Portfolio: Retrieve holdings and context
    Portfolio-->>Pipeline: Portfolio data
    Pipeline->>Gemini: Send analysis inputs
    Gemini-->>Pipeline: Recommendation and risk details
    Pipeline-->>App: Analysis result
    App-->>User: Display result
```

## Technology Stack

| Component | Technology |
|---|---|
| Backend | Python, Flask |
| Frontend | Bootstrap, JavaScript |
| Database | SQLite (development), PostgreSQL (configured for production) |
| ORM | SQLAlchemy |
| Authentication | Flask-Login, bcrypt |
| CSRF protection | Flask-WTF |
| Sentiment analysis | FinBERT |
| AI analysis | Google Gemini |
| Market data | Yahoo Finance and configured data sources |

## News Sources

The application collects financial news through RSS feeds.

**Global:** MarketWatch, CNBC, Financial Times

**India:** Economic Times, Business Standard, Moneycontrol, Livemint, Financial Express

News is filtered for relevance before sentiment analysis.

## Supported Assets

- **Commodities:** Gold, silver, platinum, palladium, crude oil, natural gas, copper, aluminum, zinc, wheat, corn, soybeans, coffee, sugar, and cotton
- **Stocks:** A list of 59 supported stocks, including Apple, Microsoft, Google, Amazon, and Tesla

## Installation

### Requirements

- Python 3.8+
- pip
- Internet connection for market and news data

### Setup

1. Clone the repository and enter the project folder:

   ```bash
   git clone <repository-url>
   cd <repository-folder>
   ```

2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Create your environment file using the example:

   ```bash
   cp .env.example .env
   ```

4. Configure the required environment variables in `.env`.

5. Initialize the database:

   ```bash
   python setup_database.py
   ```

6. Start the application:

   ```bash
   python web_app.py
   ```

7. Open `http://localhost:5000` in your browser and register or log in.

## Configuration

Example environment variables:

```env
GEMINI_API_KEY=your_gemini_api_key

SMTP_SERVER=smtp.gmail.com
SMTP_PORT=587
EMAIL_ADDRESS=your_email@gmail.com
EMAIL_PASSWORD=your_email_app_password
BROKER_EMAIL=broker@example.com

ALPHA_VANTAGE_API_KEY=your_alpha_vantage_key
NEWSAPI_KEY=your_newsapi_key

SECRET_KEY=your_secret_key
DATABASE_URL=sqlite:///instance/financial_analyzer.db
```

Only configure the services you use. Do not commit your actual `.env` file or API credentials.

## Usage

### Web application

1. Register or log in.
2. Create a portfolio.
3. Add holdings and transactions.
4. Analyse individual assets or multiple assets.
5. Review recommendations and risk information.
6. Configure scheduled analysis if needed.

### Command line

Analyse one commodity:

```bash
python main.py --commodity gold --timeframe 30 --email
```

Analyse several commodities:

```bash
python main.py --commodities gold silver crude_oil --timeframe 14 --summary-email
```

List available commodities:

```bash
python main.py --list-commodities
```

## Recommendations

The analysis can provide:

- BUY, SELL, or HOLD suggestions
- Confidence levels
- Suggested position sizes
- Risk assessment
- Stop-loss suggestions
- Target prices
- Portfolio rebalancing suggestions

Recommendations are generated from news sentiment, market data, technical indicators, and portfolio information.

## Portfolio Features

- Multiple portfolios
- Holdings and transaction history
- Price updates and P&L calculations
- Cost basis tracking
- Asset allocation and diversification information
- Performance metrics

## Email-Based Broker Communication

The current implementation prepares trade-related emails for broker communication. It does not directly place trades through a brokerage API.

Broker API integrations such as ICICI Direct, Zerodha, or Interactive Brokers would require additional implementation and credentials.

## API Endpoints

### Authentication

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/register` | Register an account |
| POST | `/login` | Log in |
| POST | `/logout` | Log out |
| GET | `/api/user/profile` | Retrieve user profile |

### Portfolios

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/portfolios` | List portfolios |
| POST | `/api/portfolios` | Create a portfolio |
| PUT | `/api/portfolios/<id>` | Update a portfolio |
| DELETE | `/api/portfolios/<id>` | Delete a portfolio |
| GET | `/api/portfolios/<id>/holdings` | List holdings |
| POST | `/api/portfolios/<id>/holdings` | Add a holding |
| DELETE | `/api/portfolios/<id>/holdings/<symbol>` | Remove a holding |

### Analysis and Prices

| Method | Endpoint | Purpose |
|---|---|---|
| POST | `/api/analyze` | Analyse one asset |
| POST | `/api/analyze-multiple` | Analyse multiple assets |
| GET | `/api/assets` | List supported assets |
| GET | `/api/prices/<symbol>` | Retrieve a price |
| POST | `/api/prices/batch` | Retrieve multiple prices |

### Scheduling

| Method | Endpoint | Purpose |
|---|---|---|
| GET | `/api/schedules` | List schedules |
| POST | `/api/schedules` | Create a schedule |
| PUT | `/api/schedules/<id>` | Update a schedule |
| DELETE | `/api/schedules/<id>` | Delete a schedule |
| POST | `/api/schedules/<id>/run` | Run a schedule |

## Security

- Password hashing with bcrypt
- CSRF protection
- Session handling
- Input validation
- API request validation and rate limiting

Review the configuration and security requirements before deploying the application.

## Limitations

- Analysis depends on the availability and quality of news and market-data sources.
- AI-generated analysis may be inaccurate or incomplete.
- Recommendations are not guaranteed to predict market outcomes.
- The application currently prepares broker emails rather than executing trades.
- Deployment-specific database, credentials, and security configuration are required.
