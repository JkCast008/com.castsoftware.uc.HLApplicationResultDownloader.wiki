## Welcome to the Highlight Application Scan CSV Downloader wiki!

This extension is used to download application scan result CSVs from CAST Highlight by providing a list of application names in a CSV file. An example applications.csv is included in the extension.

### Key Benefits:
* Download CSV results in bulk across multiple applications.
* Simplifies HL application maintenance and backup processes.
* Saves time by eliminating the need to export results individually.

### Prerequisites
* **Python**: Version 3.6 or later is required.
* **pip**: Install the required Python packages by running the following command:
  >pip install requests pandas
* **Excel/CSV Reader**: Required to read application names from the CSV file.
* **API Key**: A valid CAST Highlight API token is required.

### Setup Instructions
1. Edit the config.json file with the following fields:
![image](https://github.com/user-attachments/assets/7e798214-9b9b-49b4-8586-d009333ab9b8)

**domainId**: `CAST Highlight domainId where all the apps are attached`

**HighlightAPIKey**: `API token from CAST Highlight instance`

**csv_file**: `Path to the applications.csv file where all the applications are listed`

**outpu_csv**: `Path to the .csv file which has results id for each app`

**output_parent_folder**: `Path to the directory where all the apps’ results are exported`

2. Run the Python script:
   > python HL_CSV_Automation.py

### Results
All application result CSVs will be downloaded into the exported_csvs root folder. Each application’s results will be stored as a separate ZIP file within its own subfolder
