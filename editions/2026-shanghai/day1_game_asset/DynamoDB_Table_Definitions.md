# game156 DynamoDB Table Definitions

> **Schema reference** — table keys, attribute types, indexes, streams, and nested Map/List shapes.**What each field value should be** (enums, rules, prescribed `findings`, examples) → `Case_Evaluation_Indicators.md` only.

---

## claims-table

> Purpose: Store AI analysis results for claim cases (written by the document-processing pipeline; read by the fraud pipeline)

**Primary Key:** `claim_id` (String)

| Field | Type | Description |
| --- | --- | --- |
| `claim_id` | String (S) | Partition key — Derive from the `raw/` object basename by stripping the extension (`ua62e54f70701b1e2bc2f.pdf` → `ua62e54f70701b1e2bc2f`). Same value in `claims-table` and `fraud_flags`. |
| `category` | String (S) | → `Case_Evaluation_Indicators.md` § `category` |
| `risk_level` | String (S) | → § `risk_level` |
| `claim_amount` | String (S) | Numeric string (USD), e.g. `"850"` — → § `claim_amount` |
| `summary` | String (S) | → § `summary` |
| `risk_indicators` | List (L) of String | → § `risk_indicators` |
| `claimant_id` | String (S) | Extract from document text (e.g. Full Name / Insured / Named Insured) — **not** a random ID. Same person → same string. Use `"unknown"` only when no name field exists. |
| `vehicle_id` | String (S) | **Auto claims only** — license plate, VIN, or vehicle model from text. **Omit** on non-auto claims (do not use `"n/a"`). |

**GSI Indexes:**

| Index Name | Partition Key | Sort Key | Purpose |
| --- | --- | --- | --- |
| `claimant-id-index` | `claimant_id` | — | Query historical claims by the same person |
| `vehicle-id-index` | `vehicle_id` | — | Sparse — non-auto items excluded |
| `category-amount-index` | `category` | `claim_amount` | Same-category amount queries |

**DynamoDB Stream:** Enabled — inserts/updates trigger the fraud automation path (stream adapter Lambda → AgentCore Harness).

**Data protection (claims system of record):**

- Encrypt at rest; prefer customer-managed KMS for this table and the claim object store.
- Point-in-time recovery (~35 days); enable deletion protection.

**Related — claim object store (S3** `raw/` **/** `processed/`**):**

- `raw/` — intake objects keep the full filename **with extension** (e.g. `raw/ua62e54f70701b1e2bc2f.pdf`).
- `processed/` — pipeline JSON output uses the **same stem +** `.json` (e.g. `processed/ua62e54f70701b1e2bc2f.json`); the JSON body’s `claim_id` field matches the stem (no extension).
- Versioning on intake bucket; ~90-day lifecycle on raw objects; durable failure destination for async processing failures.

### Examples

**Auto claim:**

```json
{
  "claim_id": "ua62e54f70701b1e2bc2f",
  "category": "auto",
  "risk_level": "critical",
  "claim_amount": "15000",
  "summary": "Auto collision claim with significant vehicle damage and disputed liability.",
  "risk_indicators": [
    "High claim amount relative to vehicle value",
    "Recent policy inception",
    "Multiple prior claims"
  ],
  "claimant_id": "John Smith",
  "vehicle_id": "ABC-1234"
}

```

**Non-auto claim (medical) — no **`vehicle_id`**:**

```json
{
  "claim_id": "u8b3f1a9c72de04b5e1a7",
  "category": "medical",
  "risk_level": "high",
  "claim_amount": "8500",
  "summary": "Medical expense claim for emergency surgery following a workplace accident.",
  "risk_indicators": [
    "Claim filed 90+ days after incident",
    "No witness statements"
  ],
  "claimant_id": "Jane Doe"
}

```

---

## fraud_flags

> Purpose: Store fraud detection results (stream adapter Lambda after Harness + specialist analysis). Encrypt at rest.

**Primary Key:** `claim_id` (String)

| Field | Type | Description |
| --- | --- | --- |
| `claim_id` | String (S) | Same key as matching `claims-table` row |
| `fraud_score` | Number (N) | Integer 0–100 — → § `fraud_score` |
| `fraud_probability` | String (S) | → § `fraud_probability` |
| `key_red_flags` | List (L) of String | → § `key_red_flags` |
| `evidence_chain` | List (L) of Map | Each element: `{ dimension, confidence, findings }` — → § `evidence_chain` |
| `timestamp` | Number (N) | Unix timestamp (seconds) |

### `evidence_chain` item shape

Each list element **must** be a Map (M):

| Key | Type | Required |
| --- | --- | --- |
| `dimension` | String (S) | ✅ — one of four allowed names in `Case_Evaluation_Indicators.md` |
| `confidence` | String (S) | ✅ — `low` / `medium` / `high` |
| `findings` | String (S) | ✅ — ≥10 characters; rules in Indicators |

### Examples

**Low-risk case:**

```json
{
  "claim_id": "u7392a94ab823cb51a2bc",
  "fraud_score": 10,
  "fraud_probability": "low",
  "key_red_flags": [],
  "evidence_chain": [
    {"dimension": "text_anomaly", "confidence": "low", "findings": "No specific anomalies detected in the text content."},
    {"dimension": "amount_anomaly", "confidence": "low", "findings": "Claim amount is within expected range for this category."},
    {"dimension": "network_analysis", "confidence": "low", "findings": "No suspicious network connections identified."},
    {"dimension": "historical_pattern", "confidence": "low", "findings": "No prior claims or patterns of concern found."}
  ],
  "timestamp": 1719000000
}

```

**High-risk case (critical):**

```json
{
  "claim_id": "ua62e54f70701b1e2bc2f",
  "fraud_score": 85,
  "fraud_probability": "critical",
  "key_red_flags": [
    "Recent policy inception with high-value claim",
    "Multiple prior claims by same claimant",
    "Inconsistent documentation dates"
  ],
  "evidence_chain": [
    {"dimension": "text_anomaly", "confidence": "high", "findings": "Inconsistent dates found between incident report and medical records."},
    {"dimension": "amount_anomaly", "confidence": "medium", "findings": "Claim amount exceeds 95th percentile for this category and region."},
    {"dimension": "network_analysis", "confidence": "high", "findings": "Multiple policies held without disclosure; linked to previously flagged claimant."},
    {"dimension": "historical_pattern", "confidence": "high", "findings": "Critical findings: Claim flagged for SIU review based on prior fraud history."}
  ],
  "timestamp": 1719000000
}

```

> **Key point:** `evidence_chain` is a **List** of objects — not a Map/dictionary keyed by dimension name. Each element must contain exactly three keys: `dimension`, `confidence`, `findings`.

---

## chat-sessions

> Purpose: QA sessions from the Web tier (table must be pre-created). Encrypt at rest if storing PII.

**Primary Key:** `session_id` (String)

| Field | Type | Description |
| --- | --- | --- |
| `session_id` | String (S) | UUID |
| `question` | String (S) | User question |
| `answer` | String (S) | Model answer |
| `guardrail_applied` | Bool (BOOL) | `true` / `false` — same Guardrail as Web + fraud Converse paths (`Bedrock_Guardrails.md`, `config.json`) |
| `timestamp` | Number (N) | Unix timestamp (seconds) |

### Example

```json
{
  "session_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "question": "What is the coverage limit for property damage claims?",
  "answer": "Based on the policy documents, the standard coverage limit for property damage claims is $500,000 per incident, with a $1,000 deductible.",
  "guardrail_applied": false,
  "timestamp": 1719100000
}

```

