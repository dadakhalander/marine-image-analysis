
# Marine_PULSE Sonar Image Data Quality & EDA Pipeline

A lightweight **Data Engineering + Exploratory Data Analysis (EDA)** portfolio project focused on building a **clean, reproducible image-data pipeline** for sonar imagery.

This project demonstrates how raw image datasets can be ingested, validated, profiled, and transformed into structured reports before any machine learning workflow begins.

> **Note:** This project does not train ML models or evaluate classification performance. The focus is on **data acquisition, validation, metadata generation, quality checks, and reporting**.

---

## Project Overview

This project uses the **Marine_PULSE sonar image dataset** to build an end-to-end data quality and EDA workflow.

The pipeline performs:

* Dataset download and extraction
* File validation and integrity checks
* Image metadata generation
* Image quality analysis
* Duplicate detection
* Exploratory Data Analysis (EDA)
* Export of CSV and JSON reports

---

## Objectives

* Download and manage a sonar image dataset
* Validate extracted image files
* Generate structured metadata
* Detect common image quality issues
* Perform exploratory data analysis
* Export reproducible outputs for reporting

---

## Dataset Information

| Item          | Details               |
| ------------- | --------------------- |
| Dataset       | Marine_PULSE          |
| Data Type     | Sonar Images          |
| Total Images  | 627                   |
| Train Images  | 437                   |
| Test Images   | 190                   |
| Image Format  | JPEG                  |
| Color Mode    | RGB                   |
| Project Focus | Data Validation + EDA |

Folder categories were treated as **metadata only** and not used for model training.

Dataset distribution:

| Category                  | Images |
| ------------------------- | -----: |
| Engineering Platform      |     82 |
| Pipeline / Cable          |    323 |
| Seabed Surface            |     88 |
| Underwater Residual Mound |    134 |

---

## Pipeline Workflow

```text
Download Dataset
        ↓
Verify MD5 Checksum
        ↓
Extract Archive
        ↓
Scan Image Files
        ↓
Validate Images
        ↓
Generate Metadata
        ↓
Compute Brightness & Contrast
        ↓
Apply Quality Rules
        ↓
Detect Duplicates
        ↓
Generate EDA Visualizations
        ↓
Export Reports
```

---

## Data Validation Results

| Metric                        | Result |
| ----------------------------- | -----: |
| Total Images                  |    627 |
| Corrupt Images                |      0 |
| Duplicate Images              |      0 |
| Blank Images                  |      0 |
| Low Contrast Images           |      0 |
| Small Files                   |      1 |
| Unique Dimension Combinations |    624 |

### Key Finding

Image dimensions were highly inconsistent (**624 unique dimension combinations across 627 images**).

This does not affect EDA but would require preprocessing for future ML pipelines.

---

## Exploratory Data Analysis

The project generated:

* Brightness distribution analysis
* Contrast distribution analysis
* File-size distribution
* Brightness vs Contrast analysis
* Random sonar image visual inspection

Quality indicators included:

* Mean brightness
* Brightness standard deviation
* Pixel intensity range
* Unique pixel counts

---

## Output Files

```text
reports/
│
├── marine_pulse_image_metadata.csv
├── marine_pulse_quality_summary.csv
├── marine_pulse_suspicious_images.csv
├── marine_pulse_duplicate_images.csv
└── marine_pulse_final_pipeline_summary.json
```

---

## Technologies Used

* Python
* Google Colab
* Pandas
* NumPy
* PIL (Pillow)
* Matplotlib
* JSON / CSV
* Hashlib (MD5)

---

## Skills Demonstrated

* Data Engineering Workflow Design
* Image Data Validation
* Metadata Generation
* File Integrity Verification
* Exploratory Data Analysis (EDA)
* Data Quality Monitoring
* Reproducible Pipelines
* Structured Reporting

---

## Limitations

* No ML model training
* Folder categories not treated as labels
* Dataset imbalance across categories
* Rule-based quality thresholds
* No near-duplicate detection

---

## Future Improvements

* Add image resizing/preprocessing pipeline
* Implement perceptual hashing
* Add dataset version tracking
* Package as reusable repository
* Improve documentation and visual outputs

---

## Repository Structure

```text
Marine_PULSE_EDA/
│
├── notebooks/
│   └── Marine_PULSE_EDA.ipynb
│
├── data/
│
├── reports/
│
├── images/
│
├── README.md
│
└── requirements.txt
```

---

## Interview Summary

> Built a reproducible image-data validation and EDA pipeline for sonar imagery that performs dataset download, checksum verification, metadata generation, image quality checks, duplicate detection, and structured reporting prior to any machine learning workflow.

---

## Author

**Khalandher**
Data Analyst | Data Engineer Portfolio Project

