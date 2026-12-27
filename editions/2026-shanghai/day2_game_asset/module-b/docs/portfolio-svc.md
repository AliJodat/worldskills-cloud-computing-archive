# Portfolio Service

## Configuration

Environment Variables:
  DYNAMODB_TABLE       - DynamoDB table name for positions (required)
  REDIS_ENDPOINT       - Redis endpoint for portfolio cache (required)
  REDIS_PORT           - Redis port, default 6379
  REDIS_TLS            - Enable TLS for Redis, default "false"
                         NOTE: When REDIS_TLS=true, actual port becomes `REDIS_PORT + 1` (e.g., 6379 -> 6380)
  EVENTBRIDGE_BUS      - EventBridge bus name for concentration alerts (required)
                         Example: apex-alerts
  CONCENTRATION_LIMIT  - Single asset concentration limit, default 0.30 (30%)
  APP_PORT             - Listen port, default 8080
  AWS_REGION           - AWS region (required)

## DynamoDB Table Schema

Table: as specified by DYNAMODB_TABLE
  - PK: portfolio_id (S)
  - SK: asset_symbol (S)
  - Attributes: asset_type, quantity, avg_cost, market_value,
                weight_pct, last_updated
  - Stream: NEW_AND_OLD_IMAGES (MUST be enabled)

## Endpoints
  GET  /health                              - Health check
  GET  /api/portfolio/:portfolio_id         - Get all positions
  GET  /api/portfolio/:portfolio_id/:symbol - Get single position
  PUT  /api/portfolio/positions             - Update position (called by trading-engine)
  GET  /api/portfolio/:portfolio_id/summary - Portfolio summary with total AUM

## Behavior
  - On startup: verifies DynamoDB table + Stream enabled (crashes if not)
  - Redis as read-through cache (TTL 30s) for position queries
  - Listens DynamoDB Stream internally:
    If any single asset weight_pct > CONCENTRATION_LIMIT:
      publishes ConcentrationAlert to EventBridge
  - IAM needs: dynamodb:GetRecords, GetShardIterator, DescribeStream, ListStreams
  - Graceful shutdown: 10s on SIGTERM

## EventBridge Event (ConcentrationAlert)
{
  "source": "apex.portfolio",
  "detail-type": "ConcentrationAlert",
  "detail": {
    "portfolio_id": "string",
    "asset_symbol": "AAPL",
    "weight_pct": 0.35,
    "limit": 0.30
  }
}
