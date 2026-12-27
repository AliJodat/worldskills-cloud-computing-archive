# Market Data Dashboard

## Overview

Apex Capital's analysis team requires a web-based market data dashboard that displays daily stock quotes. Your task is to deploy a serverless web application that serves this data.

## Contents

- `index.html` — Pre-built frontend dashboard (do not modify)
- `daily-quotes.csv` — Stock market data 

## Requirements

### 1. Data Import

Import `daily-quotes.csv` into a DynamoDB table. You may use any method (Lambda, script, AWS CLI, SDK, etc.).

DynamoDB Table Schema:
- Partition Key: `symbol` (String)
- Attributes: `date`, `open`, `high`, `low`, `close`, `volume`

### 2. API Backend

Create an API Gateway (REST) with a Lambda function that:
- Exposes: `GET /api/market/quotes/{symbol}`
- Returns the quote data for the requested symbol from DynamoDB

Expected Response (200 OK):
```json
{
  "symbol": "AAPL",
  "date": "2026-07-24",
  "open": 507.13,
  "high": 511.68,
  "low": 495.2,
  "close": 507.34,
  "volume": 91325067
}
```

If symbol not found, return 404.

### 3. Frontend Deployment

- Upload `index.html` to an S3 bucket configured for static website hosting
- Create a CloudFront distribution with two origins:
  - Default origin: S3 bucket (serves index.html)
  - `/api/*` behavior: API Gateway origin (routes API calls)
- The frontend calls `/api/market/quotes/{symbol}` using relative paths, so both static content and API must be served from the same CloudFront domain

### 4. Routing

Since the frontend and API are served from the same CloudFront distribution, no CORS configuration is needed. Configure CloudFront behaviors to route `/api/*` requests to your API Gateway origin.

## Scoring

The scoring system will periodically:
1. Access your CloudFront URL (must return 200)
2. Query your API with random symbols from the CSV
3. Verify the returned data matches the CSV values

Points are awarded continuously as long as your API is accessible and returns correct data.

## Architecture

```
CloudFront
├── Default (/*) → S3 (index.html)
└── /api/*       → API Gateway → Lambda → DynamoDB
```

