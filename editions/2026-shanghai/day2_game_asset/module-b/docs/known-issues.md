# Known Issues

## TRADE-001: Connection Pool Exhaustion Under Concurrent Load

Severity: HIGH
Affected: trading-engine v1
Symptom: Service panics with "too many open connections" when concurrent
         trade submissions exceed 10. Task crashes and restarts repeatedly.

Root Cause: Default DB connection pool size is 5, no backpressure mechanism.

Fix: Set environment variable ENABLE_CONNECTION_POOL=true
     Enables connection pool with size 50 and request queuing.
     Without this flag, uses one-connection-per-request model.

Status: Fixed in trading-engine-v2. For v1, use the environment variable.

## ACCT-001: Message Attribute Filtering

Severity: MEDIUM
Affected: accounting-svc
Symptom: accounting-svc logs WARNING:
         "No matching EventType attribute, skipping message"

Root Cause: accounting-svc filters by SQS Message Attribute.
            trading-engine sends this attribute ONLY when SQS Queue Policy
            allows SendMessage with condition aws:sourceArn matching
            the trading-engine Task Role ARN.

            If Queue Policy missing: trading-engine sends messages
            WITHOUT attributes (backward compatibility fallback).

Fix: Configure SQS Queue Policy with correct sourceArn condition.

Status: By design. Ensure Queue Policy is correctly configured.

## RISK-001: Port Mismatch in Documentation

Severity: LOW
Affected: risk-svc
Symptom: Connection refused on port 8080

Root Cause: Binary listens on 8443 (TLS). Documentation not updated.

Fix: Use port 8443 for Service Connect and health checks.
     Self-signed cert for internal TLS.

Status: Will be fixed in next release. Use 8443 for now.

## PORT-001: Redis TLS Port Offset

Severity: LOW
Affected: portfolio-svc
Symptom: Redis connection timeout when TLS enabled

Root Cause: When REDIS_TLS=true, service connects to configured port + 1.
            Default 6379 becomes 6380.

Fix: Set REDIS_TLS=true, ensure security group allows port 6380.

Status: By design (Go Redis client behavior with TLS).
