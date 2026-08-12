# Cafe-Sales-Data-Pipeline
This repository contains the data cleaning and preparation pipeline for the cafe_sales dataset. The pipeline takes the raw, messy sales export (raw_cafe_sales.csv) and produces a cleaned, analysis-ready dataset (Cleaned_Cafe_Sales.csv) by handling missing values, correcting data types, removing duplicates, and flagging anomalies.

# Setup Instructions

Follow these steps to get the pipeline running on your own machine or in Google Colab:

# 1. Clone the repository
   git clone https://github.com/<your-username>/<your-repo-name>.git cd <your-repo-name>

# 2. Get the raw data
  The raw data file (raw_cafe_sales.csv) is included in the git repository. download it and upload to drive.

# 3. Open the notebook in Google Colab
  - Go to google drive.
  - right click > open with..
    <img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4722f74c-1d02-42aa-81bf-ed49ea912faf" />
  - search for google colab
  - Install google colab
  - Upload the colab file to drive.
  - Double click the colab file to open.
# 4. Upload/mount the data
  - If prompted, upload raw_cafe_sales.csv to the Colab session.
  - Mount your Google Drive and update the file path in the first cell to point to the dataset's location.
# 5. Run all cells in order.
  - The notebook will process the raw data and write the cleaned output to Cleaned_Cafe_Sales.csv in the same directory.
# 6. Verify the output
  - Cross-check the result against docs/UAT_Checklist_Cafe.xlsx to confirm the cleaned data passes the agreed test cases.
# The notebook needs the following Python libraries
- Pandas, numpy, matplotlib,openpyxl
- If you're running locally, install them with;
pip install pandas numpy matplotlib openpyxl
