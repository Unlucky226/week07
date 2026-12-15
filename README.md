# Project 7: evaluate and tune end to end

Dataset: 10,000 Lending Club loans from January to March 2018 (OpenIntro loans_full_schema, mirrored on Rdatasets). pipeline.py downloads it automatically on first run, so an internet connection is needed. Task: flag applications that will be graded D to G (18.5% of loans) for manual review.

To run: install numpy, pandas, scipy, matplotlib and scikit-learn 1.4 or newer, keep pipeline.py and common.py in this folder, then run analysis.ipynb (about 2 minutes) followed by checks.ipynb (about 3 minutes). checks.ipynb reads chosen_model.json, which analysis.ipynb writes.

Files: analysis.ipynb is the full sequence (decision, audit, time split, metric, search, single test evaluation); checks.ipynb is the five verification checks and never touches the test set; report.md is the six-section write-up; pipeline.py is Project 4's preprocessing, reused unchanged; common.py is the loading, split and search code shared by both notebooks.

Seed 42 throughout; the test set is every loan issued in March 2018 and is scored once, in section 7 of analysis.ipynb.
