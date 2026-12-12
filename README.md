# Task 2 – Phishing Email Analysis

## Aim
To practise checking a suspicious email and identifying common phishing signs.

## What I checked
- Sender display name and email address
- SPF, DKIM and DMARC results shown by Google Admin Toolbox
- Link found in the email
- Attachment name and type
- Urgent wording in the subject

## Main observations
The display name was “PayPal Security”, while the sender address was `security@yznphish.com`.
The analyzer screenshot showed SPF, DKIM and DMARC as FAIL. The message listed an
attachment named `Invoice_Statement.pdf`. The URL contained `/secure/login`, but used
the reserved `.invalid` domain.

## Files
- `Task_2_Phishing_Email_Analysis_Report.pdf` – report and interview answers
- `header_analysis.webp` – screenshot of the header analyzer results
- `header_analysis_notes.txt` – notes from the screenshot
- `phishing_email_sample.txt` – sample email details
- `url_analysis.txt` – URL observations

## Tools
Google Admin Toolbox Messageheader, Notepad, Windows File Explorer and GitHub.

## Note about the sample
This is a synthetic training exercise. The `.invalid` URL is non-functional and the
PDF attachment was not opened. The sample notes are not a raw `.eml` file.
