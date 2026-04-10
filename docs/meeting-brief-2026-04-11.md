# Zindi Data Prep Agent - Meeting Brief
**Date:** 2026-04-11 | **Prepared by:** Agarwal | **Goal:** Align on approach, get answers to open questions

---

## What We Did

Researched how Zindi competitions are structured today and designed a proposal for an AI agent that helps competition designers prepare competitions faster and more consistently.

**Research:**
- Browsed and analyzed **20 live/completed competitions** on zindi.africa
- Reviewed **3 sample sponsor briefs** with raw data (Rhea, TAHMO, Farm to Feed)
- Cross-referenced briefs against their **live competitions** to see the before/after

**Deliverables ready for review:**
- Full design spec: `docs/superpowers/specs/2026-04-08-zindi-data-prep-agent-design.md`
- Competition analysis: `docs/competition-analysis.md`

---

## Key Findings

### 1. Every competition follows the same structure, but with needless variation

All 20 competitions have the same core files (Train.csv, Test.csv, SampleSubmission.csv), the same rules (90%+ identical text), and the same general flow. But naming, formatting, and documentation quality vary competition to competition.

| What | The Variation |
|------|--------------|
| Variable definitions | Sometimes CSV, sometimes PDF, sometimes DOCX, sometimes missing |
| Starter notebooks | 10+ different file names across competitions |
| Data descriptions | Some are thorough, some are a sentence |
| Rules text | Copy-pasted with minor errors and inconsistencies |

**Opportunity:** An agent can standardize all of this automatically.

### 2. The sample briefs show three different starting points

| Sponsor | What they gave us | What became the competition |
|---------|------------------|---------------------------|
| **Rhea** | Defined challenge + data | [Soil Nutrient Prediction](https://zindi.africa/competitions/rhea-soil-nutrient-prediction-challenge) (616 participants) |
| **TAHMO** | Detailed technical brief + data | [Solar Radiation Prediction](https://zindi.africa/competitions/tahmo-incoming-solar-radiation-prediction-challenge) (513, currently live) |
| **Farm to Feed** | Vague brief, no data, "can we talk?" | [Shopping Basket Recommendation](https://zindi.africa/competitions/farm-to-feed-shopping-basket-recommendation-challenge) (749 participants) |

Farm to Feed is the most interesting: their brief talked about forecasting, perishability routing, and CV grading. The actual competition was a shopping basket recommender. Someone on the team scoped that. The agent should help with this scoping step too.

### 3. Competitions are getting more complex

All 3 sample competitions used multi-metric or multi-target evaluation:

- **Rhea:** 13 target columns, weighted RMSE with per-nutrient weights
- **TAHMO:** MBE (70%) + RMSE (30%), duplicate target columns
- **Farm to Feed:** AUC (50%) + MAE (50%), mixing classification and regression in one submission

This complexity makes the SampleSubmission.csv format tricky to get right. The agent can generate it correctly every time.

### 4. Data quality issues exist in the raw data

The iSDA soil metadata file (provided by Rhea) has latitude and longitude descriptions literally swapped. The agent should catch things like this before they end up in a live competition.

---

## The Proposal: 6 Skills

The agent is built as 6 modular Claude Code skills. The competition designer invokes each one as needed. Each skill uses AI for reasoning and human interaction, plus pre-built Python scripts for repeatable data operations.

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

Each skill is independent. A designer can run just `/zindi-split` if they already cleaned the data themselves. State is tracked in a `zindi-project.yaml` file that each skill reads and writes.

**What the designer gets at the end:**
- `Train.csv`, `Test.csv`, `SampleSubmission.csv`
- `VariableDefinitions.csv` (always CSV, always standardized)
- `CompetitionBrief.md` (full Info tab content)
- `StarterNotebook.ipynb`
- `test_answers.csv` (for server-side scoring)
- Quality check report

---

## What We Can Standardize

| Area | Today | With the Agent |
|------|-------|---------------|
| Variable definitions | CSV, PDF, or DOCX | Always `VariableDefinitions.csv` |
| Starter notebooks | 10+ naming patterns | Always `StarterNotebook.ipynb` |
| File naming | Train vs Training_Data vs train | Always `Train.csv`, `Test.csv` |
| Rules section | Manual copy-paste | Template with only custom fields filled |
| Submission format docs | Often confusing | Auto-generated with examples |
| Data descriptions | Wildly inconsistent | Generated from data profile |

---

## Discussion Questions

These are the questions I need the team's input on to move forward:

### How the platform works (for the engineering side)

1. **Are file names enforced?** Does the upload system require Train.csv/Test.csv/SampleSubmission.csv, or are these just conventions?

2. **How is scoring configured?** When uploading a competition, how do you set up the evaluation metric? Is there a form, config file, or API?

3. **How is the public/private split configured?** We saw 20/80, 30/70, and 50/50 across the 3 sample competitions. Is this set at upload time?

4. **Is there an upload API?** Or is it all manual through an admin interface?

### How competitions are designed today (for the design side)

5. **How do sponsors submit briefs?** The 3 samples came as PDF and DOCX with very different levels of detail. Is there a standard intake form, or is it ad-hoc?

6. **Who scopes vague briefs?** Farm to Feed came with "can we have a conversation?" and ended up as a shopping basket recommender. Who does that scoping today? How much should the agent help vs. flag for a human?

7. **What are the immutable rules?** We found that 90%+ of the rules text is identical across competitions. Can you confirm which parts never change? That lets us auto-generate almost everything.

8. **What makes a good competition?** Is there an internal quality checklist or review process? This would calibrate the review skill.

9. **How complete should starter notebooks be?** The 12 we analyzed ranged from minimal data loading to full baseline models with submission code. What's the target?

### Scope and priorities

10. **Should we start with Rhea as the test case?** We have the raw data, the brief, and the live competition to compare against. We could prototype the agent, run it on the Rhea data, and compare output to what was actually published.

11. **v1 scope: traditional ML only?** The proposal focuses on tabular ML competitions (classification, regression, time-series). LLM, agentic, and CV competitions would come later. Does this priority make sense?

12. **External data rules:** TAHMO allows participants to use freely available satellite data. How common is this? Should the rules template have a toggle for it?

---

## Next Steps (pending discussion)

1. Get answers to the questions above
2. Update the design spec based on team input
3. Prototype `/zindi-ingest` using the Rhea sample data as the test case
4. Compare agent output against the live Rhea competition
5. Iterate on the remaining skills

---

*Full design spec and competition analysis are in the repo for anyone who wants to go deeper.*
