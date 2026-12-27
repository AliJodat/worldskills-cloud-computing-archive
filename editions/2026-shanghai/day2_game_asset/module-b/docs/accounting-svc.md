# Accounting Service

## Configuration

Environment Variables:
  SQS_QUEUE_URL      - SQS queue URL to consume trade events (required)
  DYNAMODB_TABLE     - DynamoDB table for journal entries (required)
  APP_PORT           - Listen port, default 8080
  AWS_REGION         - AWS region (required)
  LOG_FORMAT         - Log output format: "json" (default) or "text"

## DynamoDB Table Schema

Table: as specified by DYNAMODB_TABLE
  - PK: entry_id (S)
  - SK: trade_id (S)
  - GSI: trade-index (PK: trade_id, SK: entry_date)
  - GSI: portfolio-index (PK: portfolio_id, SK: entry_date)
  - Attributes: portfolio_id, entry_type, debit_account, credit_account,
                amount, currency, entry_date, description

## Endpoints
  GET  /health                             - Health check
  GET  /api/accounting/entries?trade_id=   - Get entries for trade
  GET  /api/accounting/entries?portfolio_id= - Get entries for portfolio
  GET  /api/accounting/trial-balance/:portfolio_id - Trial balance

## Behavior
  - Long-polls SQS queue for messages
  - Filters by Message Attribute: EventType = "TradeExecuted"
  - Messages WITHOUT this attribute are IGNORED (logs WARNING)
  - On valid message: creates double-entry journal entries:
    BUY:  Debit "Securities" / Credit "Cash"
    SELL: Debit "Cash" / Credit "Securities"
  - Logs JSON to stdout only (requires Fluent Bit sidecar for CloudWatch)
  - Graceful shutdown: 5s on SIGTERM
