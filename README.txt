PERSONAL EXPENSE & CLAIM TRACKER
================================

This app stores your expenses in an Excel workbook named expenses.xlsx.
The app creates the workbook automatically the first time it runs and adds
five sample Singapore expenses so you can test the features immediately.

IMPORTANT: The app files belong in:
C:\pythoncourse\apps\01-ExpenseTracker

Your existing virtual environment is named venv_py314. It must stay outside
the app folder. Do not create or move it into the app folder.

NUMBERED SETUP STEPS
--------------------

1. Switch on your existing virtual environment first.
   Open Command Prompt and type exactly:
   activate
   This command works from any folder. Check that (venv_py314) appears at
   the start of the Command Prompt line before continuing.

2. Save the downloaded expense_tracker.zip file in:
   C:\pythoncourse\apps\01-ExpenseTracker

3. Unzip expense_tracker.zip into:
   C:\pythoncourse\apps\01-ExpenseTracker
   The folder should contain app.py and requirements.txt after extraction.

4. In Command Prompt, go to the app folder by typing:
   cd /d C:\pythoncourse\apps\01-ExpenseTracker
   Then install the app packages inside the active venv_py314:
   python -m pip install -r requirements.txt
   Check again that (venv_py314) appears at the start of the line.

5. Run the app from:
   C:\pythoncourse\apps\01-ExpenseTracker
   Type:
   python -m streamlit run app.py
   Streamlit will open the app in your browser. If it does not, use the
   Local URL printed in Command Prompt.

USING THE APP
-------------

- Add an expense in the left column and press Add expense.
- The right column shows Total Spent and Total by Category.
- Edit a cell in the table to change an expense.
- Tick or untick the Claimed checkbox to update its claim status.
- To delete rows, select them using the checkboxes at the left of the table
  and click the delete icon in the table toolbar.
- The app saves changes to expenses.xlsx in the same folder as app.py.

BACKUP
------

Close the app and copy expenses.xlsx to a safe backup location when needed.
Do not delete expenses.xlsx unless you want the app to create a fresh workbook
with the five sample expenses the next time it starts.
