# Data-Driven UI & API Automation on Sauce Labs

This repository contains **UI automation tests using Selenium** and **API automation tests using Postman/Newman**, implemented with a **data-driven approach**.
---

## Project Structure

Data-Driven-UI-API-Automation/
├── README.md
├── requirements.txt
├── collection.json # Postman collection
├── testdata.csv # CSV test data for API tests
├── data/
│ └── testdata.xlsx # Excel test data for Selenium login tests
├── tests/
│ ├── login_test.py # Selenium login tests
│ └── defect_test.py # Selenium defect tests
├── utils/
│ └── excel_reader.py # Utility for reading Excel data
└── run_all_test.py # Run Selenium + Newman tests together

---
## Setup Instructions
### 1. Python Environment

```bash
python -m venv .venv
source .venv/Scripts/activate      # Windows
# or
source .venv/bin/activate          # macOS/Linux

pip install -r requirements.txt
2. Node.js and Newman
npm install -g newman
Running Tests
1. Run Selenium UI Tests Only
pytest tests/ -v
Uses data/testdata.xlsx for credentials
Generates console logs for each test case
Captures failures for known defects
2. Run Postman API Tests Only
newman run collection.json -d testdata.csv
Runs API tests iteratively based on CSV data
Output includes Test Case, Username, Expected, Actual

Optional HTML report:

newman run collection.json -d testdata.csv -r html
3. Run Selenium + API Tests Together
python run_all_test.py
Runs Selenium tests first
Runs Newman API tests next
Prints a final summary with pass/fail results
Test Data

Selenium Excel (data/testdata.xlsx)

Contains login credentials, expected results

Postman CSV (testdata.csv)

userID,username,password,expected
LOGIN-001,standard_user,secret_sauce,success
LOGIN-002,locked_out_user,secret_sauce,fail
LOGIN-003,wrong_user,wrong_pass,fail
