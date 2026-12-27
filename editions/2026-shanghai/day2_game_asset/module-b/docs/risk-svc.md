# Risk & Compliance Service

## Configuration

Environment Variables:
  DYNAMODB_TABLE       - DynamoDB table name for risk rules and check history (required)
  KMS_KEY_ARN          - KMS key ARN for sensitive data encryption (required)
  COMPLIANCE_GW_URL    - External compliance check gateway URL (required)
                         Must be a Private API Gateway endpoint
  HOST_NAME            - Hostname for TLS certificate (default: risk-svc.apex.local)
  APP_PORT             - Listen port, default 8080
  AWS_REGION           - AWS region (required)

## DynamoDB Table Schema

Table: as specified by DYNAMODB_TABLE
  - PK: check_id (S)
  - SK: trade_id (S)
  - GSI: portfolio-index (PK: portfolio_id, SK: checked_at)
  - Attributes: portfolio_id, asset_symbol, check_type, result,
                rejection_reason, checked_at

## Endpoints
  GET  /health                       - Health check
  POST /api/risk/check               - Pre-trade risk check (synchronous)
  GET  /api/risk/history?portfolio_id= - Risk check history

## Pre-Trade Risk Check Request
  POST /api/risk/check
  {
    "trade_id": "uuid",
    "portfolio_id": "P-001",
    "asset_symbol": "AAPL",
    "side": "BUY",
    "quantity": 100,
    "price": 178.50,
    "currency": "USD"
  }

## Risk Check Response
  200 OK: {"approved": true, "check_id": "uuid"}
  200 OK: {"approved": false, "check_id": "uuid", "reason": "exceeds position limit"}

## Risk Rules (built-in)
  - Single trade value limit: $10,000,000
  - Single asset position limit: 40% of portfolio
  - Duplicate trade detection: same asset+side+quantity within 60 seconds
  - Blacklisted assets: checked against external compliance gateway

## Behavior
  - On startup: verifies KMS Decrypt permission (crashes if denied)
  - Calls external compliance gateway (Private API GW) for blacklist check
  - Stores all check results in DynamoDB
  - Graceful shutdown: 10s on SIGTERM

## External Compliance Gateway Contract

The risk-svc calls the compliance gateway for every trade that passes
the built-in rules. You must implement a Lambda behind a Private API
Gateway that exposes:

  POST {COMPLIANCE_GW_URL}/compliance-check

### Request (sent by risk-svc)
  {
    "asset_symbol": "AAPL",
    "side": "BUY",
    "portfolio_id": "P-001",
    "quantity": 100,
    "price": 178.50
  }

### Expected Response
  200 OK
  {
    "cleared": true,
    "risk_score": 0.001785
  }

  Or if blacklisted:
  {
    "cleared": false
  }

### Rules
  - Blacklisted assets (COIN, GME, AMC) must return cleared=false
  - For non-blacklisted assets: cleared=true and risk_score = (quantity * price) / 10,000,000
  - risk-svc validates the risk_score calculation (tolerance: 0.01)
