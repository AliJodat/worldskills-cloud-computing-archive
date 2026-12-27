# Trading Engine (v1)

## Configuration

Environment Variables:
  DB_HOST            - PostgreSQL host (required)
  DB_PORT            - PostgreSQL port, default 5432
  DB_NAME            - Database name (required)
  DB_USER            - PostgreSQL user (required)
  DB_PASSWORD        - PostgreSQL password (required)
  SQS_QUEUE_URL      - SQS queue URL for trade events (required)
  RISK_SERVICE       - Risk service address (required)
                       Example: http://risk-svc.apex.local:8080
  PORTFOLIO_SERVICE  - Portfolio service address (required)
                       Example: http://portfolio-svc.apex.local:8080
  APP_PORT           - Listen port, default 8080
  AWS_REGION         - AWS region (required)

## Database Schema

The service expects the following tables to exist. If tables are missing,
the service will crash on startup and log the required schema to stderr.

Table: trades
  - id              VARCHAR(64) PRIMARY KEY
  - portfolio_id    VARCHAR(64) NOT NULL
  - asset_symbol    VARCHAR(16) NOT NULL
  - asset_type      VARCHAR(16) NOT NULL
  - side            VARCHAR(4) NOT NULL
  - quantity        DECIMAL(18,4) NOT NULL
  - price           DECIMAL(18,6) NOT NULL
  - currency        VARCHAR(3) DEFAULT 'USD'
  - status          VARCHAR(32) DEFAULT 'pending'
  - executed_at     TIMESTAMP
  - created_at      TIMESTAMP DEFAULT NOW()
  - updated_at      TIMESTAMP DEFAULT NOW()

Table: trade_allocations
  - id              VARCHAR(64) PRIMARY KEY
  - trade_id        VARCHAR(64) REFERENCES trades(id)
  - fund_id         VARCHAR(64) NOT NULL
  - allocation_pct  DECIMAL(5,2) NOT NULL
  - allocated_qty   DECIMAL(18,4) NOT NULL

## Endpoints
  GET  /health                        - Health check (503 until DB connected)
  POST /api/trades/                   - Submit trade order
  GET  /api/trades/:id                - Get trade by ID
  GET  /api/trades/?portfolio_id=     - List trades by portfolio
  PUT  /internal/trades/:id/settled   - Internal callback (settlement confirmation)

## Trade Execution Flow
  1. Receive trade order
  2. Call risk-svc POST /api/risk/check (synchronous, must pass)
  3. If risk approved: execute trade, update status to 'executed'
  4. Call portfolio-svc PUT /api/portfolio/positions (update holdings)
  5. Send TradeExecuted event to SQS
  6. If risk rejected: set status to 'failed', return rejection reason

## Behavior
  - On startup: connects to RDS, verifies tables exist
  - If tables missing: logs required schema to stderr, exits code 1
  - If risk-svc /health unreachable: enters READ-ONLY mode
    (GET requests work, POST returns 503 "trading halted")
  - Graceful shutdown: 15s drain on SIGTERM

## SQS Message Format (TradeExecuted)
{
  "event_type": "TradeExecuted",
  "trade_id": "uuid",
  "portfolio_id": "string",
  "asset_symbol": "AAPL",
  "side": "BUY",
  "quantity": 100,
  "price": 178.50,
  "currency": "USD",
  "executed_at": "ISO8601"
}
