# Employee Retention and Job Satisfaction Analysis

Introduction to Data Mining project analyzing patterns associated
with employee job satisfaction and turnover using KNIME.

- **Student:** Gregory Opie
- **Project format:** Individual
- **Course:** Introduction to Data Mining
- **Software:** KNIME

## 1. Contribution Log

| Member Name | Key Responsibilities | Deliverables/Nodes Owned | Percentage Effort |
| --- | --- | --- | --- |
| Gregory Opie | Data profiling, preparation, analysis, visualization, and documentation | Week 2: CSV Reader, Statistics, GroupBy nodes, Bar Charts, audit report, and checklist. Week 3: Binner, three Rule Engines, two One to Many nodes, Number to String, preparation Metanode, CSV Writer, and Boolean matrix. Week 4: Create Bit Vector, Association Rule Learner (Borgelt), Row Filter, Sorter, Column Combiner, association mining Metanode, CSV Writer, and exported turnover rules. Week 5: Low-satisfaction filtering and ranking branch, exported satisfaction rules, baseline comparisons, rule interpretation, and Satisfaction Driver Report with three HR policy recommendations. | 100% |

### Week 2 Progress

- Inspected 14,999 records and 10 features.
- Documented data types, missing values, numerical summaries, and unique values.
- Created Salary, PromotionLast5years, and WorkAccident distribution charts.
- Identified 3,008 repeated rows for further investigation.
- Uploaded the dataset, exported KNIME workflow, and audit report.

### Week 3 Progress

- Used Binner to create three equal-frequency bins for SatisfactionLevel,
  LastEvaluation, and AverageMonthlyHours.
- Used three Rule Engine nodes to label bins Low, Avg, and High.
- Used One to Many to encode categorical features as 0/1 indicators.
- Converted project counts and tenure to categories and encoded them.
- Grouped preparation nodes into an annotated Metanode.
- Successfully reran the preparation branch and exported the CSV.
- Validated 14,999 rows and 39 columns with no missing values
  or values other than 0 and 1.
- Uploaded the Week 3 workflow and Boolean matrix.

### Week 4 Progress

- Used Create Bit Vector to combine the 39 Boolean columns into
  a BitVector using a global threshold of 1.
- Used Association Rule Learner (Borgelt) with 5% minimum antecedent
  support, 70% minimum confidence, and set sizes of 2–3.
- Generated 75 association rules.
- Used Row Filter to retain LeftCompany outcomes with whole-rule
  support of at least 5%, leaving five rules.
- Used Sorter to rank the rules by lift descending,
  then confidence descending.
- The highest-ranked turnover rule connects two projects and
  low satisfaction with LeftCompany, with 10.227% support,
  83.8% confidence, and 3.521 lift.
- Added explanatory node comments and grouped the mining pipeline
  into a Metanode.
- Used Column Combiner to convert the Antecedent list into text
  for CSV export.
- Exported and uploaded Employee_Retention_Week4.knwf and
  Employee_Retention_Week4_Rules.csv.

### Week 5 Progress

- Added a separate branch to retain rules with Consequent equal
  to Low_SatisfactionLevel and whole-rule support of at least 5%.
- Retained 16 of the 75 generated rules, a 78.7% reduction.
- Ranked the retained rules by lift descending, then confidence descending.
- Converted Antecedent into Antecedent_Text for CSV export.
- Exported Employee_Retention_Week5_Rules.csv and the complete
  Employee_Retention_Week5.knwf workflow.
- Renamed the shared Metanode Weeks 4–5 Association Mining
  and updated its annotations.
- Compared rule confidence with the overall low-satisfaction
  rate of 33.329%.
- Distinguished retrospective rules containing LeftCompany from
  rules that do not require departure status.
- Prepared the Satisfaction Driver Report with quantified comparisons,
  possible explanations, limitations, and three HR policy proposals.

### Week 5 Findings

All rules below have Low_SatisfactionLevel as the outcome.

#### Three Highest Ranked Rules Overall

| IF conditions | Support | Confidence | Lift |
| --- | ---: | ---: | ---: |
| Tenure category 3 and LeftCompany | 10.354% | 97.9% | 2.938 |
| Two projects and LeftCompany | 10.227% | 97.9% | 2.937 |
| LeftCompany and low evaluation | 10.501% | 97.5% | 2.926 |

These rules describe employees who already left. They provide
retrospective associations and do not demonstrate that dissatisfaction
can be predicted before departure.

#### Leading Rules Without Departure Status

| IF conditions | Support | Confidence | Lift |
| --- | ---: | ---: | ---: |
| Two projects and low monthly hours | 11.087% | 89.4% | 2.683 |
| Two projects and low evaluation | 11.147% | 89.4% | 2.681 |
| Two projects and tenure category 3 | 10.921% | 88.3% | 2.651 |

The overall low-satisfaction rate is 33.329%. The rates in these
three groups are approximately 56.1, 56.1, and 55.0 percentage
points higher than that baseline.

A lift of 2.683 means low satisfaction is about 2.68 times
as common in that group as in the full dataset.

These comparisons describe associations within the existing data.
They do not measure the effect of an HR intervention.

#### Proposed HR Policy Changes

1. **Review workload and role fit:** Use manager check-ins to investigate
   workload, project complexity, engagement, and opportunities to use
   skills, informed by the two-project and low-hours rule.
2. **Provide supportive performance development:** Offer clear
   expectations, coaching, feedback, and training, informed by the
   two-project and low-evaluation rule.
3. **Schedule career development conversations:** Discuss mentoring,
   growth, and internal opportunities, informed by the two-project
   and tenure-category-3 rule. Confirm tenure units before setting
   a calendar schedule.

These proposals should be piloted and evaluated using satisfaction
measurements before and after implementation. No policy effects
have been tested in this project.

## 2. Version Control and Infrastructure

- **Primary Communication Platform:** Individual project; progress documented in this README.
- **Weekly Review Day:** Tuesdays.
- **GitHub Repository:** https://github.com/xlopie/Employee-Retention-Analysis

## 3. Workflow Documentation

### KNIME Workflow Overview

The workflow loads JobSatisfaction.csv using CSV Reader.

The Week 2 branches provide statistical summaries and distribution
charts for salary, promotions, and workplace accidents.

The Week 3 Boolean Data Preparation Metanode uses Binner to create
three equal-frequency bins for satisfaction, evaluation, and monthly
hours. Three Rule Engines assign descriptive labels.

One to Many encodes the labeled bins, department, and salary.
Number to String converts project counts and tenure into categories,
which a second One to Many node encodes.

WorkAccident, LeftCompany, and PromotionLast5years remain as existing
binary indicators. CSV Writer exports the final 14,999-row,
39-column Boolean matrix with headers and without RowIDs.

The Weeks 4–5 Association Mining Metanode receives the Boolean matrix.
Create Bit Vector packages the indicators into a BitVector.
Association Rule Learner (Borgelt) generates 75 rules using the
configured support, confidence, and set-size settings.

The mining pipeline then splits into two branches:

- **Turnover branch:** Retains Consequent equal to LeftCompany
  and whole-rule support of at least 5%, producing five rules.
- **Satisfaction branch:** Retains Consequent equal to
  Low_SatisfactionLevel and whole-rule support of at least 5%,
  producing 16 rules.

Each branch uses Sorter to rank rules by lift, then confidence,
both descending.

Each Column Combiner converts the Antecedent collection into
Antecedent_Text and removes the original collection column.
Separate CSV Writers export the ranked rules with headers,
without RowIDs, and with Overwrite enabled.

### Key Annotations

- Salary Distribution, Promotion Distribution, and Work Accident
  Distribution identify the Week 2 chart branches.
- Comments explain each Week 3 preparation step.
- The Week 3 Boolean Data Preparation Metanode comment summarizes
  binning, labeling, and encoding.
- Mining node comments explain BitVector creation, rule generation,
  filtering, sorting, text conversion, and export.
- The Weeks 4–5 Association Mining Metanode comment summarizes
  both the turnover and low-satisfaction branches.

### Known Limitations

- Identical rows cannot automatically be treated as duplicate employees
  because the dataset does not contain employee IDs.
- Binary coding meanings and tenure units need confirmation.
- Low, Avg, and High bins represent relative groups within this dataset,
  rather than established HR thresholds.
- Association rules describe patterns in the current dataset;
  they do not establish causation or guarantee future outcomes.
- Rules containing LeftCompany cannot demonstrate prediction
  before departure.
- Rules without LeftCompany still require separate validation
  before use for prediction.
- Several retained rules describe overlapping groups of records.
- Confidence and lift were calculated on the same data used to
  discover the rules; no separate predictive validation is reported.
- Filtering reduced the number of rules but does not demonstrate
  improved predictive accuracy.
- Proposed HR policies have not been implemented or evaluated.
- File paths may need updating when running on another computer.
- Sensitivity checks and validation on separate data remain future work.

## 4. Individual Agreement and Attestation

**Name:** Gregory Opie

**Signature/confirmation:** G.Opie
