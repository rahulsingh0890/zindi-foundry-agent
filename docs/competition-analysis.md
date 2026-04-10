# Zindi Competition Analysis

Analysis of 20 Zindi competitions browsed on 2026-04-08, covering active competitions, recently completed challenges, and practice competitions across multiple pages of listings.

## 1. Competition Summary Table

| # | Competition | Type | Metric | Prize | Team Size | Daily/Total Subs | Starter NB | Var Defs | Data Files |
|---|------------|------|--------|-------|-----------|-----------------|------------|----------|------------|
| 1 | African Trust & Safety LLM Challenge | NLP/LLM | (user-examined) | - | - | - | - | - | - |
| 2 | Nedbank Transaction Volume Forecasting | Regression/Forecasting | (user-examined) | - | - | - | - | - | - |
| 3 | Telco Troubleshooting Agentic Challenge | NLP/Agentic | (user-examined) | - | - | - | - | - | - |
| 4 | TAHMO Incoming Solar Radiation Prediction | Multi-target Regression | Weighted MBE (0.7) + RMSE (0.3) | $10,000 USD | 4 | 10/100 | Yes (.ipynb) | Yes (data_dictionary.csv) | Train.csv (75MB), Test.csv (77MB), SampleSubmission.csv (21MB), starter notebook, data dictionary |
| 5 | EY Biodiversity Challenge | Binary Classification | F1 Score | $3,500 USD | 4 | 10/300 | Yes (.ipynb) | No (overview .docx) | Training_Data.csv (219KB), Test.csv (67KB), SampleSubmission.csv (29KB), requirements.txt, TerraClimate.ipynb, overview .docx |
| 6 | data.org Financial Health Prediction | Multi-class Classification | F1 Score | $1,500 USD | 4 | 10/200 | Yes (.ipynb) | Yes (VariableDefinitions.csv) | Train.csv (2MB), Test.csv (506KB), SampleSubmission.csv (35KB), VariableDefinitions.csv, Starter Notebook.ipynb |
| 7 | Rhea Soil Nutrient Prediction | Multi-target Regression | Weighted RMSE (per nutrient) | 8,250 EUR | 4 | 10/200 | No | Yes (data_dictionary.csv) | Train.csv (5.9MB), TestSet.csv (485KB), SampleSubmission.csv (350KB), TargetPred_To_Keep.csv, Sample_Collection_Dates.csv, data_dictionary.csv |
| 8 | agriBORA Commodity Price Forecasting | Time-series Forecasting | Weighted MAE (0.5) + RMSE (0.5) | 8,250 EUR | 4 | 10/100 | Yes (.ipynb) | No | kamis_maize_prices.csv (2.6MB), kamis_maize_prices_raw.csv (2.2MB), agriBORA_maize_prices.csv (13KB), SampleSubmission.csv, StarterNotebook.ipynb, rolling update files |
| 9 | GEOAI Cropland Mapping | Binary Classification | Accuracy | 1,000 CHF | 4 | 10/300 | No | No | Train.zip (23KB), Test.csv (32KB), SampleSubmission.csv (7KB), Sentinel2.csv (802MB), Sentinel1.csv (205MB) |
| 10 | Kenya Clinical Reasoning | NLP/Text Generation | ROUGE Score | $10,000 USD | 4 | 10/300 | No | Yes (.docx) | train.csv (4.7MB), test.csv (63KB), train_raw.csv (5MB), test_raw.csv (64KB), SampleSubmission.csv (1.5KB), data dictionary .docx |
| 11 | Classification for Landslide Detection | Binary Classification (CV) | F1 Score | 1,000 CHF | 4 | 10/300 | Yes (.ipynb) | No (Trustworthiness doc) | Train.csv (91KB), Test.csv (58KB), SampleSubmission.csv (69KB), train_data.zip (1.9GB), test_data.zip (1.4GB), Trustworthiness Evaluation.pdf, Starter notebook |
| 12 | Amini Soil Prediction | Regression | RMSE | $7,000 USD | 4 | 5/200 | Yes (.ipynb) | Yes (VariableDefinitions.csv) | Train.csv (3.4MB), Test.csv (948KB), Gap_Train.csv (3.3MB), Gap_Test.csv (446KB), SampleSubmission.csv (378KB), 7 earth observation CSVs (LANDSAT8, MODIS, Sentinel), VariableDefinitions.csv, StarterNotebook.ipynb |
| 13 | Ghana Crop Disease Detection | Object Detection (CV) | mAP@IoU 0.5 | $8,000 USD (GHS) | 4 | 5/200 | Yes (.ipynb) | No | Train.csv (4.2MB), Test.csv (41KB), SampleSubmission.csv (2.4MB), starter notebook; images via external link |
| 14 | Lacuna Malaria Detection | Object Detection (CV) | mAP@IoU 0.5 | $5,000 USD | 4 | 10/300 | Yes (.ipynb) | No | Train.csv (1.1MB), Test.csv (28KB), SampleSubmission.csv (154KB), starter notebook; images via Google Drive link |
| 15 | DigiCow Farmer Training Adoption | Multi-target Classification (probability) | Weighted Log Loss (0.75) + AUC (0.25) | 8,250 EUR | 4 | 10/200 | Yes (.ipynb) | Yes (data_dictionary.csv) | Train.csv (3.1MB), Test.csv (1.2MB), SampleSubmission.csv (121KB), Prior.csv (7.1MB), dataset_data_dictionary.csv, StarterNotebook.ipynb |
| 16 | Barbados Traffic Analysis | Multi-class Classification (CV/Video) | Weighted Macro-F1 (0.7) + Accuracy (0.3) | $11,000 USD | 4 | 10/100 | Yes (.ipynb) | No | Train.csv (4.9MB), TestInputSegments.csv (839KB), SampleSubmission.csv (71KB), notebook for GCS access; video data via Google Drive & GCS |
| 17 | Inundata: Mapping Floods in South Africa | Classification (probabilities) | Log Loss | $10,000 USD | 4 | 10/300 (rules say 200) | Yes (.ipynb) | No | Train.csv (13.4MB), Test.csv (4.2MB), SampleSubmission.csv (3.7MB), composite_images.npz (123MB), StarterNotebook.ipynb |
| 18 | MPEG-G Microbiome Classification | Multi-class Classification | Log Loss | $5,000 USD | 4 | 10/300 | Yes (2 .ipynb) | Yes (VariableDefinitions.pdf) | Train.csv (138KB), Test.csv (15KB), SampleSubmission.csv (23KB), TrainFiles.zip (18.4GB), TestFiles.zip (4.7GB), Train_Subjects.csv, VariableDefinitions.pdf, cytokine_profiles.csv, 6 PDF guides, 2 starter notebooks |
| 19 | Farm to Feed Shopping Basket Recommendation | Recommendation/Mixed | Weighted AUC (0.5) + MAE (0.5) | 8,250 EUR | 4 | 5/200 | No | Yes (variable_description.pdf) | Train.csv (263MB), Test.csv (26MB), SampleSubmission.csv (6.5MB), customer_data.csv (23KB), sku_data.csv (34KB), variable_description.pdf |
| 20 | CGIAR Root Volume Estimation | Regression (CV) | RMSE | $15,000 USD | 4 | 20/400 | No (YOLO models provided) | No (description in data page) | Train.csv (22KB), Test.csv (7KB), Sample_Submission.csv (2.4KB), data.zip (312MB images), Models.zip (330MB YOLO weights), train_labels.zip (485KB) |

## 2. Common Patterns Observed

### 2.1 File Naming Conventions

**Near-universal files (present in almost every competition):**
- `Train.csv` -- Training data with target column. Naming varies slightly: `Training_Data.csv` (EY Biodiversity), `Gap_Train.csv` (Amini Soil as supplement)
- `Test.csv` -- Test data without target. Variants: `TestSet.csv` (Rhea Soil), `TestInputSegments.csv` (Barbados Traffic)
- `SampleSubmission.csv` -- Always present. Naming is highly consistent. One exception: `Sample_Submission.csv` (CGIAR Root Volume uses underscore)

**Common optional files:**
- Starter notebooks: Named inconsistently, e.g., `StarterNotebook.ipynb`, `Starter Notebook.ipynb`, `tahmo_starter_notebook.ipynb`, `Biodiversity_Challenge_Benchmark.ipynb`, `Starter_Notebook_Landslide_Detection_Challenge.ipynb`
- Variable definitions: Multiple formats -- `VariableDefinitions.csv`, `dataset_data_dictionary.csv`, `data_dictionary.csv`, `variable_description.pdf`, `VariableDefinitions.pdf`, or `.docx` files
- No `evaluate.py` found in any competition browsed. Evaluation is done server-side by Zindi.
- No `README.md` data file found. README is a requirement for code submissions, not a provided file.

### 2.2 Submission Format Patterns

**Standard two-column format (most common):**
```
ID, Target
```
The column names vary: `ID`/`Target`, `Master_Index`/`Clinician`, `PID`/`Gap`, `ID`/`RootVolume`

**Multi-metric format (growing trend):**
When challenges use multi-metric evaluation, the submission has duplicate target columns:
```
ID, TargetMBE, TargetRMSE        (TAHMO - values must be identical)
ID, Target_RMSE, Target_MAE      (agriBORA - values must be identical)
ID, Target, Target_Accuracy      (Barbados Traffic - values must be identical)
```
This is a Zindi platform constraint for multi-metric evaluation. The same prediction must be repeated.

**Multi-target format:**
```
ID, Target_Al, Target_B, Target_Ca, ...   (Rhea Soil - 13 nutrient columns)
ID, TX_07_AUC, TX_07_LogLoss, ...         (DigiCow - 6 columns for 3 timeframes x 2 metrics)
ID, Target_purchase_next_1w, Target_qty_next_1w, ...  (Farm to Feed - 4 columns)
```

**Object detection format (unique):**
```
Image_id, class, confidence, ymin, xmin, ymax, xmax
```
Used by Ghana Crop Disease and Lacuna Malaria. Note PASCAL VOC bounding box format.

**Probability submission format:**
```
filename, Class1, Class2, Class3, Class4    (MPEG-G Microbiome)
```

### 2.3 Evaluation Metrics

| Metric | Count | Competition Types |
|--------|-------|------------------|
| F1 Score | 4 | Binary/multi-class classification |
| RMSE | 3 | Regression |
| Log Loss | 2 | Classification with probabilities |
| Multi-metric weighted combo | 5 | Various (MBE+RMSE, MAE+RMSE, F1+Accuracy, LogLoss+AUC, AUC+MAE) |
| Accuracy | 1 | Binary classification |
| ROUGE Score | 1 | Text generation |
| mAP@IoU 0.5 | 2 | Object detection |

**Key observation:** Multi-metric evaluation is increasingly common. 5 of 17 competitions used weighted combinations of two metrics. This means submission files have duplicate target columns.

### 2.4 Submission Limits

| Daily Limit | Count | Total Limit | Count |
|------------|-------|-------------|-------|
| 5 | 3 | 100 | 4 |
| 10 | 13 | 200 | 5 |
| 20 | 1 | 300 | 6 |
| | | 400 | 1 |

Most common: 10 per day, 200-300 total.

### 2.5 Team Size

Every single competition examined had a max team size of 4. This appears to be a platform standard.

### 2.6 Prize Structures

- **USD prizes:** Range from $1,500 to $15,000. Typical: $5,000-$10,000 total.
- **EUR prizes:** Several competitions from Digital Africa sponsor use EUR, typically 8,250 EUR with a specific structure (1st: 4,000, 2nd female/majority-female: 2,750, 3rd local resident: 1,500).
- **CHF prizes:** ITU/AI for Good competitions use CHF, typically 1,000 CHF total.
- **Special prizes:** Barbados Traffic had a "Best analysis of contributing factors" prize. CGIAR had the highest total at $15,000.

### 2.7 Data Sizes and Formats

**Tabular-only competitions:** Data typically ranges from a few hundred KB to a few MB for Train/Test CSVs.

**Earth observation/satellite data:** Much larger. Sentinel data files can be 200MB-800MB. MODIS/LANDSAT files up to 772MB.

**Image/video competitions:** Data distributed via Google Drive links or Google Cloud Storage, not directly downloadable from Zindi data tab. Sizes: 300MB to several GB for images, 500GB+ for video data.

**Compressed genomic data:** MPEG-G challenge had 18.4GB train and 4.7GB test zip files.

### 2.8 Data Licensing

| License | Count |
|---------|-------|
| CC-BY SA 4.0 | 10 |
| CC-BY 1.0 | 3 |
| Open source (Digital Africa) | 4 |
| Private/client property | 2 |

## 3. Variations and Edge Cases

### 3.1 Non-standard Data Structures

1. **Rolling leaderboard** (agriBORA): New ground truth data released weekly. Participants retrain and resubmit as new data becomes available. The leaderboard is updated each week.

2. **External data required** (TAHMO, Rhea Soil, Amini Soil): Some competitions require participants to source and download public satellite/earth observation data beyond what is provided. This complicates automated data prep.

3. **Images hosted externally** (Ghana Crop Disease, Lacuna Malaria, Barbados Traffic, CGIAR): Image and video datasets are not on Zindi's data page. Instead, Google Drive links or GCS bucket URLs are provided in the data description text.

4. **Multi-format data** (Landslide Detection): Train/Test CSVs contain metadata, while actual data is in `.npy` files (numpy arrays) provided as separate zip archives.

5. **Compressed bioinformatics format** (MPEG-G Microbiome): Data in `.mgb` MPEG-G format, requiring specialized decompression tools. Two starter notebooks guide decompression and modeling separately.

6. **Video data** (Barbados Traffic): Data is video streams from 4 cameras, with torrent files and GCS bucket access. Train.csv contains metadata/labels only.

7. **Image scan folders** (CGIAR Root Volume): Complex folder structure with left/right scans at multiple depths. Pre-trained YOLO models provided as .pt files.

8. **Multi-target with zero-masking** (Rhea Soil): A special `TargetPred_To_Keep.csv` file indicates which target entries are valid. Missing entries must be submitted as 0.

### 3.2 Unique Submission Formats

1. **Text generation** (Kenya Clinical Reasoning): Submit predicted clinician responses as free text. Column name is `Clinician` not `Target`.

2. **Object detection bounding boxes** (Ghana Crop Disease, Lacuna Malaria): Variable number of rows per image. Must include confidence scores and bounding box coordinates.

3. **Probability matrices** (MPEG-G Microbiome): One column per class with probability values.

4. **Duplicate columns for multi-metric** (TAHMO, agriBORA, DigiCow, Barbados Traffic): Same value repeated in paired columns. A platform constraint, not a modeling choice.

### 3.3 Special Requirements

1. **Resource restrictions** (Kenya Clinical Reasoning): Model must be < 1B parameters, inference < 100ms, RAM < 2GB, quantized.

2. **Resource restrictions** (Lacuna Malaria): Single-GPU (A100), < 20 hours training, < 2 hours inference.

3. **Resource restrictions** (MPEG-G Microbiome): GPU VRAM max 32GB, individual training max 12 hours, total max 24 hours.

4. **Resource restrictions** (Ghana Crop Disease): T4 GPU, max 9h training, max 3h inference. Edge-device compatible frameworks required (ONNX, TFLite).

5. **Explainability requirements** (Ghana Crop Disease): Must include Grad-CAM, LIME, or SHAP visualizations.

6. **Trustworthiness evaluation** (Landslide Detection): Top 10 must submit a trustworthiness document. 30% of final score based on AI trustworthiness.

7. **Federated learning requirement** (MPEG-G Microbiome): Must submit both centralized and federated learning models. Final evaluation uses both.

8. **No backpropagation during inference** (Barbados Traffic): Real-time deployment constraint. Cannot use future data to predict past.

9. **Video pitch** (Kenya Clinical Reasoning): Top 10 must submit a video explaining their approach. Final prizes judged by host based on rubric.

10. **Carbon emissions scoring** (MPEG-G Microbiome): 20% of final rubric evaluation based on carbon emissions score.

### 3.4 Eligibility Restrictions

- Several competitions restricted to African nationals only (Ghana Crop Disease, Rhea Soil, agriBORA, DigiCow, Farm to Feed).
- EY Biodiversity restricted to students/early career with < 5 years experience, not employed by EY.
- Prize payment restrictions due to Russia-Ukraine conflict mentioned in most competitions.

## 4. Recommendations for Agent Design

Based on the analysis of these 20 competitions, here are recommendations for the data preparation agent:

### 4.1 File Detection and Parsing

The agent must handle these standard files:
- **Train.csv** (or variants: Training_Data.csv, Gap_Train.csv, train.csv lowercase)
- **Test.csv** (or variants: TestSet.csv, TestInputSegments.csv, test.csv lowercase)
- **SampleSubmission.csv** (or variant: Sample_Submission.csv)
- **Starter notebook** (.ipynb, various naming conventions)
- **Variable definitions** (.csv, .pdf, or .docx format)
- **Data dictionary** (dataset_data_dictionary.csv, data_dictionary.csv)
- **Additional data files** (e.g., Prior.csv, Sample_Collection_Dates.csv, customer_data.csv, sku_data.csv)

**The agent should NOT expect:**
- `evaluate.py` -- This does not exist on Zindi. Evaluation is server-side.
- `README.md` in the data files -- This is a code submission requirement, not a data file.

### 4.2 Submission Format Detection

The agent should detect the submission format from `SampleSubmission.csv`:

1. **Two-column (ID + Target):** Most common. Parse column names from header.
2. **Multi-column with duplicates for multi-metric:** Detect paired columns (e.g., Target_RMSE + Target_MAE). The agent should know values must be identical.
3. **Multi-target columns:** Multiple distinct target columns (e.g., 13 nutrient predictions, purchase + quantity predictions).
4. **Object detection format:** Variable rows per image with bounding box columns.
5. **Probability matrix:** One column per class.
6. **Free text:** Column contains text predictions (e.g., clinician responses).

### 4.3 Metric Extraction

The agent should extract the evaluation metric from the Info page text. Common metrics to recognize:
- F1 Score, Log Loss, RMSE, MAE, Accuracy, ROUGE, mAP@IoU
- Multi-metric combinations with weights (e.g., "MBE 0.7, RMSE 0.3")
- The agent should parse the weighting scheme when multi-metric is used.

### 4.4 Handling Non-CSV Data

Many competitions include data that is not directly in CSV files on the data page:
- **Numpy arrays (.npy, .npz):** Landslide Detection, Inundata Floods
- **Image archives (.zip):** CGIAR Root Volume, Landslide Detection
- **External links:** Google Drive, Google Cloud Storage for large image/video datasets
- **Specialized formats:** .mgb (MPEG-G), .pt (PyTorch model weights)

The agent should detect these and flag them as requiring special handling rather than trying to parse them as tabular data.

### 4.5 Variable Definitions Detection

Variable definitions come in multiple formats. The agent should look for files matching:
- `*ariable*efinition*` (catches VariableDefinitions.csv, variable_description.pdf)
- `*data_dictionary*` or `*datadictionary*`
- Any .docx, .pdf files on the data page (may contain variable descriptions)

### 4.6 Competition Type Classification

Based on the data files and submission format, the agent can classify the competition:

| Signal | Competition Type |
|--------|-----------------|
| Binary Target (0/1) | Binary Classification |
| Categorical Target (Low/Medium/High) | Multi-class Classification |
| Numeric Target, RMSE metric | Regression |
| Time-series CSV structure, forecasting metric | Time-series Forecasting |
| Image files + bounding box submission | Object Detection |
| Image files + numeric target | Computer Vision Regression |
| Text target column | NLP/Text Generation |
| Probability columns per class | Multi-class with probabilities |
| Multiple target columns | Multi-target prediction |

### 4.7 Key Platform Constraints

1. **All competitions use team size of 4.** This is a platform default.
2. **Daily submission limit is almost always 10** (exceptions: 5 for some, 20 for CGIAR).
3. **Total submissions range from 100 to 400.** Most common: 200-300.
4. **Public/private leaderboard split** is typically 30%/70%, occasionally 50%/50%.
5. **Multi-metric evaluation** requires duplicate target columns in submissions. The agent must detect and handle this pattern.
6. **No evaluate.py exists.** The agent should not search for or depend on this file.
7. **SampleSubmission.csv is the ground truth** for submission format. Always parse this file to determine the expected output structure.

### 4.8 Data Size Awareness

The agent should be aware that data sizes vary dramatically:
- Small tabular: < 10MB total (Financial Health, DigiCow)
- Medium tabular: 10-100MB (TAHMO, Rhea Soil)
- Large satellite data: 100MB-1GB per file (GEOAI, Amini Soil, Inundata)
- Very large: > 1GB (MPEG-G at 23GB, Barbados Traffic at 500GB+)

For large datasets, the agent should warn users about download times and storage requirements.

### 4.9 External Data Handling

Some competitions explicitly require sourcing external data (TAHMO, Rhea Soil). Others allow it (agriBORA). The agent should:
- Detect mentions of external data requirements in the competition description
- Flag when external satellite/earth observation data is needed
- Note data sources mentioned (Sentinel-2, CHIRPS, MODIS, LANDSAT, etc.)

### 4.10 Special Competition Types to Handle

1. **Rolling/live competitions:** Where ground truth is released incrementally (agriBORA). The data page may have multiple incremental data files.
2. **Multi-phase evaluation:** Where leaderboard ranking is followed by rubric scoring (MPEG-G, Landslide Detection, Kenya Clinical Reasoning).
3. **Competitions with resource constraints:** The agent should detect and surface these constraints prominently.
4. **Competitions requiring federated learning or specific architectures:** Rare but important to flag.
