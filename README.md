#SynBiome — Client & Order Automation (Python)

A Python automation script (Jupyter Notebook) designed to manage client details and orders using Google Sheets & Google Drive APIs, with automatic .docx record generation.

#Features
Google Sheets Integration: Connects via Service Account (gspread + google-auth) to manage synbiome-client and synbiome-orders spreadsheets.
Automatic ID Generation: Generates sequential Client IDs and Order IDs (ORD-1, ORD-2, ...).
Document Generation: Automatically creates .docx record files for clients and orders using python-docx.
File Organization: Organizes generated order documents into a logs/ folder (os, shutil).
Interactive Menu: Simple CLI menu to add clients, register orders, and exit cleanly.

#Tech Stack
Python 3
Jupyter Notebook
gspread, google-auth, google-auth-oauthlib, google-auth-httplib2
python-docx

#How to Run Locally
Install the required libraries:
bash
pip install gspread google-auth google-auth-oauthlib google-auth-httplib2 python-docx
Create a Google Cloud Service Account, enable the Google Sheets and Google Drive APIs, and download your JSON key file (keep it private — never commit credentials to GitHub).
Share your synbiome-client and synbiome-orders Google Sheets with the Service Account email.
Update json_key_path in SynBiome.ipynb to point to your local JSON key and run the notebook.
