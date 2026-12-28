# Invoice-data-extractor-Make-
AI-powered Make.com automation that extracts supplier invoices from Gmail, flags anomalies, and logs them to Google Sheets.

# Invoice Data Extractor (Make.com + AI)

An automated workflow built in **Make.com** that monitors incoming supplier invoice emails in Gmail, extracts structured fields using AI without guessing, and routes invoices into a Google Sheets register based on plain business rules.

---

## What It Solves
Supplier invoices often arrive as emails with key details buried in free text. Manually retyping them leads to typos, missed due dates, and unusually large or incomplete bills slipping through unnoticed.

## How It Works
1. **Gmail Trigger:** Watches your inbox for incoming invoice emails and passes the content to Make.
2. **AI Extraction (Zero Guessing):** Extracts `supplier`, `invoice_number`, `invoice_date`, `due_date`, `currency`, and `total` into structured JSON. Any detail not explicitly stated in the email is returned as `MISSING` instead of guessed.
3. **Rule-Based Router:** Make (not the AI) evaluates the extracted fields and routes every invoice into one of three paths:
   - **Needs Review:** Flags invoices missing a supplier, invoice number, or valid total.
   - **Large (Approval Needed):** Flags invoices of **1,000 or more** and sends an instant alert email.
   - **Normal:** Logs standard, complete invoices automatically.
4. **Error Handling:** Catches unreadable emails or parsing failures and logs them to the tracker for manual review.

*(Tested against vague dates—preserved as `MISSING`—and prompt-injection attempts inside email text.)*

---

## Setup Instructions (~3 Minutes)

### 1. Copy the Invoice Tracker Sheet
- Click here to save a private copy to your Google Drive: https://docs.google.com/spreadsheets/d/1lwgiWs9RNnY3G-OvFBdsSZfjlcR6B89ROq23TwWRNDw/edit?usp=sharing
  
- Keep the bottom tab named **`Invoice Register`** so column mappings align automatically.

### 2. Download the Make Blueprint
- Click on **`Invoice_Data_Extractor_Template.json`** in the file list above.
- Click the **Download raw file** icon (the downward arrow in the top-right corner of the code box).

### 3. Import & Connect in Make.com
1. Log into [Make.com](https://make.com) (free plan works) and click **+ Create a new scenario**.
2. Click the **More** menu on the bottom toolbar -> **Import Blueprint**, and upload `Invoice_Data_Extractor_Template.json`.
3. Connect your accounts across the modules:
   - **Module 1 (Gmail Watch):** Connect your Gmail account.
   - **All 4 Google Sheets Modules** *(top route, middle route, bottom route, and error handler)*: Connect your Google account and select your copied **Invoice Register** spreadsheet.
   - **Module 6 (Gmail Alert on the "Large" route):** Connect your Gmail and replace `your-email@example.com` with your own email address.
4. Click **Save**, run a test email, and enjoy

  ---

## Tried It Out? Share Quick Feedback!
Have a suggestion, spotted a bug, or want this customised for your own workflow? 
Fill out the short form here: https://forms.gle/TWmgQ9J1aEMXq5d47

   
