# Project 4: Smoking and Health Analysis Dashboard

**Tool used:** Microsoft Power BI Desktop (only tool used for this project)  
**Project type:** Exploratory health-data analysis and interactive reporting  
**Power BI file:** `Smoking and Health Analysis Dashboard Power BI(2).pbix`  
**Model table referenced in report visuals:** `Smoking_Health_Analysis`

> **Documentation accuracy note:** This README is based on the uploaded `.pbix` report definition. The report metadata confirms the four page names, visual types, and fields/measures bound to those visuals. It does not, by itself, verify the original dataset publisher, source URL, observation period, row count, exact DAX expressions, data-cleaning steps, or numerical results. Those details are deliberately not invented and should be added after checking the model and Power Query Editor in Power BI Desktop.

---

## 1. Project Overview

The **Smoking and Health Analysis Dashboard** is a Power BI report designed to explore relationships and distributions across smoking-related attributes, patient demographics, and selected health indicators.

The report is organized into four pages:

1. **Analyze Overall Patient Health Using KPIs** — an overall view using patient-count measures, smoking status, blood-pressure risk category, cholesterol, age groups, diagnosed organ categories, health conditions, and estimated smoking exposure.
2. **Create Calculated Columns Using DAX** — a page focused on analysis by derived categories such as age group and blood-pressure risk category. The page title indicates a DAX calculated-column learning/analysis focus; the exact DAX formulas are not exposed in the report layout metadata.
3. **Analyze Smoking Patterns and Health Indicators** — a focused view of smoking status, average cigarettes per day, health condition/diagnosed organ categories, and average cholesterol by blood-pressure risk category.
4. **Analyze Patient Demographics and Health Patterns** — a view combining age-group/current-smoker segmentation with estimated smoking-exposure level and health-condition categories.

The report uses a 1920 × 1080 page canvas and a dark-gradient background resource with a Fluent 2 theme reference.

## 2. Project Objectives

- Summarize the patient population using the measures already included in the report.
- Compare patient counts across age groups and blood-pressure risk categories.
- Examine how smoking status is distributed in the modeled patient records.
- Review average cigarettes per day by smoking status.
- Compare average cholesterol across blood-pressure risk categories.
- Explore the report's diagnosed-organ, health-condition, and estimated-smoking-exposure categories.
- Present the available fields in a multi-page Power BI report for exploratory review.

These objectives describe the analysis supported by the report layout. They do **not** imply that the dashboard establishes medical causation or diagnoses an individual.

## 3. Tool Used

| Tool | How it was used |
|---|---|
| **Microsoft Power BI Desktop** | The only software tool used for this project. The report was created and organized in Power BI, including its report pages, visuals, KPI cards, and data model. |

**Tool clarification:** Only **Microsoft Power BI** is listed as the project tool. Power Query Editor, DAX, Data view, and Model view are features or capabilities within Power BI, not additional software tools in this project. Any specific transformation or formula should be described only after it has been verified in the PBIX file.

No separate Excel, SQL, Python, Tableau, or other software tool is listed as used for this project.

## 4. Report Structure and Visual Inventory

The report definition contains **4 report pages** and **25 visual containers**. Four of the containers are decorative shape elements; the remaining containers are data visuals/cards.

### Page 1 — Analyze Overall Patient Health Using KPIs

**Purpose:** Provide the report's overall patient and health-indicator summary.

| Visual | Fields / measures used |
|---|---|
| Card visual | `Patients with Recorded Organ Category` |
| Card visual | `Patients with Recorded Health Condition` |
| Card visual | `Total Patients`, `Current Smokers` |
| Area chart | `BP Risk Category` |
| Clustered column chart | Category: `BP Risk Category`; value: `Total Patients` |
| Clustered bar chart | Category: `Age Group`; value: `Total Patients` |
| Clustered column chart | Category: `BP Risk Category`; value: `Average Cholesterol` |
| Line and clustered column combo chart | `Diagnosed_Organ`, `Health_Condition` |
| Clustered column chart | Category: `Smoking_Status`; value: `Average Cigarettes Per Day` |
| Donut chart | Category: `Smoking_Status`; value: `Total Patients` |
| Treemap | Group: `Age Group`; value: `Current Smokers` |
| Pie chart | `Estimated Smoking Exposure Level`, `Health_Condition` |

### Page 2 — Create Calculated Columns Using DAX

**Purpose:** Show analysis built around category fields that are presented as calculated-column concepts.

| Visual | Fields / measures used |
|---|---|
| Clustered column chart | Category: `Age Group`; value: `Total Patients` |
| Clustered column chart | Category: `BP Risk Category`; value: `Total Patients` |
| Bar chart | Category: `Age Group` |

The page title explicitly references DAX calculated columns. The report metadata inspected for this README exposes the field names used by visuals, but not the underlying calculated-column expressions. Add the exact formulas from **Data view / Model view** before documenting individual DAX expressions.

### Page 3 — Analyze Smoking Patterns and Health Indicators

**Purpose:** Focus on smoking behaviour categories and selected health indicators.

| Visual | Fields / measures used |
|---|---|
| Clustered column chart | Category: `Smoking_Status`; value: `Average Cigarettes Per Day` |
| Area chart | `Diagnosed_Organ`, `Health_Condition` |
| Donut chart | Category: `Smoking_Status`; value: `Total Patients` |
| Clustered column chart | Category: `BP Risk Category`; value: `Average Cholesterol` |

### Page 4 — Analyze Patient Demographics and Health Patterns

**Purpose:** Explore patient age grouping and smoking-exposure/health-condition categories.

| Visual | Fields / measures used |
|---|---|
| Treemap | Group: `Age Group`; value: `Current Smokers` |
| Pie chart | `Estimated Smoking Exposure Level`, `Health_Condition` |

## 5. Data Model: Fields and Measures Referenced

The report visuals reference the model table **`Smoking_Health_Analysis`**.

### Fields referenced by report visuals

| Field | How it is used in the report |
|---|---|
| `Age Group` | Patient-count comparison and current-smoker treemap segmentation |
| `BP Risk Category` | Patient-count distribution and average-cholesterol comparison |
| `Smoking_Status` | Patient distribution and average cigarettes-per-day comparison |
| `Diagnosed_Organ` | Combined-category analysis with health condition |
| `Health_Condition` | Combined-category analysis and exposure-level comparison |
| `Estimated Smoking Exposure Level` | Pie-chart category alongside health condition |

### Measures referenced by report visuals

| Measure | Report usage |
|---|---|
| `Total Patients` | Patient-count cards/charts by age group, blood-pressure risk category, and smoking status |
| `Current Smokers` | Summary card and age-group treemap |
| `Patients with Recorded Organ Category` | Summary card |
| `Patients with Recorded Health Condition` | Summary card |
| `Average Cholesterol` | Comparison across blood-pressure risk categories |
| `Average Cigarettes Per Day` | Comparison across smoking-status categories |

The measure names are copied from the report's visual bindings. Their precise DAX definitions, aggregation logic, handling of blank values, and filter-context behaviour must be checked in the model before publishing formula-level explanations.

## 6. Suggested Analysis Questions

The existing report layout can be used to investigate questions such as:

1. How is the patient count distributed across the available age groups?
2. How many records are classified under each smoking-status category?
3. How does the average cigarettes-per-day measure vary by smoking status?
4. How does average cholesterol vary across the modeled blood-pressure risk categories?
5. How are current smokers segmented across age groups?
6. How are diagnosed-organ and health-condition categories represented in the report?
7. How are estimated smoking-exposure categories represented alongside health conditions?
8. How many records have a recorded organ category or health condition, according to the report's measures?

These are analysis questions, not findings. Actual answers require inspecting the report with its data loaded and recording the resulting values.

## 7. Key Performance Indicators

The report includes the following KPI-style measures:

- **Total Patients**
- **Current Smokers**
- **Patients with Recorded Organ Category**
- **Patients with Recorded Health Condition**

It also includes two average-value measures used in charts:

- **Average Cholesterol**
- **Average Cigarettes Per Day**

No KPI totals, percentages, averages, rankings, or trend values are included in this README because those numeric results were not verified from the report-definition metadata.

## 8. Power BI Data Preparation and Calculation Details — To Complete

Power BI is the only tool used for this project. Before documenting specific data-preparation steps or calculation logic, inspect the PBIX in Power BI Desktop and fill in this section with verified details. Power Query Editor and DAX are Power BI capabilities; they are not separate tools in the Tools section.

### Data source details

- Dataset name: **To verify**
- Dataset publisher / owner: **To verify**
- Source URL or file location: **To verify**
- Date range covered: **To verify**
- Number of rows: **To verify**
- Number of columns: **To verify**
- Refresh date: **To verify**

### Data preparation steps inside Power BI

Use **Transform data** in Power BI Desktop to inspect the query steps. Document only steps that are actually present, for example:

- Source connection and imported table(s)
- Changed data types
- Removed or retained columns
- Null / blank handling
- Duplicate handling
- Text standardization
- Added custom or conditional columns
- Any merge, append, or grouping operation

### DAX calculations inside Power BI

DAX is the formula language available within Power BI. It is not an additional software tool. Copy the exact definitions from the model for:

- `Age Group`
- `BP Risk Category`
- `Total Patients`
- `Current Smokers`
- `Patients with Recorded Organ Category`
- `Patients with Recorded Health Condition`
- `Average Cholesterol`
- `Average Cigarettes Per Day`

Confirm which of the listed items are calculated columns versus measures. The report bindings identify measure references and column references, but this README does not substitute for the model's DAX expressions.

## 9. How to Open the Project

1. Install or open **Microsoft Power BI Desktop**.
2. Open `Smoking and Health Analysis Dashboard Power BI(2).pbix`.
3. Wait for the report and model to load.
4. Navigate through the four report tabs:
   - `1 - Analyze Overall Patient Health Using KPIs`
   - `2 - Create Calculated Columns Using DAX`
   - `3 - Analyze Smoking Patterns and Health Indicators`
   - `4 - Analyze Patient Demographics and Health Patterns`
5. Within Power BI Desktop, use **Transform data** to inspect the source connection and any query steps.
6. Within the same Power BI application, use **Model view / Data view** to verify the table structure, relationships, calculated columns, and measures.

If Power BI prompts for credentials or a source path, use the authorized source details associated with the original dataset. Do not publish credentials or private data-source paths in the repository.

## 10. Recommended Repository Structure

```text
project-4-smoking-health-analysis/
│
├── README.md
├── Smoking and Health Analysis Dashboard.pbix
├── screenshots/
│   ├── 01-overall-patient-health.png
│   ├── 02-dax-calculated-columns.png
│   ├── 03-smoking-patterns-health-indicators.png
│   └── 04-patient-demographics-health-patterns.png
│
└── documentation/
    ├── data-dictionary.md
    └── dax-measures.md
```

Only add screenshots, data dictionaries, and formula documentation after they have been produced and checked. Do not commit confidential or personally identifiable patient data.

## 11. Limitations and Responsible Interpretation

- This is an exploratory dashboard, not a clinical decision-support system.
- Charts can show distributions and associations in the dataset; they do not prove that smoking caused a specific health outcome.
- Category labels such as `BP Risk Category` and `Estimated Smoking Exposure Level` should be interpreted using the dataset's documented definitions, not assumed clinical thresholds.
- The source, sample size, data collection method, population coverage, and time period must be documented before making general claims.
- If the source data contains personal or sensitive health information, remove or anonymize it before sharing the PBIX or screenshots publicly.
- Confirm the DAX logic and the treatment of missing values before interpreting the KPI cards.

## 12. Future Improvements

These are potential enhancements, not features verified as already implemented:

- Add a documented dataset source and data dictionary.
- Add report screenshots and a short walkthrough GIF/video.
- Document the exact DAX formulas and data-preparation steps performed within Power BI.
- Add slicers for relevant dimensions only where the underlying data supports them.
- Add data-quality indicators for missing or unclassified records.
- Add definitions/tooltips for blood-pressure risk and smoking-exposure categories.
- Add a methodology section describing population, sample size, and limitations.
- Validate all displayed metrics against an independent calculation.

## 13. Portfolio Summary

**Smoking and Health Analysis Dashboard | Power BI**  
Created a four-page Power BI report to explore patient KPIs, smoking-status patterns, age-group segmentation, blood-pressure risk categories, cholesterol measures, cigarettes-per-day measures, diagnosed-organ categories, and health-condition/exposure categories. The report uses KPI cards, clustered charts, area charts, a combo chart, a donut chart, a treemap, and a pie chart.

> Add verified dataset details, DAX formulas, screenshots, and actual analytical findings before describing this project as fully validated or production-ready.

## 14. Suggested Resume Entry

**Smoking and Health Analysis Dashboard | Power BI**

- Developed a multi-page Power BI report to explore patient demographics, smoking-status distributions, and selected health indicators.
- Used KPI cards and multiple chart types to present patient counts, current-smoker counts, average cholesterol, and average cigarettes-per-day measures.
- Organized analysis across four report pages covering overall patient KPIs, DAX calculated-column analysis, smoking patterns, and demographic/health patterns.

Mention DAX calculations in a resume only if you personally created them in Power BI and can explain the relevant calculated columns and measures. The only software tool to list for this project is Microsoft Power BI.

---

**Project status:** Dashboard file supplied; report structure and visual field bindings inspected. Microsoft Power BI is the only tool used/listed. Dataset provenance, transformation steps within Power BI, DAX definitions, data relationships, and numerical findings still need validation in Power BI Desktop.
