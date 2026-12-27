# Apex Capital - Platform Architecture

## System Overview

The investment management platform consists of 5 microservices:

  reporting-gw      → API gateway, rate limiting, routing
  trading-engine    → Trade execution, order management
  portfolio-svc     → Position management, portfolio valuation
  accounting-svc    → Journal entries, double-entry bookkeeping
  risk-svc          → Pre-trade risk checks, compliance

## Service Communication

  Client → ALB → reporting-gw → trading-engine → risk-svc (sync, pre-trade check)
                                       ↓
                                 portfolio-svc (sync, update positions)
                                       ↓
                                 SQS → accounting-svc (async, bookkeeping)

  portfolio-svc → DynamoDB Stream → EventBridge → SNS (concentration alerts)

## Data Stores

  reporting-gw      : ElastiCache Redis (rate limiting, session)
  trading-engine    : RDS PostgreSQL (trades, allocations)
  portfolio-svc     : DynamoDB (positions) + Redis (cache)
  accounting-svc    : DynamoDB (journal entries)
  risk-svc          : DynamoDB (check history)

## Network

  All services run in private subnets (ECS Fargate).
  Only the ALB is in public subnets.
  Service-to-service communication via ECS Service Connect.
  External compliance gateway accessed via VPC Endpoint (execute-api).
