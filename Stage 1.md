# Stage 1: Data acquisition and inspection
The source dataset was downloaded from NCBI ClinVar on 30 October 2026 as a tab-separated export. The downloaded file contained 157 records and 18 columns. The analysis used publicly available variant annotations, including gene, condition, variant type, molecular consequence, germline classification and review status.
Initial inspection in Pandas checked the dataset dimensions, column names and distribution of recorded conditions. Filtering for “Hypertrophic cardiomyopathy” retained 137 records. The remaining 20 records were not included in the HCM-specific analysis.
The source file is preserved in the data folder. The notebook documents the filtering procedure.
