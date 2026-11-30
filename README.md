# Review a refill-delivery checkout test

A refill-delivery service tested a simpler checkout (group B) against its current checkout (group A). You check that the test's data can be trusted, then write one short review note on what the approved evidence shows.

## The files

The files in `01_initial_review` are for the first part of the work.

- `test_plan.csv`: the plan agreed before the test. It has 27 rules, one on each row, each with a field name and a value. They say who is in the test, how the groups are checked, what counts as a finished checkout, the smallest useful gain, the p-value threshold, the guardrail and who decides.
- `assignment_log.csv`: every account the app put into a group, 1,600 rows. Columns: `account_id`, `checkout_id`, `variant` (the group), `assigned_at_utc`, `entry_surface` (where in the app the customer started checkout).
- `checkout_export_initial.csv`: the first export of checkout records. Columns: `account_id`, `checkout_id`, `variant`, `completion_at_utc`. A blank completion means no completion was recorded by the observation cutoff, the time the records were taken.
- `load.sql`: loads the three files above into SQLite. You do not have to use it.

The files in `02_reviewed_comparison` are for the second part, after you have checked the first export.

- `reviewer_signoff.csv`: the experiment reviewer's approval. It names the approved export, the files it covers and what it approves.
- `checkout_export_corrected.csv`: the approved export, with the same columns as the first export.
- `support_contacts.csv`: customer contacts with the support team. Columns: `contact_id`, `account_id`, `contact_type`, `contact_at_utc`. Take each account's group and start time from the assignment log.
- `analyst_test_output.csv`: the test result an analyst worked out from the approved export. It holds the counts for each group, the difference B minus A, the 95% interval, the p-value and the methods used.
- `load.sql`: loads the four files above into SQLite. You do not have to use it.

`review_note.md` is the note you fill in and hand in.

Every time is in UTC, written like `2026-09-07T08:15:00Z`. Every ID is text.

## How to start

1. Unzip the folder. Once one of the local tools below is in place, you need no internet and no account.
2. Choose how you will work.
   - **In a spreadsheet.** In LibreOffice Calc, create a workbook. Use **Sheet > Insert Sheet from File** for each CSV and choose comma as the separator. In the import preview, set the ID and time columns to **Text**. In Excel for Windows, use **Data > From Text/CSV**, choose comma and select **Do not detect data types** if shown. Otherwise use **Transform Data** to remove the automatic **Changed Type** step and set the ID and time columns to **Text** before loading. Start with the CSV files in `01_initial_review` and put each on its own sheet. Add the CSV files from `02_reviewed_comparison` as new sheets at the second part. Save your working in one workbook.
   - **In SQLite.** If Windows does not have SQLite, use the spreadsheet route above. Open a terminal in this folder and type `sqlite3 :memory:`. Then type `.read 01_initial_review/load.sql`. For the second part, type `.read 02_reviewed_comparison/load.sql` in the same session. Run each load once in a fresh session. Keep your own queries in a separate saved file, because the database closes when you leave SQLite.
   - **In Python** with pandas, if you already have it set up, in a notebook, read each CSV in `01_initial_review` with every column as text. Read the CSV files in `02_reviewed_comparison` the same way only when you reach the second part.
3. Start with the files in `01_initial_review`. Move to `02_reviewed_comparison` only after you have written the first section of the note.
4. Open `review_note.md` in any text editor and fill it in as you go.
