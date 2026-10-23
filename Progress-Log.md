## Week of [September 14th-20th]
**Focus:** Getting up to speed and defining scope, understanding the project space, and analyzing the tools/skills needed.

**Completed:**
- Got oriented on the project's core tools and skills needed: pandas/Python for data science work, plus enough background on SCADA/ICS concepts (CIP, Modbus, testbed architecture) to work with the data meaningfully.
- Defined project scope: clarified what falls under my data science role (modeling and dataset analysis) versus what's out of scope entirely
- Set up the wiki structure to document the project as it develops (Home, Literature Review, Project Scope, Background, Data Sources, Progress Log).

## Week of [September 21st-27th]
**Focus:** Scoping the project and literature review, no coding yet, this week to define scope before starting the technical work next week.

**Completed:**
- Reviewed and summarized the ANDVI paper (passive SCADA/ICS device fingerprinting + vulnerability mapping); added to **Literature Review** page.
- Identified the key gap ANDVI leaves open: no validation of real operational impact, no environment-specific relevance beyond device identity.
- Drafted **Project Scope** page, separating in-scope vs. out-of-scope work for my data science role specifically.
- Set up **Wiki** structure in GitHub (Home, Literature Review, Project Scope, Background, Data Sources, Progress Log).

**Next:**
- Continue literature review: LLM-based vulnerability prioritization, asset-aware vulnerability management, and other ICS testbed dataset papers.
- Inventory the ~4GB fuzzing dataset (file types, sizes, structure).
- Begin exploratory pandas pass on the dataset once inventoried.    

## Week of October 19, 2026
**Focus:** Setting up Python and taking inventory of the dataset.

**Done:**
- Set up Python, pandas and Jupyter.
- Downloaded all 18 fuzzing data files (about 4.2 GB, 18.6 million rows).
- Built an inventory of every file: size, rows and columns.
- Checked that column names match across files. 13 match; 5 have `recursion_level` instead of `is_tag`.
- Summarized each file: duplicate rows, tag changes and controller status values.

**Found:**
- **Notebook:** `Research.ipynb` (uploaded to repository root / `notebooks/`)
- **Action:** Audited and inventoried all 18 fuzzing telemetry CSV files (`fuzzing_data_01.csv` through `fuzzing_data_18.csv`).
- **Key Findings:**
  - **Volume & Duplication:** 18,588,041 total rows across all files; 17,922,610 are exact duplicates (96.4% duplication rate). Deduplication reduces the active working dataset to 665,431 unique rows.
  - **Schema Divergence:** Files `05`, `07`, `08`, `09`, and `10` include `recursion_level` instead of `is_tag`.
  - **PLC Status Coding:** Controller status is inconsistently encoded across files (strings `['Error', 'Triggered', 'Unknown']`, numeric `0`, and code `6031`).

**Next week:**
- Wait for answers from Stacy on what `label`, `recursion_level` and the status value 6031 mean.
- Start a second notebook that cleans the duplicates, file by file.
- Look at the distinct tag-change events and which commands cause them.         