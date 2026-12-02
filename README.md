# Systems and Methods for Big and Unstructured Data - Kickstarter Analytics Project

Repository for the Big and Unstructured Data project at **Politecnico di Milano** (Academic Year 2024-2025).

## Authors
- **Nizare El Ziani**
- **Andrea Grassi**

---

## Project Overview
This project investigates and analyzes a comprehensive dataset of **20,632 Kickstarter campaigns** (snapshot as of February 1, 2017) using **Elasticsearch** as the primary search and analytics engine. By leveraging Elasticsearch's advanced scoring systems, scripted queries, function scores, and bucket aggregations, the project extracts deep insights into crowdfunding dynamics, temporal trends, financial commitments, and text-based project features.

---

## Dataset & Attributes
The dataset encompasses several core and derived features:
* **Project Information:** `name`, `blurb`, `goal`, `state` (successful, failed, canceled, live, suspended), `pledged`, `backers_count`.
* **Temporal Attributes:** `created_at`, `launched_at`, `deadline`, `state_changed_at`.
* **Geographic & Monetary:** `country`, `currency`, `static_usd_rate`.
* **Derived Metrics:** 
  * Text lengths (`name_len`, `blurb_len`)
  * Time calculations (`create_to_launch`, `launch_to_deadline`)
  * Calendar breakdowns (`created_at_weekday`, `deadline_weekday`, hours, months, years)

---

## Implemented Elasticsearch Queries
The project implements **20 analytical queries and aggregations** (`/kickstart_revamped/_search`), covering:
1. **Top Countries:** Aggregation of projects by country (dominated by the US).
2. **Most Backed Projects:** Sorting projects by `backers_count`.
3. **Category Durations:** Average duration from launch to deadline across categories.
4. **Monthly Success Trends:** Analyzing project states across the 12 months of the year.
5. **Financial Commitments:** Total backers, successful projects, pledged money, and average per backer.
6. **Backer Correlation:** Comparing average backers between successful and failed projects.
7. **Success Ratios:** Calculating success percentages per category.
8. **Failed vs. Canceled:** Breakdown by category and country.
9. **Million-Dollar Projects:** Temporal heatmap distribution of projects raising over $1M.
10. **Optimal Durations:** Weighted average duration of successful projects based on backers.
11. **Yearly Evolution:** Total pledged funds and backers from 2009 to 2017.
12. **Custom Scoring & Ratios:** Using function scores (`log1p` and script scores) to evaluate pledged vs. goal.
13. **Text Similarity (`more_like_this`):** Finding projects with specific topic descriptions.
14. **Currency Exchange Impact:** Analyzing `static_usd_rate` across successful currencies.
15. **Holiday Launches:** Performance of projects launched during US holidays in 2015.
16. **Low-Budget Failures:** Analyzing failed projects with goals under $1,000.
17. **Political Events Impact:** Evaluating political/Trump election projects in 2016 vs. 2017.
18. **Economic Crisis Analysis:** Tech funding trends during the 2009–2012 global crisis.
19. **Environmentalism Focus:** Sorting green/climate-related blurbs by description length.
20. **Multi-Keyword Tech/Gaming Search:** Complex boolean queries matching game/VR keywords post-2015.

---

## Technologies Used
* **Elasticsearch:** Indexing, querying, complex aggregations, scripted scoring.
* **Kibana:** Exploratory data analysis, pie charts, data tables, geographic maps, and heatmaps.
* **REST API / JSON:** Query definitions.
