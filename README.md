# Cafe-Sales-Data-Pipeline
This repository contains the data cleaning and preparation pipeline for the cafe_sales dataset. The pipeline takes the raw, messy sales export (raw_cafe_sales.csv) and produces a cleaned, analysis-ready dataset (Cleaned_Cafe_Sales.csv) by handling missing values, correcting data types, removing duplicates, and flagging anomalies.

# Setup Instructions

Follow these steps to get the pipeline running on your own machine or in Google Colab:

# 1. Clone the repository
bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
Get the raw data The raw data file (raw_cafe_sales.csv) is included in the data/ folder. If it's stored externally (e.g. Google Drive), download it and place it in data/ before running the notebook.
Open the notebook in Google Colab
Go to Google Colab
Select File > Open notebook > GitHub
Paste the repository URL and select notebooks/cafe_sales_cleaning.ipynb
Alternatively, upload the .ipynb file directly if you downloaded the repo locally.
Upload/mount the data
If prompted, upload raw_cafe_sales.csv to the Colab session, or
Mount your Google Drive and update the file path in the first cell to point to the dataset's location.
Run the cleaning script
Run all cells in order (Runtime > Run all).
The notebook will process the raw data and write the cleaned output to Cleaned_Cafe_Sales.csv in the same directory (or data/ folder, depending on the path set in the notebook).
Verify the output
Cross-check the result against docs/UAT_Checklist_Cafe.xlsx to confirm the cleaned data passes the agreed test cases.
Dependencies

The notebook relies on the following Python libraries (most are pre-installed in Colab by default):

Library	Purpose
pandas	Data loading, cleaning, transformation
numpy	Numerical operations, handling missing data
matplotlib	Visualizing anomalies / trends
openpyxl	Reading/writing Excel files (UAT checklist)

If running locally instead of Colab, install them with:

bash
pip install pandas numpy matplotlib openpyxl
