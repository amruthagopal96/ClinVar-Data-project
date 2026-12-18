# Stage 2: Data cleaning and preparation
The HCM subset was copied to a working Pandas DataFrame. Data types, missing values and duplicate records were inspected. Text columns were checked for leading or trailing whitespace. Missing annotations were retained rather than replaced with unsupported biological values.
The resulting HCM dataset contained 137 records and 18 original columns. A cleaned CSV export was created for subsequent analysis and database use.
Missing protein-change information and missing molecular-consequence annotations were tracked separately.
