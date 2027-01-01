# Shark Attacks: Data Cleaning and Exploratory Data Analysis

**Author:** David Balog  
**Project:** Shark Attacks Mini Project  
**Category:** Data Analytics | Data Wrangling | Exploratory Data Analysis

## 1. Project Overview

This project focuses on cleaning and analyzing historical shark attack records to identify patterns and improve the quality of the available data.

The original dataset contained inconsistent descriptions, missing information, and uncertain classifications.

The objective was to prepare a more structured dataset suitable for exploratory data analysis (EDA).

The analysis investigates shark attack patterns relating to geographical areas, shark species, injury descriptions, and fatality outcomes.

This repository documents my individual contribution to a group data analytics project.

## 2. Project Objectives

The main objectives were to:

- Identify and correct inconsistent information.
- Standardize important dataset columns.
- Categorize shark species and injury descriptions.
- Preserve uncertain information wherever possible.
- Prepare the dataset for exploratory analysis.
- Identify meaningful patterns in historical shark attack records.
- Communicate findings through visualizations.

## 3. Technologies Used

The following technologies were used:

- **Python:** Data processing and analysis.
- **pandas:** Data cleaning, filtering, grouping, and summarization.
- **Matplotlib:** Data visualization.
- **Jupyter Notebook:** Developing and documenting the project.
- **GitHub:** Project documentation and submission.

## 4. Data Cleaning Process

My contribution focused on five main areas.

### 4.1 Date and Year

**Cleaned column:** `Date_Cleaned`

Date information was standardized to support historical analysis.

This allows recorded shark attack incidents to be examined across different years.

### 4.2 Geographical Areas

**Cleaned column:** `Area_Cleaned`

Geographical information was reviewed and standardized to improve consistency.

This supports comparisons between areas where shark attack incidents were reported.

### 4.3 Injury Descriptions

**Cleaned column:** `Injury_Cleaned`

Injury descriptions were reviewed and categorized to support analysis.

Examples of injury categories include:

- Bite
- Cut
- Laceration
- Puncture
- No injury
- Injury type unspecified

Additional categories were used to help organize injury information.

### 4.4 Shark Species

**Cleaned column:** `Species_Clean`

Shark species descriptions contained inconsistent terminology and uncertain identifications.

The cleaning process included:

- Standardizing species names.
- Identifying variations in descriptions.
- Categorizing uncertain identifications.
- Preserving records without confirmed species information.

Examples of standardized categories include:

- White shark
- Tiger shark
- Bull shark
- Lemon shark
- Unknown
- Unidentified species

During one cleaning step, 12 records containing broad descriptions such as small sharks, large sharks, or groups of sharks were categorized as `Unidentified species`.

This improved consistency without deleting those records.

### 4.5 Fatality Outcomes

**Cleaned column:** `Fatal_Clean`

Fatality information was standardized into three categories:

- `Y`: Fatal
- `N`: Non-fatal
- `Unknown`: Outcome not confirmed

The cleaned dataset contained:

| Outcome | Records |
|---|---:|
| Non-fatal | 4,362 |
| Fatal | 1,548 |
| Unknown | 120 |
| **Total** | **6,030** |

All 6,030 records were accounted for during this cleaning step.

## 5. Exploratory Data Analysis

After cleaning, the dataset was used to investigate patterns in historical shark attack records.

The EDA notebook uses a dataset containing **6,030 rows and 23 columns**.

The analysis focuses on the following areas.

### 5.1 Shark Attacks Over Time

**Objective:** Examine changes in recorded shark attack incidents across different years.

Historical incident counts can help identify patterns and periods that may require further investigation.

### 5.2 Geographical Distribution

**Objective:** Compare recorded shark attack incidents across geographical areas.

This analysis can help identify locations with higher numbers of reported incidents.

However, incident counts alone do not establish the relative danger of a location.

### 5.3 Shark Species Analysis

**Objective:** Identify the shark species most frequently mentioned in the dataset.

Among named species, the analysis identified:

| Shark Species | Records |
|---|---:|
| White shark | 624 |
| Tiger shark | 288 |
| Bull shark | 181 |
| Nurse shark | 93 |
| Blacktip shark | 65 |

The dataset also contained:

- Unknown: 2,950 records
- Unidentified species: 918 records

These findings demonstrate the importance of preserving uncertain species information.

The counts represent recorded species mentions rather than the probability of an attack by a particular species.

### 5.4 Fatality Analysis

**Objective:** Compare fatal, non-fatal, and unknown outcomes.

The results show that non-fatal incidents were more frequently recorded than fatal incidents in the analyzed dataset.

Unknown outcomes were retained to preserve transparency.

### 5.5 Injury Analysis

**Objective:** Identify body areas frequently mentioned in shark injury descriptions.

A horizontal bar chart examined injury descriptions from 1997 to 2016.

The most frequently mentioned body areas were:

1. Foot
2. Leg
3. Hand
4. Arm
5. Calf
6. Thigh
7. Ankle

These results provide insight into patterns in reported injuries.

They describe mentions within historical records rather than a complete medical assessment of injury severity.

## 6. Key Findings

### Finding 1: Species Identification Is Frequently Uncertain

A substantial number of records contain unknown or unidentified shark species.

This highlights the importance of careful interpretation when analyzing historical incident reports.

### Finding 2: White Sharks Were the Most Frequently Mentioned Named Species

Among identified species, white sharks appeared most frequently, followed by tiger sharks and bull sharks.

### Finding 3: Non-Fatal Incidents Were More Common

Of the 6,030 analyzed records, 4,362 were categorized as non-fatal.

### Finding 4: Feet and Legs Were Frequently Mentioned in Injury Descriptions

The injury analysis identified feet and legs as the most commonly mentioned body areas during the selected period.

### Finding 5: Data Quality Affects Analytical Results

Missing information, inconsistent descriptions, and uncertain classifications can influence analytical findings.

Standardizing information while preserving uncertainty helps make the analysis more transparent.

## 7. Project Files

This repository contains:

| File | Description |
|---|---|
| `sharkatt.ipynb` | Data cleaning notebook |
| `shark_attack_EDA.ipynb` | Exploratory analysis and visualizations |
| `shark_attack_cleaned.csv` | Cleaned dataset |
| `README.md` | Project documentation |

The original dataset used during cleaning was named `GSAF5.xlsx`.

Additional CSV files were created during the cleaning process as intermediate versions or backups.

## 8. How to Run the Project

1. Download the repository files.
2. Open Jupyter Notebook.
3. Open `shark_attack_EDA.ipynb`.
4. Ensure `shark_attack_cleaned.csv` is saved in the same folder.
5. Run the notebook cells in order to reproduce the analysis and graphs.

To review the cleaning process, open `sharkatt.ipynb`.

Reproducing the cleaning process requires the original dataset, `GSAF5.xlsx`, and may require checking the order of notebook cells.

## 9. Project Limitations

Several limitations should be considered:

- Some historical records contain missing information.
- Shark species are not always reliably identified.
- Injury descriptions vary in detail.
- Reporting practices may differ across geographical locations and historical periods.
- Recorded incident counts do not directly measure the probability of shark attacks.
- Different versions of the dataset may contain different numbers of records.

These limitations are important when interpreting findings and making recommendations.

## 10. Conclusion

This project provided practical experience in preparing and analyzing real-world data.

The cleaning process improved the consistency of important fields while preserving uncertain information wherever possible.

Exploratory data analysis helped identify patterns in shark species, injury descriptions, and fatality outcomes.

The project strengthened my understanding of data quality, analytical thinking, and data visualization.

It also demonstrated how historical data can support informed discussions about coastal safety, tourism, and risk awareness.

---

**Prepared by David Balog**  
*Data Analytics Portfolio Project*