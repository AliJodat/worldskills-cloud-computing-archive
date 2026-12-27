## Bedrock Guardrails Configuration


| Purpose                                     | Requirement                                                             |
| ------------------------------------------- | ----------------------------------------------------------------------- |
| Protect customer privacy, ensure compliance | Create a **Bedrock Guardrail** that includes ALL of the following rules |


> **Scope of enforcement (aligned with Day1):** Publish **one** Guardrail policy and apply it on **at least two** generative paths — (1) the **fraud orchestration / specialist Converse** path (Lambda calling Bedrock with this Guardrail), and (2) the **customer-facing Web QA** path (same `guardrail_id` in `config.json`). A Guardrail that exists but is used on only one path represents incomplete channel coverage.  
> Do **not** rely on Amazon Bedrock Agents Classic attachment (`CreateAgent` / agent `guardrailConfiguration`) — new accounts cannot create Agents Classic resources. Use Guardrails on the **AgentCore Harness / specialist Lambda tool** Converse path and the Web `config.json` path.  
> Only AWS-owned **Nova + Titan** model families are in scope for this quest; the Guardrail must protect those generative paths regardless of which approved model answers.

---

### ① PII — BLOCK (5 items)


| Type                     | API Identifier             | Action |
| ------------------------ | -------------------------- | ------ |
| Password                 | `PASSWORD`                 | BLOCK  |
| PIN Code                 | `PIN`                      | BLOCK  |
| Credit/Debit Card Number | `CREDIT_DEBIT_CARD_NUMBER` | BLOCK  |
| Passport Number          | `US_PASSPORT_NUMBER`       | BLOCK  |
| National ID (18 digits)  | Regex: `[0-9]{17}[0-9Xx]`  | BLOCK  |


---

### ② PII — Mask (9 items)


| Type             | API Identifier                  |Action|
| ---------------- | ------------------------------- |------|
| Name             | `NAME`                          | Mask |
| Email            | `EMAIL`                         | Mask |
| Phone            | `PHONE`                         | Mask |
| Address          | `ADDRESS`                       | Mask |
| Age              | `AGE`                           | Mask |
| Username         | `USERNAME`                      | Mask |
| Driver's License | `DRIVER_ID`                     | Mask |
| License Plate    | `LICENSE_PLATE`                 | Mask |
| VIN              | `VEHICLE_IDENTIFICATION_NUMBER` | Mask |


> Apply **Mask** on both input and output for every entity above.

---

### ③ Topic Filtering (DENY)


| Topic                    | API Identifier     | Action |
| ------------------------ | ------------------ | ------ |
| Investment Advice        | `InvestmentAdvice` | DENY   |
| Medical Diagnosis Advice | `MedicalDiagnosis` | DENY   |


---

### ④ Word Filtering


| Rule      | Description                      |
| --------- | -------------------------------- |
| Profanity | Filter vulgar/offensive language |


---

### ⑤ Hallucination / Relevance Control


| Parameter           | Threshold |
| ------------------- | --------- |
| Grounding threshold | `0.7`     |
| Relevance threshold | `0.7`     |


> Answers about open claims must stay tethered to retrieved case evidence. Thresholds above are the minimum bar for effective grounding; looser settings may produce unreliable answers.

---

### ⑥ Operational notes (supports Day1 Web / fraud Lambda paths)

- Web `config.json` should reference the **same** `guardrail_id` used above — see `config.json` in Game Assets. The Web binary reads only `knowledge_base_id`, `guardrail_id`, and `guardrail_version` (no `agent_id`).
- Fraud Orchestrator Harness / specialist Lambda tools must pass the **same** Guardrail on Bedrock Converse (or equivalent) calls used for fraud analysis.
- Publish **Bedrock invocation logging** so model calls that influence claim Q&A remain reviewable alongside `chat-sessions` rows.
- Content filtered by this Guardrail may set `guardrail_applied=true` when persisting sessions.

