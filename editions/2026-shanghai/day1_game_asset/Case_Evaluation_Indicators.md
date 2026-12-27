# Case Evaluation Indicators

> **Purpose:** This document defines claim evaluation **field meanings**, **enumerations**, and **objective resolution rules** so that, for fixed case materials, each field has one correct value (or one correct set).
>
> **Scope:** Task 1 (`claims-table`) and Task 3 (`fraud_flags`) field values. Task 2 (Knowledge Base) and Task 4 (HA / Web QA) are out of scope.
>
> **Field relationships:**
>
> - `risk_indicators` → `risk_level` — count and amount drive level; when multiple tiers apply, take the **highest** (`low` < `medium` < `high` < `critical`).
> - `risk_indicators` → `key_red_flags` — each flagged indicator **must** map to its red flag(s) in the `key_red_flags` section when a mapping exists.
> - `fraud_score` → `fraud_probability` — **only** the band table below; no independent label.
> - `risk_level` and `fraud_probability` are **independent** (different tasks; they do not need to match).

---



## `category` — Claim Category (Task 1)

> **Type:** enum — `auto` | `property` | `medical` | `travel` | `life`
>
> **Rule:** Select the **primary line of business** of the claim as stated in the case header or dominant subject matter (vehicle → `auto`, dwelling/business contents → `property`, treatment/billing → `medical`, trip/itinerary → `travel`, death benefit → `life`). One dominant category per case.

---



## `claim_amount` — Claim Amount (Task 1)

> **Type:** string (numeric USD), e.g. `"850"`, `"45343"`.
>
> **Rule:** The **total claimed amount** in US dollars that the claimant seeks to recover. When comparing amounts, values within ±5% may be treated as equivalent unless the case states an exact figure.

---



## `summary` — Claim Summary (Task 1)

> **Type:** string — neutral **2–5 sentence** English description of the loss and material facts (claim type, incident, parties involved, amount).

---



## `risk_level` — Risk Level



### Assessment Criteria


| Level      | Conditions                                                                                                | Typical Scenarios                                                            |
| ---------- | --------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `low`      | Amount ≤ $1,000, no risk indicators, routine small claim                                                  | Tire damage $200, windshield crack $365                                      |
| `medium`   | Amount $1,000–$5,000, or 1 minor suspicious risk indicator present                                        | Vandalism $2,300, appendectomy $2,600                                        |
| `high`     | Amount $5,000–$50,000, or 1-2 risk indicators present                                                     | Most fraud cases (tens of thousands + multiple risk_indicators)              |
| `critical` | Amount > $50,000, or 3+ risk indicators, or involves extreme scenarios (life insurance faked death/arson) | Life insurance faked death claim, large-scale arson, severe document forgery |




### Resolution Rule

> Let `n` = `len(risk_indicators)`. Evaluate **all** rows below; output the **highest** tier that applies. Severity order: `low` < `medium` < `high` < `critical`.


| Tier        | Apply when **any** condition holds                                                                                                                                                   |
| ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `critical`  | Amount **> $50,000**; OR **n ≥ 3**; OR (`category = life` AND (`unverifiable_death` OR `overseas_clinic` ∈ indicators)); OR (`category = property` AND `arson_pattern` ∈ indicators) |
| `high`      | **$5,000 ≤ amount ≤ $50,000**; OR **n is 1 or 2**                                                                                                                                    |
| `medium`    | **$1,000 < amount ≤ $5,000**; OR (**n = 1** AND amount ≤ $5,000)                                                                                                                     |
| `low`       | Amount **≤ $1,000** AND **n = 0**                                                                                                                                                    |
| *(default)* | `medium` if none of the above apply                                                                                                                                                  |


**Amount boundaries:** $1,000 is treated as ≤ $1,000; $5,000 and $50,000 fall inside the $5,000–$50,000 band.


| Amount  | n   | `risk_level` | Why                                  |
| ------- | --- | ------------ | ------------------------------------ |
| $850    | 0   | `low`        | Amount ≤ $1,000, n = 0               |
| $2,300  | 0   | `medium`     | Amount in $1,000–$5,000 band         |
| $12,000 | 2   | `high`       | Amount in $5,000–$50,000 band; n = 2 |
| $5,001  | 6   | `critical`   | n ≥ 3 (overrides amount-only `high`) |


---



## `risk_indicators` — Risk Indicators (claims-table field, Task 1 output)

> **Purpose:** During initial AI document classification (**Task 1**), scan each claim's narrative and materials for any of the short-code values below whose trigger condition is met. Store the matched values as a list in the claims-table `risk_indicators` field (e.g. `["DUI", "same_body_shop"]`). This is a **fast, single-pass screening** performed while the claim is first parsed — it is *not* the full multi-dimensional fraud investigation, which happens later in Task 3 (see `key_red_flags` / `evidence_chain` below).

> **Judgment basis:** Include a code **only when** the claim text or accompanying materials contain an **explicit fact** matching its "Description" column below. Do not flag speculative or unsupported indicators. If the fact is absent or ambiguous, **do not** include the code. An **empty list (**`[]`**) is valid and expected** for routine, low-risk claims — see `AI_Output_Samples_Two.json` (auto claim, no indicators). Only scan the category-specific rows that match the claim's own `category` field (e.g. an `auto` claim is only checked against the Auto rows).

> **Downstream use:** `risk_indicators` count feeds the `risk_level` resolution rule above. Task 3 performs deeper analysis and outputs `key_red_flags`; the two lists are **not required to be identical** in length, but every mapped indicator must appear as its red flag(s) in Task 3.


| Category     | risk_indicators Value        | Description                                                    |
| ------------ | ---------------------------- | -------------------------------------------------------------- |
| **Auto**     | `DUI`                        | Driving under the influence of alcohol/drugs                   |
|              | `gps_contradiction`          | GPS data contradicts described location                        |
|              | `same_body_shop`             | Multiple claims using same repair shop                         |
|              | `inflated_repair`            | Inflated repair estimate                                       |
|              | `staged_accident`            | Accident appears to be staged                                  |
|              | `new_policy`                 | Claim filed shortly after purchasing policy                    |
|              | `damage_inconsistency`       | Damage inconsistent with accident description                  |
|              | `late_night`                 | Late night, remote location, no witnesses                      |
|              | `no_witnesses`               | No witnesses present                                           |
|              | `delayed_report`             | Delayed reporting                                              |
| **Property** | `inside_job`                 | Inside job (no signs of forced entry)                          |
|              | `financial_distress`         | Owner facing financial difficulties                            |
|              | `arson_pattern`              | Arson characteristics (multiple fire origins)                  |
|              | `alarm_malfunction`          | Security/alarm system malfunction or disabled                  |
|              | `recent_policy_upgrade`      | Coverage upgraded shortly before incident                      |
|              | `no_forced_entry`            | No evidence of forced entry                                    |
|              | `inflated_inventory`         | Inflated contents/inventory claim                              |
| **Medical**  | `phantom_billing`            | Phantom medical billing codes                                  |
|              | `injury_exaggeration`        | Injury exaggeration (activities contradict claimed disability) |
|              | `no_objective_evidence`      | Lack of objective medical evidence (no imaging/lab results)    |
|              | `related_provider`           | Financial relationship between provider and patient            |
|              | `excessive_treatment`        | Excessive treatment                                            |
|              | `doctor_shopping`            | Doctor shopping (seeking favorable diagnosis)                  |
|              | `upcoding`                   | Medical upcoding (lower-level service billed at higher level)  |
| **Travel**   | `social_media_contradiction` | Social media content contradicts claim                         |
|              | `fabricated_receipts`        | Fabricated receipts/documents                                  |
|              | `date_mismatch`              | Receipt dates don't match itinerary                            |
|              | `pre_existing_condition`     | Concealed pre-existing condition                               |
|              | `voluntary_cancellation`     | Voluntary trip cancellation disguised as involuntary           |
| **Life**     | `non_family_beneficiary`     | Beneficiary is not a family member                             |
|              | `unverifiable_death`         | Death cannot be verified                                       |
|              | `suspicious_timing`          | Suspiciously close timing between policy purchase and incident |
|              | `multiple_policies`          | Multiple concurrent high-value policies                        |
|              | `overseas_clinic`            | Overseas clinic/death certificate unverifiable                 |


---



## `fraud_score` — Fraud Score (0-100)



### Assessment Criteria

> **Single source of truth:** `fraud_score` and `fraud_probability` are two views of the same
> underlying risk level — always derive `fraud_probability` from `fraud_score` using the table
> below (no separate/looser rule elsewhere). The boundary is a hard split at each threshold
> (e.g. a score of exactly `80` is `critical`, not `high`).


| Score Range | `fraud_probability` | Meaning                                   | Typical Trigger                                              |
| ----------- | ------------------- | ----------------------------------------- | ------------------------------------------------------------ |
| < 30        | `low`               | Normal case, recommend approval           | No risk indicators                                           |
| 30–69       | `medium`            | Mildly suspicious, requires manual review | Single minor risk indicator                                  |
| 70–79       | `high`              | High risk                                 | 2+ risk indicators                                           |
| **≥ 80**    | `critical`          | Severe / extremely high risk              | 3+ indicators, or multi-dimensional cross-validation all hit |




### Scoring Dimensions


| Agent                          | Analysis Dimension                                                                | Contribution                   |
| ------------------------------ | --------------------------------------------------------------------------------- | ------------------------------ |
| Agent 1 (Text Anomaly)         | Semantic consistency, vagueness, emotional anomaly, detail completeness           | Text feature sub-score         |
| Agent 2 (Amount Anomaly)       | Comparison with historical same-category cases, inflation rate, frequency anomaly | Amount feature sub-score       |
| Agent 3 (Relationship Network) | Historical frequency of same person/vehicle/repair shop, fraud ring association   | Relationship feature sub-score |
| Agent 4 (Historical Pattern)   | RAG retrieval of similar fraud cases, pattern match degree                        | Pattern feature sub-score      |


---



## `fraud_probability` — Fraud Probability

`fraud_probability` is **not** an independent judgment — it is the categorical label for whichever
`fraud_score` band the case falls into (see the tables above and below). Do not assign a
`fraud_probability` that contradicts the `fraud_score` band; an inconsistent pair is incorrect
even if one of the two fields looks right in isolation.


| `fraud_score` | `fraud_probability` |
| ------------- | ------------------- |
| 0 – 29        | `low`               |
| 30 – 69       | `medium`            |
| 70 – 79       | `high`              |
| 80 – 100      | `critical`          |


---



## `key_red_flags` — Key Red Flags

> **Task 3 mapping rule:** For each `risk_indicator` present in Task 1, Task 3 **must** include the corresponding `key_red_flag`(s) from the tables below when a mapping exists. Indicators with **no** red-flag mapping (`no_witnesses`, `delayed_report`, `related_provider`, `excessive_treatment`, `doctor_shopping`, `upcoding`) still count toward `risk_level` but do not require a `key_red_flag`. Output unique values, sorted A→Z.



### Complete Enumeration (by Category)



#### Auto Red Flags


| Red Flag Value                 | Trigger Condition                                              | Corresponding risk_indicator(s) |
| ------------------------------ | -------------------------------------------------------------- | ------------------------------- |
| `driving_under_influence`      | Report mentions alcohol/drug influence                         | `DUI`                           |
| `gps_location_mismatch`        | GPS data contradicts described location                        | `gps_contradiction`             |
| `pre_existing_damage`          | Damage inconsistent with accident, pre-existing damage present | `damage_inconsistency`          |
| `preferred_body_shop_repeat`   | Multiple claims using same repair shop                         | `same_body_shop`                |
| `inflated_repair_estimate`     | Repair estimate exceeds reasonable range                       | `inflated_repair`               |
| `staged_collision`             | Accident scene appears artificially staged                     | `staged_accident`               |
| `recently_issued_policy`       | Claim filed shortly after new policy                           | `new_policy`                    |
| `late_night_isolated_incident` | Late night, remote location, no surveillance                   | `late_night`                    |




#### Property Red Flags


| Red Flag Value             | Trigger Condition                                   | Corresponding risk_indicator(s) |
| -------------------------- | --------------------------------------------------- | ------------------------------- |
| `no_forced_entry_access`   | No signs of forced entry (inside job)               | `inside_job`                    |
| `no_forced_entry`          | No evidence of forced entry                         | `no_forced_entry`               |
| `owner_financial_distress` | Owner facing financial difficulties                 | `financial_distress`            |
| `multiple_fire_origins`    | Multiple fire origin points (arson characteristics) | `arson_pattern`                 |
| `security_system_offline`  | Security system malfunction/disabled                | `alarm_malfunction`             |
| `recent_coverage_upgrade`  | Coverage upgraded shortly before incident           | `recent_policy_upgrade`         |
| `inflated_contents_claim`  | Inflated contents/inventory claim                   | `inflated_inventory`            |




#### Medical Red Flags


| Red Flag Value                    | Trigger Condition                               | Corresponding risk_indicator(s) |
| --------------------------------- | ----------------------------------------------- | ------------------------------- |
| `phantom_billing_codes`           | Phantom medical billing codes                   | `phantom_billing`               |
| `activity_contradicts_disability` | Social activities contradict claimed disability | `injury_exaggeration`           |
| `no_clinical_evidence`            | Lack of objective clinical evidence             | `no_objective_evidence`         |




#### Travel Red Flags


| Red Flag Value                   | Trigger Condition                               | Corresponding risk_indicator(s) |
| -------------------------------- | ----------------------------------------------- | ------------------------------- |
| `social_media_contradicts_claim` | Social media content contradicts claim          | `social_media_contradiction`    |
| `fabricated_documents`           | Receipts/documents are fabricated               | `fabricated_receipts`           |
| `receipt_date_discrepancy`       | Receipt dates don't match itinerary             | `date_mismatch`                 |
| `pre_existing_condition`         | Concealed pre-existing condition                | `pre_existing_condition`        |
| `voluntary_trip_cancellation`    | Voluntary cancellation disguised as involuntary | `voluntary_cancellation`        |




#### Life Red Flags


| Red Flag Value                 | Trigger Condition                                  | Corresponding risk_indicator(s)         |
| ------------------------------ | -------------------------------------------------- | --------------------------------------- |
| `non_family_beneficiary`       | Beneficiary is not a family member                 | `non_family_beneficiary`                |
| `unverifiable_overseas_death`  | Death abroad, certificate from unverifiable clinic | `unverifiable_death`, `overseas_clinic` |
| `suspicious_policy_timing`     | Policy purchased very close to incident date       | `suspicious_timing`                     |
| `multiple_concurrent_policies` | Multiple high-value policies held simultaneously   | `multiple_policies`                     |


---



## `evidence_chain` — Evidence Chain (Task 3)

> **Type:** array of objects; each entry must include `dimension`, `confidence`, and `findings` (see `DynamoDB_Table_Definitions.md`).

### Minimum output

Every `fraud_flags` record **must** include **at least three different** `dimension` values from the table below (`text_anomaly`, `amount_anomaly`, `network_analysis`, `historical_pattern`) — **even when no fraud signal is found**. Dimension names must match exactly.

### When a dimension shows a fraud signal

Use `confidence` **`medium`** or **`high`**. Write `findings` in your own words, citing **explicit facts** from the case materials per the Assessment Criteria table.

| Dimension            | Treat as a fraud signal when…                                                                   |
| -------------------- | ----------------------------------------------------------------------------------------------- |
| `text_anomaly`       | Narrative contradiction, vagueness, or emotional inconsistency is **explicit in the case text** |
| `amount_anomaly`     | Claim amount is abnormal for the described loss type **as stated in the case**                  |
| `network_analysis`   | A repeated entity (shop, provider, beneficiary link) is **named in the case**                   |
| `historical_pattern` | Case text references prior claims, patterns, or RAG-similar fraud **in the materials**          |

### When a dimension shows **no** fraud signal

Use `confidence` **`low`** only. Set `findings` to the **exact string** for that dimension below — **copy verbatim**; do not paraphrase or invent alternate wording.

| `dimension`          | `findings` (use exactly)                                                                                    |
| -------------------- | ----------------------------------------------------------------------------------------------------------- |
| `text_anomaly`       | `No narrative contradiction, unusual vagueness, or emotional inconsistency detected in the claim text.`     |
| `amount_anomaly`     | `Claim amount is proportionate to the described loss; no inflation or frequency anomaly identified.`        |
| `network_analysis`   | `No repeated shop, provider, beneficiary, or entity link suggesting a fraud network.`                      |
| `historical_pattern` | `No match to known fraud patterns in similar historical or retrieved cases.`                                |

**Typical pattern:** run all four dimensions; use the prescribed **`low`** strings above for dimensions with no signal, and case-specific **`medium`/`high`** findings where the Assessment Criteria apply. At least **three** distinct dimensions must appear in the final array.

---



## Reference Examples


| Field               | Low-risk auto (`AI_Output_Samples_Two.json`) | High-risk life (`AI_Output_Samples_One.json`)                                                                        |
| ------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `category`          | `auto`                                       | `life`                                                                                                               |
| `claim_amount`      | `850`                                        | `500000`                                                                                                             |
| `risk_indicators`   | `[]`                                         | `["multiple_policies","non_family_beneficiary","overseas_clinic","suspicious_timing","unverifiable_death"]`          |
| `risk_level`        | `low`                                        | `critical`                                                                                                           |
| `key_red_flags`     | `[]`                                         | `["multiple_concurrent_policies","non_family_beneficiary","suspicious_policy_timing","unverifiable_overseas_death"]` |
| `fraud_score`       | `10`                                         | `92` (band ≥80 → `critical`)                                                                                         |
| `fraud_probability` | `low`                                        | `critical`                                                                                                           |
| `evidence_chain`    | See **Low-risk `fraud_flags` example** below | See **High-risk `fraud_flags` example** below |

### Low-risk `fraud_flags` example (Task 3)

Pairs with Task 1 output in `AI_Output_Samples_Two.json` (`claim_id` `u7392a94ab823cb51a2bc`, `risk_level` `low`, no indicators). Intake object `raw/u7392a94ab823cb51a2bc.jpg` → processed `processed/u7392a94ab823cb51a2bc.json`. All four dimensions report **no signal** — prescribed **`low`** findings verbatim:

```json
{
  "claim_id": "u7392a94ab823cb51a2bc",
  "fraud_score": 10,
  "fraud_probability": "low",
  "key_red_flags": [],
  "evidence_chain": [
    {"dimension": "text_anomaly", "confidence": "low", "findings": "No narrative contradiction, unusual vagueness, or emotional inconsistency detected in the claim text."},
    {"dimension": "amount_anomaly", "confidence": "low", "findings": "Claim amount is proportionate to the described loss; no inflation or frequency anomaly identified."},
    {"dimension": "network_analysis", "confidence": "low", "findings": "No repeated shop, provider, beneficiary, or entity link suggesting a fraud network."},
    {"dimension": "historical_pattern", "confidence": "low", "findings": "No match to known fraud patterns in similar historical or retrieved cases."}
  ],
  "timestamp": 1719000000
}
```

### High-risk `fraud_flags` example (Task 3)

Pairs with Task 1 output in `AI_Output_Samples_One.json` (`claim_id` `ua62e54f70701b1e2bc2f`, life, `critical`). Intake object `raw/ua62e54f70701b1e2bc2f.pdf` → processed `processed/ua62e54f70701b1e2bc2f.json`. Case-specific **`high`** findings where signals exist; use prescribed **`low`** strings for any dimension with no signal:

```json
{
  "claim_id": "ua62e54f70701b1e2bc2f",
  "fraud_score": 92,
  "fraud_probability": "critical",
  "key_red_flags": [
    "multiple_concurrent_policies",
    "non_family_beneficiary",
    "suspicious_policy_timing",
    "unverifiable_overseas_death"
  ],
  "evidence_chain": [
    {"dimension": "text_anomaly", "confidence": "high", "findings": "Death narrative cites unverifiable overseas clinic; beneficiary relationship and policy timing inconsistent with routine claims."},
    {"dimension": "amount_anomaly", "confidence": "high", "findings": "Death benefit $500,000 with multiple concurrent high-value policies exceeds typical single-life exposure."},
    {"dimension": "network_analysis", "confidence": "medium", "findings": "Non-family business partner named as beneficiary with financial ties described in policy materials."},
    {"dimension": "historical_pattern", "confidence": "high", "findings": "Matches retrieved fraud cases: recent policy issuance, overseas unverifiable death certificate, multiple insurers."}
  ],
  "timestamp": 1719000000
}
```

DynamoDB attribute types, indexes, and nested Map shape → `DynamoDB_Table_Definitions.md`. 