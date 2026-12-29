Invoice Data Extractor (Version 1.1)

An automated workflow built in Make.com that monitors incoming supplier invoice emails in Gmail, extracts structured fields using AI without guessing, checks for duplicate invoices, and routes invoices into a Google Sheets register based on plain business rules.

What It Solves

Supplier invoices often arrive as emails with key details buried in free text. Manually retyping them leads to typos, duplicate entries, missed due dates, and unusually large or incomplete bills slipping through unnoticed.


### What's New in This Version

* **Duplicate Invoice Prevention:** Checks existing rows in Google Sheets by matching both **Supplier** (Column B) and **Invoice Number** (Column C) before routing, automatically skipping repeat emails.
  
* **Overdue Tracking & Highlighting:** Added conditional formatting on `Invoice Register` (`A2:I029`) to highlight unpaid past-due rows in red, plus an **`Overdue`** summary tab that dynamically calculates days overdue.

* **Cleaner Alert Formatting:** Fixed the high-value email alert template so the `Supplier:` label displays cleanly alongside the extracted supplier name.


How It Works

1. Gmail Trigger: Watches your inbox for incoming invoice emails and passes the content to Make.
   
2. AI Extraction (Zero Guessing): Extracts supplier, invoice_number, invoice_date, due_date, currency, and total into structured JSON. Any detail not explicitly stated in the email is returned as MISSING instead of guessed.

3. Duplicate Check: Searches Invoice Register for any existing row matching both Supplier and Invoice Number. If a match is found (Total number of bundles > 0), the workflow stops so duplicates are never logged.

4. Rule-Based Router: Make (not the AI) evaluates new invoices and routes each one into one of three paths:
	• Needs Review: Flags invoices missing a supplier, invoice number, or valid total.
	• Large (Approval Needed): Flags invoices of 1,000 or more and sends an instant email alert.
	• Normal: Logs standard, complete invoices automatically.

5. Error Handling: Catches unreadable emails or JSON parsing failures and logs them to the tracker for manual review.
(Tested against duplicate resends, vague dates—preserved as MISSING—and prompt-injection attempts inside email text.)

Setup Instructions (~3 Minutes)


1. Copy the Invoice Tracker Sheet

• Click here to make your own private copy in Google Drive: https://docs.google.com/spreadsheets/d/13V9TMCvqmL8ZSPd911gCocHMn5SNc4IcR1TU97ZjOuo/copy

• Keep the main tab named Invoice Register and the second tab named Overdue so column mappings and formulas align automatically.

• (Tip: Once your copy opens, copy your own Spreadsheet ID from the URL bar, the string between /d/ and /edit, if you prefer pasting it manually into Make.)

• It may look something like this: "13V9TMCvqmL8ZSPd911gCocHMn5SNc4IcR1TU97ZjOuo"

• When in Make, go to modules 5, 8, and 7, and under the "Search Method" tab, click the drop-down until you see the "Enter manually" option. Click it, and you should see a new drop-down just below that asks for the Spreadsheet ID. That is where you paste the URL above.

(It is very important to note: you are not pasting the full URL, just the ID)

2. Download the Make Blueprint

• Click on Invoice_Data_Extractor_Template.json in the file list above.

• Click the Download raw file icon (the downward arrow in the top-right corner of the code box).

3. Import & Connect in Make.com

• Log into Make.com (the free plan works) and click + Create a new scenario.

• Click the More (...) menu on the bottom toolbar -> Import Blueprint, and upload Invoice_Data_Extractor_Template.json.

• Connect your accounts and configure your modules:

- Both Gmail Modules (2 total): Connect your Gmail account in Module 1 (Watch Emails) and Module 6 (Send an Email on the "Large" route).
  
- Alert Email Recipient: In Module 6 (Gmail - Send an Email), replace the placeholder your-email@example.com in the To field with your own email address.

-  All 5 Google Sheets Modules: Connect your Google account and select your copied Invoice Register spreadsheet in:

	* Module 11 (Search Rows duplicate check) before the Router
	 
	* All four Add a Row modules (top Needs review route, middle Normal route, bottom Large route, and the Error handler route)
 
	* AI Module (Module 2): Connect your Make AI Toolkit (or preferred LLM connection).
   
4. Click Save.

Testing & Known Quirks

1. Wait for Inbox Delivery Before Running: After sending a test invoice email (or having it sent to you), wait until the email actually arrives in your Gmail INBOX before clicking Run once in Make.
   
2. Test Checklist:

	• Normal Invoice (< 1,000): Logs 1 row with status Logged.

	• Duplicate Invoice: Re-send the exact same supplier and invoice number -> blocked by the duplicate check (0 new rows added).

	• High-Value Past-Due Invoice (>= 1,000): Logs 1 row with status Approval needed and sends 1 alert email.

4. Note on Overdue Red Highlighting: Because incoming dates from the Make API can occasionally be stored as plain text strings in Google Sheets rather than numeric date values, a newly logged past-due row may not turn red (or appear on the Overdue tab) automatically until you double-click/re-enter the due date cell in Column E so Google Sheets parses it as a date.

  ---

## Tried It Out? Share Quick Feedback!
Have a suggestion, spotted a bug, or want this customised for your own workflow? 
Fill out the short form here: https://forms.gle/TWmgQ9J1aEMXq5d47

   
