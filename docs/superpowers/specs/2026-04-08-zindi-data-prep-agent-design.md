# Zindi Data Prep Agent - Design Spec

**Date:** 2026-04-08
**Status:** Draft - for team review on 2026-04-11
**Research basis:** 20 competitions analyzed (see `docs/competition-analysis.md`), 3 sample sponsor briefs with raw data reviewed (see `sample-brief/`)

## Problem

Zindi competition designers manually prepare every competition: cleaning raw sponsor data, creating train/test splits, writing competition briefs, choosing metrics, building starter notebooks, and assembling data dictionaries. This process is time-consuming, error-prone, and inconsistent across competitions. File naming, variable definition formats, and documentation quality vary widely.

## Solution

A modular AI agent built on Claude Code that guides competition designers through each phase of competition preparation. The agent uses Claude Code skills for orchestration and reasoning, with pre-built Python utilities for standardized data operations.

## User

A Zindi competition designer who receives raw data plus a sponsor brief and needs to produce a ready-to-upload competition package.

## Sample Data Validation

Three real sponsor briefs with raw data were reviewed to validate the design (see `sample-brief/`):

| Brief | Sponsor | Stage | Data | Competition Type |
|-------|---------|-------|------|-----------------|
| `Partners_brief.pdf` | Rhea Soil Health (Kenya) | Challenge defined, data provided | 4 CSVs + 2 metadata files (~51K rows total) | Multi-target regression (13 nutrient targets) |
| `Intro_Challenge_TAHMO.docx` | TAHMO (weather stations) | Challenge defined, data provided | 40 station CSVs (15-min intervals, ~35K rows each) | Time series / physics-informed ML |
| `Partners_brief_Farm_to_Feed.pdf` | Farm to Feed (Kenya) | No challenge defined, no data | None | Needs scoping first |

All three briefs became live competitions, giving us full before/after validation:

| Brief | Live Competition | Status | Participants | Pub/Priv Split |
|-------|-----------------|--------|-------------|----------------|
| Rhea | [Soil Nutrient Prediction](https://zindi.africa/competitions/rhea-soil-nutrient-prediction-challenge) | Completed (Mar 2026) | 616 | 20/80 |
| TAHMO | [Solar Radiation Prediction](https://zindi.africa/competitions/tahmo-incoming-solar-radiation-prediction-challenge) | Live (closes May 2026) | 513 | 50/50 |
| Farm to Feed | [Shopping Basket Recommendation](https://zindi.africa/competitions/farm-to-feed-shopping-basket-recommendation-challenge) | Completed (Jan 2026) | 749 | 20/80 |

### Key Findings from Sample Briefs

**Sponsors arrive at different stages.** Farm to Feed had no challenge and no data, just an AI strategy document saying "can we have a conversation about which would suit the hackathon best?" The Zindi team ultimately scoped it as a shopping basket recommendation challenge, a completely different domain than the sponsor's brief suggested (which discussed forecasting, perishability routing, and CV grading). This confirms that challenge scoping is a real, creative part of the workflow. The agent's `/zindi-ingest` skill needs to handle this scoping stage, not just data assessment.

**Brief formats vary.** Sponsor briefs arrive as PDF (Rhea, Farm to Feed) or DOCX (TAHMO). The TAHMO brief is technical and detailed (includes physics background, sensor specs, external data links). The Rhea brief is business-oriented. The agent must parse both formats and extract the relevant challenge definition regardless of writing style.

**Raw data quality issues are real.** The iSDA soil metadata file has latitude and longitude descriptions swapped (the `longitude` column is described as "Latitude of soil sampling location" and vice versa). The Rhea test dataset exists in two variants (with and without dates). These are exactly the kinds of issues `/zindi-clean` should catch.

**Multi-file, multi-source datasets are common.** Rhea's data includes proprietary lab samples (1,143 rows), external iSDA reference data (49K rows), and a separate test set (513 rows). TAHMO has 40 separate station files plus metadata. The agent needs to handle datasets that aren't a single CSV.

**All three competitions used multi-metric or multi-target evaluation.** The submission formats are diverse:
- Rhea: ID + 13 `Target_` columns (one per nutrient), weighted RMSE with per-target weights
- TAHMO: ID + `TargetMBE` + `TargetRMSE` (duplicate values, standard multi-metric pattern), weighted 70/30
- Farm to Feed: ID + 4 target columns mixing classification and regression (`Target_purchase_next_1w`, `Target_qty_next_1w`, `Target_purchase_next_2w`, `Target_qty_next_2w`), AUC(50%) + MAE(50%)

Farm to Feed is particularly interesting because it's a mixed problem type: classification (purchase probability scored by AUC) and regression (quantity scored by MAE) in the same submission. This stretches our `problem_type` taxonomy beyond simple categories.

**TAHMO allows external data.** The rules specify participants may use "datasets that are freely and operationally available, such as satellite data." This is a rules variation the agent should be able to configure.

## Scope

**In scope (v1):** Traditional ML competitions (classification, regression, time-series forecasting) with automated server-side scoring and tabular data.

**Future scope:** LLM/prompt engineering challenges, agentic competitions, object detection/CV competitions, multi-phase competitions, competitions with external data requirements. The architecture should be extensible to these types but we are not building them in v1.

---

## Key Findings from Platform Analysis

After analyzing 20 competitions on zindi.africa, these patterns inform the design:

### What Zindi competitions always have
- `SampleSubmission.csv` - the single source of truth for submission format. Always present, always CSV.
- `Train.csv` / `Test.csv` - naming varies slightly (Training_Data.csv, TestSet.csv, etc.) but the concept is universal.
- Server-side evaluation - Zindi scores submissions internally. The agent does not need to produce an evaluation script.
- Team size of 4 (platform default).

### What varies across competitions
- **Evaluation metrics:** F1, RMSE, Log Loss, Accuracy, ROUGE, mAP, and increasingly multi-metric weighted combos (5 of 17 competitions).
- **Multi-metric submissions** require duplicate target columns in SampleSubmission.csv (e.g., `Target_RMSE, Target_MAE` with identical values). This is a platform constraint.
- **Variable definitions** come in CSV, PDF, or DOCX format with inconsistent naming (`VariableDefinitions.csv`, `data_dictionary.csv`, `variable_description.pdf`).
- **Starter notebooks** are common (12 of 17 competitions) but naming is inconsistent.
- **Data sizes** range from a few KB to 500GB+.
- **Daily submission limits:** Usually 10, sometimes 5 or 20. Total: 100-400.
- **Public/private leaderboard split** varies more than expected: 20/80 (Rhea), 30/70 (most common), 50/50 (occasional).

### What Zindi competitions do NOT have
- No `evaluate.py` in the data files (evaluation is server-side).
- No `README.md` or `README.txt` as a data file (READMEs are a code submission requirement for top finishers).

---

## Architecture

### Approach: Claude Code Skills + Python Utilities

Each phase of competition prep is a separate Claude Code skill. Skills handle the AI reasoning (understanding context, making recommendations, writing prose) and human interaction (asking the designer questions, presenting options). Pre-built Python scripts in each skill's `references/` folder handle the deterministic, repeatable data operations.

```
Designer invokes skill  -->  Skill (SKILL.md) reasons about the problem
                                    |
                                    v
                             Calls Python utility from references/
                                    |
                                    v
                             Presents results + recommendations to designer
                                    |
                                    v
                             Designer approves / adjusts
                                    |
                                    v
                             Writes output files + updates zindi-project.yaml
```

### Directory Structure

```
zindi-data-prep-agent/
  skills/
    zindi-ingest/
      SKILL.md
      references/
        profiler.py              # data profiling (stats, distributions, types)
        brief_parser.py          # extract text from PDF/DOCX sponsor briefs
        pii_scanner.py           # PII pattern detection
    zindi-clean/
      SKILL.md
      references/
        cleaners.py              # standardized cleaning operations
    zindi-split/
      SKILL.md
      references/
        splitter.py              # train/test split with leakage checks
        submission_gen.py        # SampleSubmission.csv generator (handles multi-metric and multi-target formats)
    zindi-brief/
      SKILL.md
      references/
        templates/
          competition_brief.md   # brief template matching Zindi format and tone
          rules_template.md      # standard rules with configurable fields
    zindi-notebook/
      SKILL.md
      references/
        templates/
          starter_template.ipynb # baseline starter notebook template
    zindi-review/
      SKILL.md
      references/
        validators.py            # file integrity, format, consistency checks
```

### State File: zindi-project.yaml

A YAML file in the project root tracks decisions and state across skills. Each skill reads it on start and writes to it on completion. This allows skills to run independently while still knowing what happened in prior steps.

```yaml
competition_name: "Rhea Soil Nutrient Prediction Challenge"
sponsor: "Rhea Soil Health Management Ltd"
problem_type: multi_target_regression  # regression | binary_classification | multi_class | multi_label | time_series | multi_target_regression | mixed (e.g., classification + regression in same submission)
target_variables: [Al, B, Ca, Cu, Fe, Mg, Mn, P, K, Na, S, Zn, N]
id_column: ID

# Evaluation
evaluation:
  metric: weighted_rmse            # rmse | rmsle | mae | accuracy | f1 | log_loss | auc | macro_f1 | weighted_rmse
  weights:                         # per-target weights for multi-target (must sum to 1.0)
    Ca: 0.10
    Cu: 0.10
    Fe: 0.10
    K: 0.10
    Mg: 0.10
    Mn: 0.10
    N: 0.10
    Na: 0.10
    B: 0.05
    P: 0.05
    S: 0.025
    Zn: 0.025
  submission_column_prefix: "Target_"  # columns in SampleSubmission: Target_Al, Target_B, etc.

# Competition settings (defaults based on platform analysis)
team_size: 4                       # platform default, almost always 4
submission_limit_daily: 10         # most common: 10
submission_limit_total: 300        # most common: 200-300
public_private_ratio: "30/70"      # varies: 20/80 (Rhea), 30/70 (most common), 50/50 (occasional)
data_license: "CC-BY SA 4.0"      # most common license
external_data_allowed: false       # true for TAHMO (satellite data), false for most competitions

data_files:
  - path: raw/Rhea_soil_nutrients.csv
    rows: 1143
    columns: 17
    role: training                   # training | test | reference | metadata | auxiliary
    profile_run: true
    pii_flags: []
  - path: raw/iSDA_soil_data.csv
    rows: 49224
    columns: 24
    role: reference                  # external reference dataset
    profile_run: true
    pii_flags: []
    issues: ["lat/lon descriptions swapped in metadata"]
  - path: raw/Rhea_additional_test_dataset.csv
    rows: 513
    columns: 17
    role: test
    profile_run: true
    pii_flags: []

cleaning:
  status: complete                 # pending | in_progress | complete
  operations_applied:
    - removed_duplicates: 342
    - filled_nulls: {column: income, strategy: median}

split:
  status: complete
  strategy: random                 # random | temporal | stratified
  train_rows: 8360
  test_rows: 3584
  leakage_check: passed

brief:
  status: draft

notebook:
  status: pending

review:
  status: pending
```

---

## Skill Details

### 1. /zindi-ingest - Data Ingestion & Assessment

**Purpose:** Load raw data, understand it, assess fitness for competition use.

**Inputs:**
- Raw data files in a `raw/` directory (CSV, Excel, Parquet, JSON, ZIP). May be a single file, multiple files, or many small files (e.g., 40 station CSVs).
- Sponsor brief as PDF, DOCX, or pasted text. Briefs range from detailed technical documents (TAHMO: includes physics background, sensor specs, external data links) to business-oriented overviews (Rhea) to vague requests with no defined challenge (Farm to Feed: "can we have a conversation about which would suit the hackathon best?").

**AI responsibilities:**
- Parse and understand the sponsor brief regardless of format or completeness
- If no challenge is defined (Farm to Feed pattern): help scope the challenge by analyzing the sponsor's data strategy and AI goals, then recommend a concrete competition problem
- Assess whether the data supports the proposed competition problem
- Suggest target variable(s), ID column, problem type, and evaluation metric
- Identify potential issues (insufficient data, class imbalance, temporal dependencies)
- Detect if this is a multi-target problem (e.g., Rhea: 13 nutrient columns to predict)
- Detect metadata quality issues (e.g., iSDA data had lat/lon descriptions swapped)
- Ask the designer clarifying questions

**Python utilities:**
- `profiler.py`: For each data file, compute:
  - Row/column counts, data types
  - Missing value percentages per column
  - Unique value counts, cardinality
  - Basic statistics (min/max/mean/median/std for numerics)
  - Value distributions for categoricals (top 10 values)
  - Target variable distribution analysis (skewness, class balance)
  - Detect potential join keys between files (matching column names, ID patterns)
  - Cross-file consistency checks (e.g., do column descriptions match actual column names? Are units consistent across datasets?)
  - Handle multi-file datasets: profile each file separately, then summarize relationships
  - Sample rows (first 5, random 5)
- `brief_parser.py`: Extract structured text from sponsor briefs in PDF or DOCX format. Returns plain text for Claude to reason about. Handles tables, bullet lists, and embedded formatting.
- `pii_scanner.py`: Pattern-match for emails, phone numbers, national IDs, names, addresses. Flag columns with potential PII. Optional step.

**Output:**
- `reports/data_profile.md` - human-readable data profile report
- `reports/pii_report.md` - PII scan results (if run)
- Creates initial `zindi-project.yaml`

### 2. /zindi-clean - Data Cleaning

**Purpose:** Clean raw data based on profile findings and competition requirements.

**Inputs:**
- Raw data files
- `zindi-project.yaml` (reads profile info if available)

**AI responsibilities:**
- Review data quality issues from the profile
- Recommend cleaning strategy for each issue (drop nulls vs impute, how to handle outliers, type conversions)
- Present options to the designer with trade-offs
- For multi-file datasets: recommend join strategy and key columns
- Explain what was done and why

**Python utilities:**
- `cleaners.py`: Standardized operations including:
  - Null handling (drop rows, drop columns, fill with mean/median/mode/constant)
  - Type casting (string-to-numeric, date parsing)
  - Duplicate removal
  - Outlier treatment (clip, remove, flag)
  - PII removal/anonymization (hash IDs, drop flagged columns)
  - Column renaming for consistency
  - Encoding of categorical variables (if needed for the competition format)

**Output:**
- Cleaned data files in `cleaned/` directory
- `reports/cleaning_log.md` documenting every operation applied
- Updates `zindi-project.yaml` with cleaning status

### 3. /zindi-split - Train/Test Split & Submission Format

**Purpose:** Create competition-ready train/test splits with leakage prevention and generate SampleSubmission.csv.

**Inputs:**
- Cleaned data (or raw if cleaning was skipped)
- `zindi-project.yaml` (reads target variable, problem type, evaluation config)

**AI responsibilities:**
- Recommend split strategy based on data characteristics:
  - Random split for i.i.d. data
  - Temporal split for time-series (critical: future data must not leak into training)
  - Stratified split for imbalanced classification
- Recommend split ratios (typically 70/30 or 80/20)
- Recommend public/private leaderboard split of the test set (typically 30/70)
- Assess and explain leakage risks
- Determine SampleSubmission format:
  - Standard two-column (ID + target) for single-metric
  - Duplicate target columns for multi-metric evaluation (e.g., Target_RMSE, Target_MAE)
  - Multiple target columns for multi-target problems
  - Probability columns for classification-with-probabilities

**Python utilities:**
- `splitter.py`:
  - Implement split strategies (random, temporal, stratified)
  - Leakage detection: check for ID overlap, temporal overlap, feature leakage from target-correlated columns
  - Generate Train.csv (with target), Test.csv (without target)
  - Generate private test answers file for Zindi's server-side scoring
- `submission_gen.py`:
  - Generate SampleSubmission.csv with correct format based on evaluation config
  - Handle multi-metric duplicate columns
  - Handle multi-target columns
  - Fill with appropriate placeholder values (zeros, means, or random valid values)

**Output:**
- `competition/Train.csv`
- `competition/Test.csv`
- `competition/SampleSubmission.csv`
- `private/test_answers.csv` (for Zindi's internal server-side scoring)
- Updates `zindi-project.yaml` with split details

### 4. /zindi-brief - Competition Brief & Documentation

**Purpose:** Generate the full competition description, data dictionary, and rules.

**Inputs:**
- `zindi-project.yaml` (reads all decisions made so far)
- Sponsor brief (original)
- Data profile from reports/

**AI responsibilities (this is where Claude does the heavy lifting):**
- Write the competition description matching Zindi's format and tone:
  - Compelling opening hook (why this problem matters, real-world impact)
  - Clear problem statement ("Your task is to predict X")
  - About section (sponsor context, why this matters)
  - Data description with context (what each file contains, how files relate, join keys)
  - Evaluation section explaining the metric, submission format, and any special requirements (e.g., log-transformed submissions)
  - Prize structure (from sponsor brief)
  - Timeline (start, close, reveal dates)
  - Skills tags (e.g., "Feature Engineering", "Time-series", "Forecast")
- Generate standardized variable definitions as CSV (standardizing what's currently inconsistent across competitions)
- Write rules section using Zindi's standard template with competition-specific customizations:
  - Team size, submission limits
  - Data licensing
  - Code review requirements (top N)
  - Eligibility restrictions (if any)

**Python utilities:**
- `templates/competition_brief.md`: Structure template matching Zindi's format, including:
  - About section
  - Data description section
  - Evaluation section (with submission format example table)
  - Prizes section
  - Rules section (heavily templatized based on platform analysis)
- `templates/rules_template.md`: Standard Zindi rules extracted from the 20 competitions analyzed. Most rules are identical across competitions; only team size, submission limits, code review thresholds, and eligibility vary.

**Output:**
- `competition/CompetitionBrief.md`
- `competition/VariableDefinitions.csv` (standardized CSV format regardless of what sponsor provided)
- Updates `zindi-project.yaml` with brief status

### 5. /zindi-notebook - Starter Notebook

**Purpose:** Generate a starter notebook that helps participants get started quickly.

**Why this is a separate skill:** 12 of 17 competitions analyzed included a starter notebook. They are a significant quality signal for competition participants and were previously created ad-hoc with inconsistent naming and quality. This skill standardizes the notebook creation.

**Inputs:**
- `zindi-project.yaml`
- Competition data files in `competition/`
- Data profile from reports/

**AI responsibilities:**
- Determine what the notebook should cover based on competition type:
  - For tabular: data loading, joining tables, EDA, feature engineering hints, baseline model
  - For time-series: temporal visualization, lag feature examples, walk-forward validation
  - For classification: class distribution, baseline classifier
- Write clear, educational markdown cells explaining each step
- Decide appropriate baseline model complexity (simple enough to beat, not so good it's hard to improve)

**Python utilities:**
- `templates/starter_template.ipynb`: Base notebook structure with:
  - Data loading cell (handles single and multi-file datasets)
  - Basic EDA cell (uses profiler patterns)
  - Feature engineering hints cell
  - Baseline model cell (scikit-learn)
  - Submission generation cell (matches SampleSubmission.csv format exactly)
  - Local evaluation cell (computes the competition metric on a validation split)

**Output:**
- `competition/StarterNotebook.ipynb`
- Updates `zindi-project.yaml` with notebook status

### 6. /zindi-review - Final Quality Check

**Purpose:** Validate the complete competition package before upload.

**Inputs:**
- All files in `competition/` directory
- `zindi-project.yaml`

**AI responsibilities:**
- Review the brief for clarity, completeness, and consistency with the data
- Check that the evaluation section in the brief matches the actual SampleSubmission format
- Verify the rules are complete and internally consistent
- Review the starter notebook for correctness
- Present a final checklist to the designer with pass/fail for each item

**Python utilities:**
- `validators.py`:
  - Verify Train.csv and Test.csv have no ID overlap (leakage check)
  - Verify SampleSubmission.csv IDs match Test.csv IDs exactly
  - Verify SampleSubmission.csv column structure matches the evaluation config
  - For multi-metric: verify duplicate target columns exist
  - Verify VariableDefinitions.csv covers all columns in Train.csv
  - Check all expected files are present
  - Validate file sizes are reasonable (flag anything over 500MB as needing external hosting)
  - Check for accidentally included PII in final files
  - Run the starter notebook end-to-end to verify it produces a valid submission

**Output:**
- `reports/review_report.md` - pass/fail on each check with details
- Final `competition/` folder ready for upload

---

## Final Output Structure

When the full pipeline completes, the designer has:

```
competition/
  Train.csv                    # training data with target column
  Test.csv                     # test data without target column
  SampleSubmission.csv         # correct submission format with placeholder values
  VariableDefinitions.csv      # standardized data dictionary (always CSV)
  CompetitionBrief.md          # full competition description for the Info tab
  StarterNotebook.ipynb        # baseline notebook for participants

private/
  test_answers.csv             # ground truth for Zindi's server-side scoring

reports/
  data_profile.md              # data profiling results
  pii_report.md                # PII scan results (if run)
  cleaning_log.md              # cleaning operations applied
  review_report.md             # final quality check results

zindi-project.yaml             # full state of all decisions
```

**Note:** Additional data files (supplementary CSVs, external data links) may be included in `competition/` depending on the specific competition. The files above are the minimum standard set.

---

## Standardization Opportunities

Based on the analysis, the agent can bring consistency to areas that currently vary:

| Area | Current State | Agent Standardizes To |
|------|--------------|----------------------|
| Variable definitions | CSV, PDF, DOCX with different names | Always `VariableDefinitions.csv` |
| Starter notebook naming | 10+ different naming patterns | Always `StarterNotebook.ipynb` |
| File naming | Minor variations (Train vs Training_Data) | Consistent `Train.csv`, `Test.csv`, `SampleSubmission.csv` |
| Rules section | 90% identical, manual copy-paste with errors | Template-driven with only competition-specific fields filled in |
| Multi-metric submission format | Confusing duplicate columns, poorly explained | Auto-generated with clear documentation in the brief |
| Data description quality | Varies wildly in detail and clarity | Structured from data profile, always covers all files and join relationships |

---

## Open Questions for Team Discussion

### Data & Process

1. **File naming enforcement:** Are file names (Train.csv, Test.csv, SampleSubmission.csv) enforced by the upload system, or just convention? The analysis showed minor variations exist.

2. **Upload integration:** Is there an API or admin interface where files are uploaded, or is it manual? Could we eventually automate the upload step?

3. **Server-side scoring setup:** When the designer uploads a competition, how is the evaluation metric configured on Zindi's backend? Is there a form, a config file, or an API? Understanding this helps us generate the right metadata.

4. **Public/private split:** Is the 30/70 public/private split configured at upload time? Or is it automatic?

5. **Large data hosting:** For datasets over 500MB (satellite imagery, video, genomics), where does Zindi host the data? Google Drive links appear in several competitions. Should the agent flag large files and recommend external hosting?

### Competition Design

6. **Rules template validation:** We extracted the standard rules from 20 competitions. Can the Zindi team confirm which parts are immutable vs. customizable? This would let us auto-generate 90%+ of the rules section.

7. **Sponsor brief format:** Do sponsors submit briefs in a consistent format, or is it ad-hoc (emails, PDFs, meetings)? The sample briefs came as PDF and DOCX with very different levels of detail. Would a sponsor intake template help standardize the input to the agent?

8. **Challenge scoping for vague briefs:** Some sponsors arrive without a defined challenge (e.g., Farm to Feed: "we'd have several projects... can we have a conversation about which would suit the hackathon best?"). How much should the agent help scope the challenge vs. flagging it for the designer to handle manually? Is there an existing process for this?

9. **Skill tags taxonomy:** How are skill tags (e.g., "Feature Engineering", "Time-series", "Forecast") assigned? Is there a fixed list? The agent could auto-suggest tags based on the problem type.

10. **Multi-file join documentation:** Some competitions have complex multi-file relationships (Nedbank: 3 files with different join semantics, Rhea: 3 separate datasets with different schemas and units). Is there a standard way this should be documented in the brief?

11. **Starter notebook expectations:** What level of completeness is expected? Just data loading? EDA? A full baseline model with submission? The 12 notebooks we analyzed varied from minimal to comprehensive.

### Agent Behavior

12. **Autonomy level:** For each skill, how much should the agent do automatically vs. ask for approval? For example, should it auto-clean obvious issues (remove exact duplicates) and only ask about ambiguous ones?

13. **Quality bar:** What makes a "good" competition? Are there internal guidelines or a review checklist that the team uses? This would help calibrate the review skill.

14. **Error recovery:** If the designer runs /zindi-split but realizes the clean step missed something, what's the workflow? Re-run clean and then re-run split?

---

## Technical Decisions

- **Language:** Python for all utilities (standard in ML/data science ecosystem)
- **Dependencies:** pandas, numpy, scikit-learn for data operations. nbformat for notebook generation. python-docx and PyPDF2 for parsing sponsor briefs. No heavy ML frameworks in v1.
- **Skill format:** Claude Code SKILL.md format with references/ subdirectories
- **State management:** Single zindi-project.yaml file, human-readable, git-trackable
- **Installation:** Skills installed into the designer's Claude Code environment (exact mechanism TBD based on Claude Code's skill distribution model)

## Future Extensions

- **LLM competition support:** Different skill set - no train/test splits, different evaluation approach, taxonomy files instead of data dictionaries
- **Agentic competition support:** Multi-phase structure, API/simulator setup, different submission formats
- **Object detection / CV support:** Image data hosting, bounding box submission format, YOLO/model weight distribution
- **Competition templates:** Pre-built configurations for common competition types (time-series forecasting, classification, NLP) that pre-fill many decisions
- **Automated quality scoring:** Score competition packages on a rubric (data quality, brief clarity, split fairness) before upload
- **Competition analytics:** Track which competitions get the most engagement and correlate with data quality, brief quality, notebook availability
