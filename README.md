# Guest Feedback Data Analysis Using Excel
A comprehensive hotel guest feedback analysis project demonstrating advanced Excel skills including pivot tables, data visualization, trend analysis, and business intelligence.

---

## Table of Contents

- [Overview](#overview)
- [Dataset](#dataset)
- [Business Questions](#business-questions)
- [Key Features](#key-features)
- [Analysis & Insights](#analysis--insights)
- [Project Structure](#project-structure)
- [How to Use](#how-to-use)
- [Results](#results)
- [Author](#author)

---

## Overview

This project analyzes **1,947 guest feedback records** from a hotel to uncover actionable insights about customer satisfaction, service quality, and operational performance.

**Duration:** 2020 - 2022  
**Records Analyzed:** 1,947 guests  
**Service Categories:** Staff, Room, Restaurant, Facility

---

## Dataset

The dataset contains comprehensive guest feedback with 14 attributes:

| Column | Description | Data Type |
|--------|-------------|-----------|
| ID | Unique guest identifier | Integer |
| Full Name | Guest name | Text |
| Gender | Guest gender (Male/Female) | Categorical |
| Date of Birth | Guest birth date | Date |
| Checkout Date | Hotel checkout date | Date |
| Purpose | Visit reason (Business/Vacation/Function) | Categorical |
| SOURCE | How guest found hotel | Categorical |
| Overall Experience | Experience rating (1-5) | Integer |
| NPS RATING | Net Promoter Score (0-10) | Integer |
| NPS CATEGORY | Promoters/Passives/Detractors | Categorical |
| Feedback | Specific feedback topic | Text |
| Feedback Category | Service area (Staff/Room/Restaurant/Facility) | Categorical |
| Rating | Text rating description | Categorical |
| Rating Range | Numeric rating (1-5) | Integer |

---

## Business Questions

This analysis answers 10 critical business questions:

### Question 1: Guest Purpose Distribution
How many guests came for each purpose, and which purpose has the highest number?
- Created column chart visualization
- Analyzed Business vs Vacation vs Function guests

### Question 2: Gender Demographics
Which gender has a higher percentage?
- Pie chart showing gender distribution
- Percentage breakdown analysis

### Question 3: NPS Category Analysis
What percentage of guests fall into each NPS category?
- Promoters (9-10): Highly satisfied
- Passives (7-8): Neutral
- Detractors (0-6): Unsatisfied

### Question 4: Service Quality Comparison
Which feedback category has the highest average overall experience score?
- Compared Staff, Room, Restaurant, and Facility ratings
- Identified best and worst performing areas

### Question 5: Purpose Count Pivot Analysis
Total count of guests for each purpose
- Professional pivot table summary
- Grand totals and breakdowns

### Question 6: NPS by Purpose
Average NPS Rating for each guest purpose
- Identified which guest type is most satisfied
- Purpose-based satisfaction analysis

### Question 7: Experience Rating by Category
Which feedback category has the best overall experience rating?
- Pivot table comparison
- Service area ranking

### Question 8: Visual NPS Analysis
Visualize NPS ratings based on guest's purpose of stay
- Pivot chart creation
- Clear visual insights

### Question 9: Trend Analysis Over Time
How have NPS ratings changed over the years?
- Line chart with trend line
- Yearly satisfaction patterns
- Time-based insights

### Question 10: Rating Distribution Analysis
Relationship between Feedback Category and Rating Range
- Cross-tabulation analysis
- Complaint pattern identification
- Quality distribution across service areas

---

## Key Features

### Data Visualization
- 8+ Professional Charts (Column, Bar, Pie, Line)
- Clear Visual Insights
- Interactive Pivot Charts

### Statistical Analysis
- Descriptive statistics (mean, count, percentages)
- Trend analysis over time
- Comparative analysis across categories
- Cross-tabulation studies

### Business Intelligence
- Executive summary with key metrics
- Actionable recommendations
- Pattern recognition
- Performance benchmarking

---

## Analysis & Insights

### Key Findings

**Guest Segmentation**
- Dominant segment identified with growth opportunities
- Strategy recommendations for targeting

**Satisfaction Levels**
- NPS distribution analyzed
- Conversion strategies for Passives and Detractors

**Service Performance**
- Top performing service category identified
- Areas requiring improvement highlighted
- Competitive advantages recognized

**Temporal Trends**
- Improvement/decline patterns analyzed
- Future outlook predictions

### Business Recommendations

1. **Prioritize Weak Areas** - Focus resources on lowest-rated service category
2. **Leverage Strengths** - Market top-performing service areas
3. **Guest-Type Optimization** - Target marketing to most satisfied segments
4. **Continuous Improvement** - Implement quarterly trend monitoring
5. **Detractor Conversion** - Service recovery protocols

---

## Project Structure

```
excel-hotel-feedback-analysis/
│
├── README.md
├── data/
│   └── customer_feedback.csv
├── analysis/
│   └── Guest_Feedback_Analysis_Complete.xlsx
└── documentation/
    └── Excel_mini_project.pdf
```

### Excel Workbook Structure (12 Sheets)

| Sheet # | Name | Content |
|---------|------|---------|
| 1 | Executive Summary | Key metrics and recommendations |
| 2 | Raw Data | Complete dataset |
| 3 | Q1 - Purpose Count | Purpose analysis with column chart |
| 4 | Q2 - Gender Distribution | Gender breakdown with pie chart |
| 5 | Q3 - NPS Categories | NPS distribution with pie chart |
| 6 | Q4 - Experience by Category | Service comparison with bar chart |
| 7 | Q5 - Pivot Purpose Count | Pivot table for purposes |
| 8 | Q6 - Pivot NPS by Purpose | NPS pivot analysis |
| 9 | Q7 - Pivot Exp by Category | Experience pivot table |
| 10 | Q8 - Chart NPS by Purpose | Pivot chart visualization |
| 11 | Q9 - Trend Analysis | Time-based trend with line chart |
| 12 | Q10 - Feedback by Rating | Rating distribution analysis |

---

## How to Use

### Prerequisites
- Microsoft Excel 2016 or later

### Steps

1. Clone the repository
   ```bash
   git clone https://github.com/architakulkarni10/excel-hotel-feedback-analysis.git
   ```

2. Open `analysis/Guest_Feedback_Analysis_Complete.xlsx`

3. Navigate through sheets:
   - Start with Executive Summary
   - Review Q1-Q10 for detailed analysis
   - Explore charts and pivot tables

---

## Results

### Quantifiable Outcomes

| Metric | Value |
|--------|-------|
| Total Records Analyzed | 1,947 |
| Time Period Covered | 2020-2022 (3 years) |
| Service Categories Evaluated | 4 |
| Visualizations Created | 8+ charts |
| Pivot Tables Built | 6 tables |
| Business Questions Answered | 10 questions |
| Actionable Recommendations | 5 initiatives |

---

## Skills Demonstrated

**Technical Skills:**
- Advanced Excel (Pivot Tables, Charts, Formulas)
- Data Visualization
- Statistical Analysis
- Data Cleaning & Transformation

**Analytical Skills:**
- Trend Analysis
- Comparative Analysis
- Pattern Recognition
- Business Intelligence

**Business Skills:**
- KPI Development
- Executive Reporting
- Insight Generation
- Strategic Recommendations

---

## Author

**Archita Kulkarni**

- GitHub: [@architakulkarni10](https://github.com/architakulkarni10)
- LinkedIn: [linkedin.com/in/architakulkarni10](https://linkedin.com/in/architakulkarni10)

---

## License

This project is available for educational and portfolio purposes.

---

## Acknowledgments

Completed as part of Data Analytics Professional Development Course

---

**Last Updated:** February 2026
