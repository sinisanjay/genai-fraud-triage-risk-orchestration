# Phase 1 Fraud Triage Workflow — n8n Build Guide

**Status: ✅ Built and tested end-to-end** — both the low-risk and high-risk payloads have been run through the full chain (Webhook → Risk Score Engine → AI Agent → Merge → Prepare Full Record → Switch → HTTP Request / Sheets) and produced the expected severities, SOC escalation behavior, and spreadsheet logging.

A click-by-click guide to building the deterministic + AI-agent fraud triage workflow described in the [README](../README.md). Every step includes a way to test that node before moving to the next one.

## Revision notes — read this first

This version replaces the original draft in three ways, all driven by things that came up while actually building it:

1. **Step 2's Code node — renamed `Risk Score Engine` — is now Python**, and it scores the real transaction schema (`Transaction_ID`, `Distance_From_Home`, `Previous_Fraud_Count`, etc.) instead of a placeholder mock.
2. **n8n's AI Agent node does not carry the original transaction fields forward.** It replaces the item with just `{ output: {...} }`. The original guide's Switch/HTTP/Sheets steps assumed those fields were still sitting on `$json` after the AI Agent — they weren't, and that would have broken silently. The fix is a new node, **Prepare Full Record**, placed after a Merge node (see point 4), which reassembles everything into one flat record.
3. Because that one flat record now feeds everything downstream, **Switch, HTTP Request, and Google Sheets are all simpler to configure** than in the original draft — no nested `.output.` paths, no separate prep node per destination.
4. **This n8n instance's Python Code node has no "Beta" option and no cross-node referencing at all.** Its Language dropdown offers a single, unlabeled `Python`, which is n8n's newer "Native" runner. It only exposes two variables, `_item` (current item, per-item mode) and `_items` (all items, all-items mode) — there is no `_input`, no `_json`, no `_node`, and no `_('NodeName')` for reaching another node's output by name (attempting any of those throws `name '_input' is not defined`, `name '_' is not defined`, etc.). Since `Prepare Full Record` needs data from **two** different upstream nodes at once (`Risk Score Engine`'s transaction+score, and the AI Agent's verdict) and Python here literally cannot reach back to a second node, a **Merge node** now sits between them — a core, non-Python n8n feature unaffected by this limitation — so that by the time Python runs, everything it needs is already sitting on the one current item (`_item['json']`).

### Which approach is better: inline cross-node expressions, or a dedicated Code node?

Both are valid n8n patterns, but for this workflow, **one dedicated Python node beats writing `$('Code').item.json.X`-style expressions directly into the HTTP Request and Sheets node UIs.** Reasoning:

- **One place to test.** With a dedicated node, you click **Test step**, see the exact final record as one clean object, and know immediately if a field is missing — before it ever reaches an external system. With inline expressions, you only find out something's wrong when the HTTP Request or Sheets node itself fails, which is a worse place to debug from.
- **No duplicated logic.** If cross-node expressions were written separately inside the HTTP Request node *and* the Sheets node, you'd have the same field list typed out twice, in two different UIs, that can quietly drift out of sync. One prep node means one definition, used everywhere.
- **Flat data is what Sheets needs anyway.** `score_breakdown` is a nested object — Sheets can't map a nested object to a column without flattening it first somewhere. A Python node is a much more natural place to do that than the Sheets node's field-mapping UI.
- **Consistent skill.** The scoring logic is already in Python. Doing the record-assembly step in Python too means one syntax to think in, instead of switching between Python and n8n's expression language mid-build.

The trade-off is one extra node on the canvas — worth it here.

## Architecture at a glance

```
[Webhook]
   │
   ▼
[Risk Score Engine — Python]
  (adds weighted_risk_score + score_breakdown)
   │
   ├─────────────────────────────────────────┐
   ▼                                         │
[AI Agent] ── Chat Model sub-node             │
   │        └─ Output Parser sub-node         │
   ▼        (Structured Output Parser)        │
[Merge — Combine by Position]  ◀──────────────┘
  (Input 1: AI Agent's { output: {...} }
   Input 2: Risk Score Engine's transaction + score)
   │
   ▼
[Prepare Full Record — Python]
  (flattens the merged item → ONE flat record;
   reads only _item — no cross-node reference needed)
   │
   ├──────────────────────────────────────────────┐
   ▼                                               ▼
[Switch: severity]                    [Google Sheets / Excel: Append Row]
   │                                   (logs EVERY transaction, every
   ├── HIGH or CRITICAL                severity — this branch is
   │     ▼                             unconditional)
   │  [HTTP Request: SOC Webhook]
   │     body = {{ $json }}
   │
   └── LOW or MEDIUM
         (dead end — already logged
          by the Sheets branch above)
```

The `Risk Score Engine` node's output fans out to **two** places: onward to the AI Agent as usual, and directly, in parallel, to the Merge node's second input — so the original transaction data survives the trip through the AI Agent instead of being lost with it. Merge reunites both pieces into one item, and from there, two branches leave **Prepare Full Record** in parallel: one goes through the Switch node so only HIGH/CRITICAL cases reach the SOC webhook, the other goes straight to the spreadsheet, unconditionally, so every transaction gets logged regardless of severity.

## Prerequisites

1. An n8n instance (n8n Cloud or self-hosted) you can log into.
2. An API key for Anthropic (Claude) or OpenAI.
3. A Google account (Google Sheets) or Microsoft account (Excel Online).
4. Postman (recommended) or curl, to fire test requests at your Webhook node.
5. A free mock SOC endpoint from **webhook.site** for testing — open it, copy the unique URL it generates, keep the tab open so you can watch requests land live. (Swap this for your real SOC endpoint before going to production.)

---

## STEP 1 — Webhook Node (Data Intake)

### 1.1 Create the workflow

1. In n8n, click **+ Add workflow**.
2. Rename it: `Phase 1 - Fraud Triage`.

### 1.2 Add the Webhook node

1. Click **+**, search `Webhook`, add it.
2. Configure:
   - **HTTP Method**: `POST`
   - **Path**: `fraud-triage`
   - **Authentication**: `None` for now (switch to Header Auth before production).
   - **Respond**: leave default (`Immediately`).
   - Leave **Options** empty — this version of the Webhook node has no "Simplify" toggle (its Add Option list only offers things like CORS, Ignore Bots, IP Allowlist, Response Data/Headers/Code, Raw Body, Only Run If). That's fine: the Webhook will nest your payload under a `body` key by default (`$json.body.Transaction_ID`, etc.), and the Code node in Step 2 is written to unwrap that automatically — no manual flattening needed.
3. Click the node to view its **Test URL** — copy it.

### 1.3 Mock test payloads (real schema)

**Low-risk payload** — should score near 0, land on LOW:

```json
{
  "Transaction_ID": 223401,
  "Customer_ID": 34201,
  "Transaction_Amount_Million": 1,
  "Transaction_Time": "14:05",
  "Transaction_Date": "2026-07-10",
  "Transaction_Type": "POS",
  "Merchant_ID": 10022,
  "Merchant_Category": "Grocery",
  "Transaction_Location": "Faisalabad",
  "Customer_Home_Location": "Faisalabad",
  "Distance_From_Home": 5,
  "Device_ID": 100221,
  "IP_Address": "182.191.10.5",
  "Card_Type": "Debit",
  "Account_Balance_Million": 40,
  "Daily_Transaction_Count": 2,
  "Weekly_Transaction_Count": 9,
  "Avg_Transaction_Amount_Million": 5,
  "Max_Transaction_Last_24h_Million": 2,
  "Is_International_Transaction": false,
  "Is_New_Merchant": false,
  "Failed_Transaction_Count": 0,
  "Unusual_Time_Transaction": false,
  "Previous_Fraud_Count": 0,
  "ml_scorel": 0.05
}
```

**High-risk payload** — should score near 90+, land on CRITICAL:

```json
{
  "Transaction_ID": 223999,
  "Customer_ID": 34999,
  "Transaction_Amount_Million": 20,
  "Transaction_Time": "03:40",
  "Transaction_Date": "2026-07-10",
  "Transaction_Type": "Online",
  "Merchant_ID": 99871,
  "Merchant_Category": "Electronics",
  "Transaction_Location": "Dubai",
  "Customer_Home_Location": "Faisalabad",
  "Distance_From_Home": 800,
  "Device_ID": 998712,
  "IP_Address": "45.10.200.3",
  "Card_Type": "Credit",
  "Account_Balance_Million": 38,
  "Daily_Transaction_Count": 20,
  "Weekly_Transaction_Count": 55,
  "Avg_Transaction_Amount_Million": 4,
  "Max_Transaction_Last_24h_Million": 25,
  "Is_International_Transaction": true,
  "Is_New_Merchant": true,
  "Failed_Transaction_Count": 4,
  "Unusual_Time_Transaction": true,
  "Previous_Fraud_Count": 3,
  "ml_scorel": 0.95
}
```

Note the field is spelled `ml_scorel` (extra "l") — the Code node below reads either spelling, but worth fixing at the source eventually.

### 1.4 Test the Webhook node

1. Click **Test workflow**.
2. In Postman: method `POST`, URL = your Test URL, Body → raw → JSON → paste the low-risk payload → **Send**.
3. In n8n, the Webhook node lights up green. Click it — you'll see all fields nested one level down, under `body` (i.e. `json.body.Transaction_ID`, etc.). That nesting is expected here — Step 2's Code node unwraps it, so you don't need to fix it manually.

✅ **Checkpoint:** all fields present under `$json.body` (e.g. `$json.body.Transaction_ID`).

---

## STEP 2 — Risk Score Engine (Code Node, Python)

### 2.1 Add the node

1. Click **+** after Webhook, search `Code`, add it.
2. Rename it (double-click the title) to `Risk Score Engine`.
3. **Language**: `Python` (this n8n instance only offers one Python option — no "Beta" label — and it's the newer, stricter runner that exposes just two variables: `_item` for the current item, `_items` for all items. No `_input`, `_json`, or `_node` here, and no way to reach another node by name — the code below only ever needs the current item, so that's fine for this node.). **Mode**: `Run Once for Each Item`.

### 2.2 Paste this code

```python
# Runs once per incoming item (Python / Run Once for Each Item mode)
# This n8n instance's Python runner only exposes _item (current item) and
# _items (all items) — no _input, no _json, no _node. _item['json'] is the
# equivalent of $input.item.json in JavaScript.
#
# The Webhook node nests the payload under "body" by default (no Simplify
# option is available on this node in this n8n version) — unwrap it here,
# falling back to the raw json if it's ever not nested (e.g. pinned/test data).
raw = _item['json']
item = raw.get('body', raw)

# --- Extract inputs (.get() with defaults so a missing/renamed field doesn't crash the node) ---
amount_million = float(item.get('Transaction_Amount_Million', 0) or 0)
avg_amount_million = float(item.get('Avg_Transaction_Amount_Million', 0) or 0)
distance_from_home = float(item.get('Distance_From_Home', 0) or 0)
failed_txn_count = int(item.get('Failed_Transaction_Count', 0) or 0)
daily_txn_count = int(item.get('Daily_Transaction_Count', 0) or 0)
previous_fraud_count = int(item.get('Previous_Fraud_Count', 0) or 0)
is_international = bool(item.get('Is_International_Transaction', False))
is_new_merchant = bool(item.get('Is_New_Merchant', False))
is_unusual_time = bool(item.get('Unusual_Time_Transaction', False))

# Source JSON spells this "ml_scorel" (extra "l") — reads either spelling
ml_score = float(item.get('ml_score', item.get('ml_scorel', 0)) or 0)

# --- 1. ML score component (max 35 points) ---
ml_component = min(max(ml_score, 0), 1) * 35

# --- 2. Prior fraud history component (max 15 points) ---
fraud_history_component = min(previous_fraud_count * 8, 15)

# --- 3. International transaction component (max 5 points) ---
international_component = 5 if is_international else 0

# --- 4. New merchant component (max 5 points) ---
new_merchant_component = 5 if is_new_merchant else 0

# --- 5. Unusual transaction time component (max 5 points) ---
unusual_time_component = 5 if is_unusual_time else 0

# --- 6. Distance-from-home component (max 10 points) ---
if distance_from_home > 500:
    distance_component = 10
elif distance_from_home > 200:
    distance_component = 6
elif distance_from_home > 50:
    distance_component = 3
else:
    distance_component = 0

# --- 7. Recent failed-transaction component (max 10 points) ---
if failed_txn_count >= 3:
    failed_txn_component = 10
elif failed_txn_count >= 1:
    failed_txn_component = 5
else:
    failed_txn_component = 0

# --- 8. Amount-vs-customer-average spike component (max 10 points) ---
if avg_amount_million > 0:
    amount_ratio = amount_million / avg_amount_million
else:
    amount_ratio = 0

if amount_ratio > 3:
    amount_spike_component = 10
elif amount_ratio > 2:
    amount_spike_component = 6
elif amount_ratio > 1.5:
    amount_spike_component = 3
else:
    amount_spike_component = 0

# --- 9. Daily transaction velocity component (max 5 points) ---
if daily_txn_count >= 15:
    velocity_component = 5
elif daily_txn_count >= 8:
    velocity_component = 3
else:
    velocity_component = 0

# --- Final weighted score, clamped 0-100 ---
raw_score = (
    ml_component
    + fraud_history_component
    + international_component
    + new_merchant_component
    + unusual_time_component
    + distance_component
    + failed_txn_component
    + amount_spike_component
    + velocity_component
)
weighted_risk_score = max(0, min(100, round(raw_score)))

return {
    "json": {
        **item,
        "weighted_risk_score": weighted_risk_score,
        "score_breakdown": {
            "ml_component": round(ml_component),
            "fraud_history_component": fraud_history_component,
            "international_component": international_component,
            "new_merchant_component": new_merchant_component,
            "unusual_time_component": unusual_time_component,
            "distance_component": distance_component,
            "failed_txn_component": failed_txn_component,
            "amount_spike_component": amount_spike_component,
            "velocity_component": velocity_component
        }
    }
}
```

### 2.3 Test it

Click **Test step**. Pin the Webhook's output first (pin icon) so you can retest repeatedly without resending Postman requests.

✅ **Checkpoint:** low-risk payload → `weighted_risk_score` ≈ **2**. High-risk payload → `weighted_risk_score` ≈ **98**.

---

## STEP 3 — AI Agent Node + Chat Model

### 3.1 Add the AI Agent node

Click **+** after `Risk Score Engine`, search `AI Agent`, add it.

### 3.2 Connect a Chat Model

1. Click **+** on the **Chat Model** connector.
2. Add **Anthropic Chat Model** or **OpenAI Chat Model**.
3. Create credentials with your API key, pick a model, set Temperature ~0.2–0.3.

### 3.3 Configure the prompt

1. **Prompt Type**: `Define below`.
2. **Text**:

```
Analyze this transaction and determine the fraud risk severity.

Transaction Data:
- Transaction ID: {{ $json.Transaction_ID }}
- Customer ID: {{ $json.Customer_ID }}
- Amount (millions): {{ $json.Transaction_Amount_Million }}
- Customer's Average Amount (millions): {{ $json.Avg_Transaction_Amount_Million }}
- Merchant Category: {{ $json.Merchant_Category }}
- Transaction Type: {{ $json.Transaction_Type }}
- Distance From Home (km): {{ $json.Distance_From_Home }}
- International Transaction: {{ $json.Is_International_Transaction }}
- New Merchant: {{ $json.Is_New_Merchant }}
- Unusual Time Transaction: {{ $json.Unusual_Time_Transaction }}
- Recent Failed Transactions: {{ $json.Failed_Transaction_Count }}
- Previous Fraud Count: {{ $json.Previous_Fraud_Count }}
- Daily Transaction Count: {{ $json.Daily_Transaction_Count }}
- ML Model Score: {{ $json.ml_scorel }}
- Deterministic Weighted Risk Score: {{ $json.weighted_risk_score }} / 100
- Score Breakdown: {{ JSON.stringify($json.score_breakdown) }}
```

3. **Options** → **Add Option** → **System Message**:

```
You are a Fraud Triage Analyst supporting a Security Operations Center (SOC).

You will be given a transaction's raw data along with a deterministic weighted_risk_score (0-100) that was already calculated by a rules-based scoring engine before you were called. You are not calculating the score — you are interpreting it.

Your job, for every transaction:
1. Review the transaction data and the weighted_risk_score.
2. Use your general knowledge of common fraud patterns (velocity abuse, geo-mismatch, account takeover indicators, high-value transactions from new/low-tenure accounts, multiple simultaneous rule flags, etc.) to sanity-check and add context to the deterministic score.
3. Assign exactly one severity level: LOW, MEDIUM, HIGH, or CRITICAL. Use this scale as your primary guide:
   - weighted_risk_score 0-24  -> LOW
   - weighted_risk_score 25-49 -> MEDIUM
   - weighted_risk_score 50-74 -> HIGH
   - weighted_risk_score 75-100 -> CRITICAL
   You may deviate slightly if the transaction context clearly warrants it, but if you deviate, say so explicitly in escalation_reason.
4. Write a one-sentence summary of the case.
5. Write a concise escalation_reason explaining specifically why this severity was assigned — reference the actual signals (distance, prior fraud, flags), don't just restate the severity.
6. Write a recommended_action a SOC analyst could act on immediately.

Hard rules:
- Do NOT invent transaction data that was not provided to you.
- Do NOT rely on any external tools, browsing, or document retrieval — you have none available, and none are needed. Base your judgment only on the data given and your own pretrained knowledge of fraud patterns.
- Always return your answer in the exact structured format requested by the output parser. Do not add commentary outside that format.
```

### 3.4 Test it

**Test step** — expect prose (not JSON yet) that references your actual numbers. That's expected; Step 4 enforces the JSON shape.

✅ **Checkpoint:** reasoning specifically mentions real values from the payload (e.g. "800km from home" or "3 prior fraud cases"), not generic filler.

---

## STEP 4 — Structured Output Parser

### 4.1 Enable the output parser slot

1. Open the AI Agent node → **Options** → enable **Require Specific Output Format**.
2. A new **Output Parser** connector appears.

### 4.2 Add the Structured Output Parser

1. Click **+** on **Output Parser**, add `Structured Output Parser`.
2. **Schema Type**: `Define using JSON Schema`.
3. Paste:

```json
{
  "type": "object",
  "properties": {
    "severity": {
      "type": "string",
      "enum": ["LOW", "MEDIUM", "HIGH", "CRITICAL"],
      "description": "The assessed fraud risk severity level"
    },
    "summary": {
      "type": "string",
      "description": "A one-sentence summary of the case"
    },
    "escalation_reason": {
      "type": "string",
      "description": "Why the case was marked at this severity"
    },
    "recommended_action": {
      "type": "string",
      "description": "Next steps for the SOC team"
    }
  },
  "required": ["severity", "summary", "escalation_reason", "recommended_action"]
}
```

### 4.3 Test it

**Test step** on the AI Agent. Output should now be:

```json
{
  "output": {
    "severity": "CRITICAL",
    "summary": "...",
    "escalation_reason": "...",
    "recommended_action": "..."
  }
}
```

Remember: this is the **only** thing on the item after this node — none of the original transaction fields survive here. That's exactly what Step 5 fixes.

✅ **Checkpoint:** low-risk payload → `severity: "LOW"`. High-risk payload → `severity: "CRITICAL"`.

---

## STEP 5 — Merge, Prepare Full Record, Routing, and Logging

### 5.1 Add the Merge node

`Prepare Full Record` (next step) needs data from **two** upstream nodes at once — `Risk Score Engine`'s transaction + score, and the AI Agent's verdict. This n8n instance's Python can't reach back to a second node by name (that's what caused the `name '_' is not defined` error), so a Merge node does that job instead — it's a core n8n node, nothing to do with Python, and very reliable.

1. Click **+** on the **Risk Score Engine** node's output — the *same* dot that already connects to the AI Agent — and drag a **second**, independent connection from it. Search `Merge`, add it. (You now have two lines leaving `Risk Score Engine`: one to AI Agent as before, one new one to Merge.)
2. Also connect the **AI Agent** node's output into this same Merge node (its other input).
3. Open the Merge node. **Mode**: `Combine`. **Combine By**: `Position`.
4. Make sure **Input 1** is fed by the **AI Agent** and **Input 2** is fed by **Risk Score Engine** — if they're swapped, drag the connection lines to the other input slot, or just swap which field you read from in the code below to match.

Since this workflow always carries exactly one transaction through at a time, "Position" (matching input 1's 1st item with input 2's 1st item) is all you need — no matching key required.

5. **Test step** — you should see one item that has *both* the full transaction fields *and* an `output` key with the AI's verdict nested inside it, sitting together for the first time since the AI Agent.

✅ **Checkpoint:** the merged item has `Transaction_ID`, `weighted_risk_score`, `score_breakdown`, **and** `output.severity` all present on the same item.

### 5.2 Add the "Prepare Full Record" node

1. Click **+** on the Merge node's output, search `Code`, add it.
2. Rename it (double-click the title) to `Prepare Full Record` — don't leave it as the auto-generated `Code in Python1`, since that default name is easy to lose track of later.
3. **Language**: `Python`. **Mode**: `Run Once for Each Item`.
4. Paste:

```python
# Runs once per item, after the Merge node has combined the AI Agent's
# verdict with the original transaction + deterministic score. This n8n
# instance's Python only exposes _item/_items — no cross-node referencing —
# so by design, everything this code needs is already on the current item.

item = _item['json']
verdict = item.get('output', {})
breakdown = item.get('score_breakdown', {}) or {}

record = {
    "transaction_id": item.get('Transaction_ID'),
    "customer_id": item.get('Customer_ID'),
    "merchant_id": item.get('Merchant_ID'),
    "merchant_category": item.get('Merchant_Category'),
    "transaction_type": item.get('Transaction_Type'),
    "transaction_amount_million": item.get('Transaction_Amount_Million'),
    "transaction_date": item.get('Transaction_Date'),
    "transaction_time": item.get('Transaction_Time'),
    "transaction_location": item.get('Transaction_Location'),
    "customer_home_location": item.get('Customer_Home_Location'),
    "distance_from_home": item.get('Distance_From_Home'),
    "is_international_transaction": item.get('Is_International_Transaction'),
    "is_new_merchant": item.get('Is_New_Merchant'),
    "failed_transaction_count": item.get('Failed_Transaction_Count'),
    "unusual_time_transaction": item.get('Unusual_Time_Transaction'),
    "previous_fraud_count": item.get('Previous_Fraud_Count'),

    # deterministic score
    "weighted_risk_score": item.get('weighted_risk_score'),
    "score_ml_component": breakdown.get('ml_component'),
    "score_fraud_history_component": breakdown.get('fraud_history_component'),
    "score_international_component": breakdown.get('international_component'),
    "score_new_merchant_component": breakdown.get('new_merchant_component'),
    "score_unusual_time_component": breakdown.get('unusual_time_component'),
    "score_distance_component": breakdown.get('distance_component'),
    "score_failed_txn_component": breakdown.get('failed_txn_component'),
    "score_amount_spike_component": breakdown.get('amount_spike_component'),
    "score_velocity_component": breakdown.get('velocity_component'),

    # AI Agent verdict
    "severity": verdict.get('severity'),
    "summary": verdict.get('summary'),
    "escalation_reason": verdict.get('escalation_reason'),
    "recommended_action": verdict.get('recommended_action')
}

return {
    "json": record
}
```

5. **Test step** — you should get one flat object, ~25 fields, no nesting, `severity` sitting right at the top level as `$json.severity` (not `$json.output.severity` anymore).

✅ **Checkpoint:** every field is populated (nothing `None`/`null` that shouldn't be), and `weighted_risk_score` matches what the Code node produced. If you instead get a `KeyError` or everything comes back `None`, double-check Merge's Input 1/Input 2 assignment from 5.1 — if they're swapped, `item.get('output')` and the transaction fields will look for data from the wrong side.

### 5.3 Add the Switch node

1. Click **+** on **Prepare Full Record**'s output, search `Switch`, add it.
2. **Mode**: `Rules`.
3. **Rule 1**: `{{ $json.severity }}` is equal to `CRITICAL` → Output `0`, rename `Escalate_SOC`.
4. **Rule 2**: `{{ $json.severity }}` is equal to `HIGH` → Output `0` / `Escalate_SOC` (same index).
5. **Fallback Output**: rename `No_Escalation`. Leave unconnected.

### 5.4 Add the HTTP Request node (SOC webhook)

1. Click **+** on Switch's `Escalate_SOC` output, search `HTTP Request`, add it.
2. **Method**: `POST`. **URL**: your SOC escalation endpoint (a webhook.site URL while testing).
3. **Send Body**: on. **Body Content Type**: `JSON`. **Specify Body**: `Using JSON`.
4. Body expression — just:

```
{{ $json }}
```

Since `Prepare Full Record` already built the exact shape, and Switch doesn't alter the item, this forwards the whole flat record as-is.

### 5.5 Add the Google Sheets / Excel logging node

1. Click back on **Prepare Full Record**'s output dot — drag a **second**, independent connection — search `Google Sheets` (or `Microsoft Excel 365`), add it.
2. Credentials: sign in, authorize.
3. **Operation**: `Append Row`.
4. Pick your Spreadsheet/Sheet (create one first with matching header columns).
5. **Mapping Mode**: `Map Each Column Manually`. Every column maps straight to the flat record — no nesting, no cross-node references needed here at all:

| Column | Expression |
|---|---|
| transaction_id | `{{ $json.transaction_id }}` |
| customer_id | `{{ $json.customer_id }}` |
| merchant_category | `{{ $json.merchant_category }}` |
| transaction_amount_million | `{{ $json.transaction_amount_million }}` |
| distance_from_home | `{{ $json.distance_from_home }}` |
| is_international_transaction | `{{ $json.is_international_transaction }}` |
| previous_fraud_count | `{{ $json.previous_fraud_count }}` |
| weighted_risk_score | `{{ $json.weighted_risk_score }}` |
| severity | `{{ $json.severity }}` |
| summary | `{{ $json.summary }}` |
| escalation_reason | `{{ $json.escalation_reason }}` |
| recommended_action | `{{ $json.recommended_action }}` |
| logged_at | `{{ $now.toISO() }}` |

(Add more columns from the flat record as you like — every field from Step 5.2 is available the same way.)

### 5.6 Test it

1. **Test step** the Switch node with the high-risk payload pinned — confirm it exits on `Escalate_SOC`.
2. **Test step** the HTTP Request node — check your SOC test endpoint, the full flat record should land there.
3. Switch to the low-risk pinned payload, **Test step** Switch again — confirm it now exits on `No_Escalation`.
4. **Test step** the Sheets node for both payloads — check the actual spreadsheet, two new rows either way.

✅ **Checkpoint:** high-risk → row in the sheet AND a POST on your test endpoint. Low-risk → row in the sheet, nothing on the test endpoint.

---

## STEP 6 — End-to-End Test

1. Unpin the Webhook node.
2. Click **Test workflow**.
3. Send the high-risk payload via Postman.
4. Watch the canvas light up: Webhook → Risk Score Engine → AI Agent (takes a couple seconds) → Merge → Prepare Full Record → Switch → HTTP Request + Sheets.
5. Check each node's output:
   - **Risk Score Engine**: `weighted_risk_score` ≈ 98.
   - **AI Agent**: `output.severity` = `CRITICAL`.
   - **Prepare Full Record**: flat record, `severity` = `CRITICAL`, all transaction fields present.
   - **Switch**: routed to `Escalate_SOC`.
   - **HTTP Request**: 200 from your test endpoint, full record in the body.
   - **Sheets**: new row, all columns populated.
6. Repeat with the low-risk payload: sheet gets a row, test endpoint gets nothing, Switch shows `No_Escalation`.
7. Once both behave correctly, **Save**, then **Activate** the workflow to switch from Test URL to Production URL.

### Quick troubleshooting reference

| Symptom | Likely cause |
|---|---|
| `Risk Score Engine` errors on a missing field | Payload doesn't match the expected schema — check your Postman body |
| AI Agent output is prose, not JSON | Structured Output Parser not connected, or "Require Specific Output Format" is off |
| `Prepare Full Record` shows `None` for transaction or verdict fields | Merge node's Input 1 / Input 2 are swapped, or one of the two connections from Step 5.1 didn't get made — check both lines land on Merge and check which input each comes from |
| `name '_input' is not defined`, `name '_json' is not defined`, `name '_' is not defined` | You're using a helper (`_input`, `_json`, `_node`, `_('NodeName')`) that this n8n instance's Python runner doesn't support — it only has `_item` and `_items`. Any node needing another node's data needs a Merge node feeding it first, not a Python cross-reference |
| Switch: nothing matches, everything falls through | Confirm you're testing `$json.severity` (post–Prepare Full Record), not `$json.output.severity` |
| HTTP Request never fires for a HIGH case | Switch rule uses `is equal to` against the exact string `HIGH` (case-sensitive) |
| Nothing happens after Test workflow | You're POSTing to the Production URL instead of the Test URL |

---

## What Phase 1 deliberately does NOT include

No Vector Store, no RAG, no external Tool nodes on the Agent, no long-term Memory. The AI Agent reasons purely from the transaction JSON plus its own pretrained knowledge of fraud patterns, on every call. See the README's Roadmap section for the planned Phase 2 additions (fraud pattern RAG, case similarity search) that build on top of this foundation.
