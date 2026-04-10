# Zindi Foundry Agent — Research Handoff
**Date:** 2026-04-11
**Status:** Research and design complete. Awaiting team input from Friday meeting before prototyping begins.

---

## What This Project Is

An AI agent that helps Zindi competition designers turn sponsor briefs and raw data into ready-to-upload competition packages. The agent is built as a set of Claude Code skills. The designer invokes each skill from their terminal as needed.

**Name:** Zindi Foundry Agent
**v1 scope:** CSV-based classification and regression competitions only. Image, text, and audio competitions are out of scope for now.

---

## What Was Done in This Session

1. **Browsed 20 live/completed competitions** on zindi.africa — looking for structural patterns, naming conventions, common rules text, starter notebook quality
2. **Reviewed 3 sponsor briefs** with raw data (Rhea, TAHMO, Farm to Feed)
3. **Cross-referenced all 3 briefs against their live competitions** — all 3 became live, giving us before/after comparisons
4. **Wrote a full design spec** at `docs/superpowers/specs/2026-04-08-zindi-data-prep-agent-design.md`
5. **Wrote a competition analysis** at `docs/competition-analysis.md`
6. **Created a meeting brief** (HTML) at `docs/meeting-brief-2026-04-11.html` for the Friday team discussion

---

## Key Findings

### Competitions are structurally identical but inconsistently executed
All 20 competitions have the same core shape: Train.csv, Test.csv, SampleSubmission.csv, rules, variable definitions, starter notebook. But every one of those is done slightly differently — different file names, different formats for variable definitions (CSV, PDF, DOCX, or missing), 10+ starter notebook naming patterns, copy-pasted rules with minor errors. 90%+ of rules text is identical across all 20.

### The three sample briefs span the full range of sponsor readiness

| Sponsor | What they gave us | What it became | Participants |
|---------|------------------|----------------|-------------|
| **Rhea** | Defined challenge + raw data | [Soil Nutrient Prediction](https://zindi.africa/competitions/rhea-soil-nutrient-prediction-challenge) | 616 |
| **TAHMO** | Detailed technical brief + 40 station CSV files | [Solar Radiation Prediction](https://zindi.africa/competitions/tahmo-incoming-solar-radiation-prediction-challenge) | 513 (live) |
| **Farm to Feed** | Vague 2-page brief, no data, "can we have a conversation?" | [Shopping Basket Recommendation](https://zindi.africa/competitions/farm-to-feed-shopping-basket-recommendation-challenge) | 749 |

**Farm to Feed is the most instructive case.** The brief mentioned forecasting, perishability routing, and computer vision grading of produce. The actual competition was a shopping basket recommender — a completely different domain. Someone on the team made that creative scoping leap. The agent needs to support this step explicitly.

### All 3 competitions use multi-metric or multi-target evaluation
This makes the SampleSubmission.csv format non-trivial to get right.

| Competition | Metric | Submission format | Pub/Priv split |
|------------|--------|------------------|----------------|
| Rhea | Weighted RMSE across 13 nutrients | ID + 13 `Target_` columns | 20/80 |
| TAHMO | MBE (70%) + RMSE (30%) | ID + TargetMBE + TargetRMSE (identical values submitted twice) | 50/50 |
| Farm to Feed | AUC (50%) + MAE (50%) | ID + 4 targets (probability + quantity, 1-week + 2-week) | 20/80 |

### Data quality issue in raw data
The iSDA soil metadata file (provided by Rhea) has latitude and longitude **descriptions literally swapped** — the column named `longitude` is described as "Latitude of soil sampling location" and vice versa. The column names themselves appear correct; only the descriptions in the metadata file are wrong. The agent should catch this class of issue automatically.

---

## The Proposal: 6 Skills

```
Sponsor brief + raw data
        |
        v
  /zindi-ingest .... Understand the data, assess fitness, scope the challenge
        |
        v
  /zindi-clean ..... Clean the data, fix quality issues, handle PII
        |
        v
  /zindi-split ..... Create train/test splits, generate SampleSubmission.csv
        |
        v
  /zindi-brief ..... Write competition description, rules, variable definitions
        |
        v
  /zindi-notebook .. Generate starter notebook with baseline model
        |
        v
  /zindi-review .... Final quality check before upload
        |
        v
  Ready-to-upload competition package
```

Each skill is independent — a designer can run just `/zindi-split` if they already cleaned the data. State is tracked in a `zindi-project.yaml` file that each skill reads and writes.

### Skill anatomy
Each skill is a folder:
```
skills/zindi-ingest/
  SKILL.md                ← step-by-step instructions Claude follows
  references/
    brief_parser.py       ← reads PDF and DOCX briefs, extracts text
    profiler.py           ← analyzes CSV structure, detects types, flags issues
```

### Output from a complete run
- `Train.csv`, `Test.csv`, `SampleSubmission.csv` — standardized names, always
- `VariableDefinitions.csv` — data dictionary, always CSV
- `CompetitionBrief.md` — full Info tab content ready to paste
- `StarterNotebook.ipynb` — baseline notebook for participants
- `test_answers.csv` — ground truth for server-side scoring (private)
- `review_report.md` — quality check results

---

## What Can Be Standardized

| Area | Today | With the Agent |
|------|-------|----------------|
| Variable definitions | CSV, PDF, or DOCX | Always `VariableDefinitions.csv` |
| Starter notebooks | 10+ naming patterns | Always `StarterNotebook.ipynb` |
| File naming | Train vs Training_Data vs train | Always `Train.csv`, `Test.csv` |
| Rules section | Manual copy-paste | Template with only custom fields filled |
| Submission format | Often confusing | Auto-generated with examples |
| Data descriptions | Wildly inconsistent | Generated from data profile |

---

## Open Questions (Pending Friday Meeting)

These need answers from the Zindi team before prototyping can begin:

1. **How does a competition actually get made today?** Walk through the steps from brief to upload — who does what, how long it takes, where the back-and-forth with sponsors happens.

2. **Who scopes the challenge when the brief is vague?** Farm to Feed went from a vague brief to a completely different domain. How much should the agent help with this vs. flag for a human?

3. **How is scoring and the public/private split configured on the platform?** Is it a form, config file, or API? The split varied across competitions (20/80, 50/50, 30/70) — is that intentional or a default?

4. **What are the immutable rules?** 90% of rules text is identical across all 20 competitions. Confirming which parts never change lets the agent auto-generate almost everything.

5. **What is the right v1 scope?** All three sample briefs are CSV-based regression/classification. Does tabular ML first make sense, or is there a competition type that should be prioritized?

---

## Sample Data Available

All raw data is under `sample-brief/data/Raw - from Client/`:

| File | Rows | Columns | Notes |
|------|------|---------|-------|
| `Rhea_soil_nutrients.csv` | 1,143 | 17 | Training data — Sample_ID, Lat, Lon, Depth_cm + 13 nutrients |
| `Rhea_additional_test_dataset.csv` | 513 | 17 | Test data |
| `iSDA_soil_data.csv` | 49,224 | 24 | External reference dataset (has BOM marker) |
| `Rhea_soil_nutrients_metadata.csv` | — | 3 | Column descriptions for Rhea data |
| `iSDA_soil_metadata.csv` | — | 3 | Column descriptions — lat/lon descriptions swapped |

TAHMO station data is under `sample-brief/data/stations/` — 40 CSV files (~35K rows each at 15-min intervals), columns: timestamp, precipitation, radiation, relative humidity, temperature.

Sponsor briefs:
- `sample-brief/Partners_brief.pdf` — Rhea brief
- `sample-brief/Partners_brief_Farm_to_Feed.pdf` — Farm to Feed brief
- `sample-brief/Intro_Challenge_TAHMO.docx` — TAHMO technical brief
- `sample-brief/Soil_Datasets_Data_Description.docx` — variable metadata (contains the lat/lon swap)

---

## Recommended Next Steps

1. Run the Friday meeting, collect answers to the 5 open questions above
2. Update the design spec (`docs/superpowers/specs/2026-04-08-zindi-data-prep-agent-design.md`) based on team input
3. Prototype `/zindi-ingest` using the Rhea data as the test case — we have the raw brief, the raw data, and the live competition to compare against
4. Compare the agent's output against what was actually published for Rhea
5. Iterate on remaining skills in order

**Rhea is the right starting point for the prototype.** It has a well-defined brief, structured raw data, and a live competition to validate against. TAHMO is also a good candidate (still live, can check exact submission format). Farm to Feed is useful for testing the scoping step specifically.

---

## Key Files in the Repo

| Path | What it is |
|------|-----------|
| `docs/superpowers/specs/2026-04-08-zindi-data-prep-agent-design.md` | Full design spec (544 lines) — architecture, skill specs, YAML schema, open questions |
| `docs/competition-analysis.md` | Analysis of 20 competitions |
| `docs/meeting-brief-2026-04-11.html` | Interactive HTML for Friday's meeting |
| `docs/meeting-brief-2026-04-11.md` | Markdown version of the meeting brief |
| `sample-brief/` | All 3 sponsor briefs + raw data |
