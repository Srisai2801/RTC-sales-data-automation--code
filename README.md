🚀 Overview

This project focuses on automating the extraction and tracking of RTC (Ready-To-Cook) category sales data from a comprehensive sales dataset using Google Apps Script.

The automation identifies and filters RTC-specific records from a centralized Sales Data sheet and updates a dedicated RTC Dump Tracker sheet with key operational metrics such as Date, Quantity Supplied, Sales Quantity, and Dump Quantity.

This solution significantly reduces manual effort, improves data accuracy, and enables efficient tracking for business decision-making.

🧠 Problem Statement

In real-world sales environments, datasets often contain multiple product categories consolidated into a single sheet. Extracting insights for a specific category such as RTC involves:

Repetitive manual filtering
High chances of human error
Inefficient daily reporting workflows
Lack of real-time updates

This creates bottlenecks in tracking critical metrics like dump quantity and sales performance.

🎯 Objective

To develop an automated solution that:

Filters RTC category data from a master dataset
Extracts relevant performance metrics
Updates a tracking sheet dynamically
Eliminates manual intervention

✅ Solution Approach

The solution uses Google Apps Script to automate the entire workflow:

Connect to the active spreadsheet
Read data from the Sales Data sheet
Dynamically identify required columns using headers
Filter rows where Category = RTC
Extract required fields:
Date
Qty Supplied
Sales Qty
Dump
Clear previous records in the tracker
Write updated filtered data into the RTC Dump Tracker

⚙️ How the Script Works
🔹 Step 1: Access Sheets

The script connects to:

Source sheet: Sales Data
Target sheet: RTC Dump Tracker
🔹 Step 2: Validate Data
Ensures both sheets exist
Checks if sufficient data is available
🔹 Step 3: Identify Columns

Column indices are dynamically fetched using header names:

Category
Date
Qty Supplied
Sales Qty
Dump

This ensures flexibility even if column positions change.

Step 4: Filter RTC Data
Converts category values to uppercase
Matches rows where category equals "RTC"
🔹 Step 5: Data Transformation

Extracts only relevant columns and structures them for output.

🔹 Step 6: Update Tracker Sheet
Clears old data
Writes headers
Inserts fresh filtered data

🛠️ Setup Instructions
Open your Google Sheet
Navigate to Extensions → Apps Script
Paste the script into the editor
Save the project
Run the function syncRTCData()
🔄 Optional Automation

Set triggers for automatic execution:

Time-driven trigger (daily updates)
On-edit trigger (real-time updates)
📈 Key Benefits
⏱️ Eliminates manual filtering effort
📊 Enables focused category-level tracking
🔁 Provides consistent and repeatable reporting
❌ Minimizes human errors
⚡ Improves operational efficiency
🔍 Use Cases
FMCG and retail sales tracking
Inventory and wastage (dump) analysis
Category-wise performance monitoring
Internship and business analytics projects
Automated reporting workflows

🚀 Future Enhancements
🔹 Extend support for multiple categories (dynamic selection)
🔹 Build dashboards using Google Data Studio / Power BI
🔹 Add automated email alerts for high dump values
🔹 Implement data validation and anomaly detection
🔹 Integrate with external data sources (APIs / databases)
🔹 Schedule advanced reporting with summaries and insights
