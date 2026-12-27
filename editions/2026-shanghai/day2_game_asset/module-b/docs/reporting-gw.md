# Reporting Gateway Service

## Configuration

Environment Variables:
  REDIS_ENDPOINT     - Redis cluster endpoint (required)
  REDIS_PORT         - Redis port, default 6379
  REDIS_TLS          - Enable TLS for Redis, default "false"
  APP_PORT           - Listen port, default 8080
  METRICS_PORT       - Prometheus metrics port, default 9090
  AWS_REGION         - AWS region (required)
  ROUTE_CONFIG_PATH  - SSM Parameter Store path for route config (required)
                       Example: /apex/gateway/routes

## Route Configuration (Parameter Store JSON)

{
  "routes": [
    {"path": "/api/trades", "service": "trading-engine.apex.local", "port": 8080},
    {"path": "/api/portfolio", "service": "portfolio-svc.apex.local", "port": 8080},
    {"path": "/api/accounting", "service": "accounting-svc.apex.local", "port": 8080},
    {"path": "/api/risk", "service": "risk-svc.apex.local", "port": 8443}
  ]
}

## Endpoints
  GET  /health              - Health check (returns 503 for first 15s)
  GET  /metrics             - Prometheus metrics (port 9090)
  *    /api/trades/*        - Proxied to trading-engine
  *    /api/portfolio/*     - Proxied to portfolio-svc
  *    /api/accounting/*    - Proxied to accounting-svc
  *    /api/risk/*          - Proxied to risk-svc

## Behavior
  - Rate limiting: 20 requests/min per source IP (uses Redis)
  - If Redis unavailable: rate limiting disabled, logs WARNING
  - Graceful shutdown: 10s drain on SIGTERM
  - Header X-Request-ID generated and propagated to downstream
  - Header X-Trace-Context propagated for distributed tracing
