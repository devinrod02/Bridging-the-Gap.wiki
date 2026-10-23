## Week of October 19, 2026
**Focus:** Setting up Python and taking inventory of the dataset.

**Done:**
- Set up Python, pandas and Jupyter.
- Downloaded all 18 fuzzing data files (about 4.2 GB, 18.6 million rows).
- Built an inventory of every file: size, rows and columns.
- Checked that column names match across files. 13 match; 5 have `recursion_level` instead of `is_tag`.
- Summarized each file: duplicate rows, tag changes and controller status values.

**Found:**
- About 96% of rows are exact repeats.
- Controller status is coded four different ways, so the files can't be combined yet.
- Tag changes are rare in every file (0.28% to 0.83% of rows).

**Next week:**
- Wait for answers from Stacy on what `label`, `recursion_level` and the status value 6031 mean.
- Start a second notebook that cleans the duplicates, file by file.
- Look at the distinct tag-change events and which commands cause them.