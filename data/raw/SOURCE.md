# Data Source & Setup Instructions

## 1. Source Link

- **Dataset:** LinkedIn Job Postings (2023 - 2024)
- **Platform:** Kaggle
- **URL:** https://www.kaggle.com/datasets/arshkon/linkedin-job-postings

## 2. Download & Placement Guide

1. Download the archive `.zip` file from the link above and extract it.
2. Locate and copy **only the 6 required files** into this `data/raw/` directory:
   - `postings.csv` (from the archive root)
   - `companies.csv` (from the `companies/` folder)
   - `job_skills.csv` (from the `jobs/` folder)
   - `job_industries.csv` (from the `jobs/` folder)
   - `skills.csv` (from the `mappings/` folder)
   - `industries.csv` (from the `mappings/` folder)

## 3. Directory Verification

Make sure the `data/raw/` folder contains the following structure before running the notebook:

```text
data/raw/
├── companies.csv
├── industries.csv
├── job_industries.csv
├── job_skills.csv
├── postings.csv
├── skills.csv
└── SOURCE.md
```
