
***
## Welcome to the com.castsoftware.uc.HLApplicationResultDownloader wiki!

## CAST Highlight Results Downloader
This extension is used to download applications csvs results from CAST Highlight by providing applications name in the csv as the input. Example applications.csv is attached in the extension.

### Prerequisites:
1. Python: Version 3.6+ is required.
2. pip: Install required Python packages. Run below CLI command.
      > pip install requests pandas
3. Excel: Required to read applications name from CSV.
4. API Key: Highlight API token

### Steps for Setup Instructions:
Edit config.json file
 
![image](https://github.com/user-attachments/assets/84a0581a-9a6d-4fcc-b4a9-cfafdbed5ffc)

**domainId**: `CAST Highlight domainId where all the apps are attached`

**HighlightAPIKey**: `API token from CAST Highlight instance`

**csv_file**: `Path to the applications.csv file where all the applications are listed`

**outpu_csv**: `Path to the .csv file which has results id for each app`

**output_parent_folder**: `Path to the directory where all the apps’ results are exported`

### Run Python Script:
> <toolDir>python HL_CSV_Automation.py

### Results
> All the applications csv results will be downloaded in the root folder **exported_csvs** as a zip for each application as a separate folder