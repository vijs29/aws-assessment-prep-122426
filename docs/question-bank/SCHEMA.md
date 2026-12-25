# Cloud question bank: data schema

Written 2026-12-25 from the final data (`bank.json`, schema_version 1). If this file and `bank.json` ever differ, `bank.json` is right.

## Files in this folder
- `bank.json`: all 500 questions (CL-0001 to CL-0500). The source of truth.
- `batchNN.json`: only `batch01.json` exists as a separate structured file. Batches 2 to 20 are inside `bank.json`.
- `batchNN-questions.md` and `batchNN-answers.md` (NN = 01 to 20): readable files built from `bank.json`. Do not edit by hand.
- `METHODOLOGY.md`: the public method text.

## Top level of `bank.json`
- `bank`: "cloud-interview-practice"
- `schema_version`: 1
- `rating_scale`: "1 = very ineffective, 5 = very effective"
- `questions`: list of 500 questions, in id order. Batch n holds ids CL-(25n-24) to CL-(25n).

## Fields in every question
| Field | Type | Notes |
|---|---|---|
| `id` | string | "CL-0001" to "CL-0500", unique |
| `area` | string | One of: Cloud Computing (275), Information Security (125), Technical Communication (50), Workstyles (50) |
| `topic` | string | Free text, short. 494 different values, so it is NOT a controlled list |
| `type` | string | ranking (175), single (150), rating (125), short (50) |
| `difficulty` | integer | 1 to 3 today (1: 39, 2: 390, 3: 71). A 1 to 9 level, like the packs, is planned and is not in the data yet |
| `intent` | string | One of 19 values: the architectural intents (for example Security First 101, Governance & Scale 62, Availability & Resilience 51, Customer communication 51, Cost Optimization 45, Hybrid & Migration 42, Deployment & Change 38, Scalability & Elasticity 33, Data Strategy 27) and, for Workstyles, the trait (Ownership, Composure, Initiative and others) |
| `tags` | list of strings | Free text, lower case, 755 different values, so it is NOT a controlled list |
| `stem` | string | The scenario. Always starts with "You are a ..." and states the reader's role |
| `answer` | object | Shape depends on `type`, see below |
| `rationale` | string | The reasoning. Says where a point is judgment and not an AWS statement |
| `sources` | list of objects | Each has `title` and `url` (AWS pages only). Empty list in 93 questions: judgment questions in Technical Communication and Workstyles |

## Fields that depend on `type`
- **ranking**: `options` = list of 3 to 6 objects `{key, text}`. `answer` = `{"order": [keys, best or first to worst or last], "firm": optional text saying which part of the order is certain}`. The `firm` text is present in 85 of the 175.
- **single**: `options` = exactly 4 objects `{key, text}` (A to D). `answer` = `{"key": "B"}`.
- **rating**: `action` = the proposed action or reply, as text. `answer` = `{"best": 1 to 5, "tolerance": 0 or 1}`. Accepted scores are best minus tolerance to best plus tolerance, kept inside 1 to 5.
- **short**: no options. `answer` = `{"model_reply": text, "must_include": [3 to 5 points a good reply contains]}`.

## Examples (real questions, shortened to the fields)
```json
{
  "id": "CL-0019",
  "area": "Cloud Computing",
  "topic": "Migration strategy",
  "type": "single",
  "difficulty": 1,
  "intent": "Hybrid & Migration",
  "tags": [
    "7-rs",
    "relocate",
    "vmware"
  ],
  "answer": {
    "key": "A"
  }
}
```
```json
{
  "id": "CL-0002",
  "area": "Information Security",
  "topic": "Compromised access key",
  "type": "rating",
  "answer": {
    "best": 4,
    "tolerance": 1
  }
}
```

## For matching with the Case Library
- There is no controlled topic field. `topic` and `tags` are free text, so matching a case's main topic to a question needs a mapping table that someone writes and checks. Matching on equal words would miss most pairs and could pair the wrong ones.
- The most stable fields for grouping are `area` (4 values) and `intent` (19 values).
- Customer and people names in stems are invented. Stems may name products and vendors (for example AWS services, GitHub, CrowdStrike) where a fact depends on them.

## Rules that stay true
- Every Cloud Computing and Information Security question lists the AWS pages its facts come from.
- Rule followed from now on: ids never change. A fixed question keeps its id.
- Checked against AWS documentation on 2026-12-25. AWS changes often, so re-check before reuse after about a year.
