Welcome to the com.castsoftware.uc.HLApplicationResultDownloader Wiki

CAST Highlight Results Downloader
This extension is used to download application result CSVs from CAST Highlight by providing a list of application names in a CSV file. An example applications.csv is included in the extension.

Prerequisites
* Python: Version 3.6 or later is required.
* pip: Install the required Python packages by running the following command:
* >pip install requests pandas
* Excel/CSV Reader: Required to read application names from the CSV file.
* API Key: A valid CAST Highlight API token is required.

Setup Instructions:
1. Edit the config.json file with the following fields:
![image](https://github.com/user-attachments/assets/11ffb0ea-548a-43d8-b656-2816fe7a516f)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Key | Description
-- | --
domainId | The CAST Highlight domain ID where the applications are located
HighlightAPIKey | The API token from your CAST Highlight instance
csv_file | Path to the applications.csv file containing the list of applications
outpu_csv | Path to the .csv file where the results ID for each application is stored
output_parent_folder | Directory where the application result CSVs will be downloaded and stored

</body></html><!--EndFragment-->
</body>
</html>

Run the Python script:
>python HL_CSV_Automation.py

Results
All application result CSVs will be downloaded into the exported_csvs root folder. Each application’s results will be stored as a separate ZIP file within its own subfolder.