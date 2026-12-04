# AMS Calling: uploading candidate files by SFTP

You upload a candidate file to a folder on our server. Our AI agent calls each candidate at the date and time in the
file, and the results appear in the same place. No email is needed.

## Connecting

| | |
|---|---|
| Protocol | **SFTP** (in FileZilla or WinSCP choose SFTP, not FTP or FTPS) |
| Server, port, username | as already sent to you |
| Login | your SSH key. Password login is not enabled. |

After you log in you see one folder, `uploads/`, and nothing else on the server.

## Folders

Everything is inside `uploads/`:

| Folder | What it's for |
|---|---|
| `uploads/inbox/` | **Upload your files here** (not into `uploads/` itself). |
| `uploads/send/` | The output sheet. Within about a minute of your upload, `<your file name>_<campaign>_RESULTS.csv` appears here: each candidate's scheduled call time, then each call's result as it finishes (it is replaced after each scheduled call time). When every call is done it is replaced by `<your file name>_<campaign>_FINAL.csv`. |
| `uploads/failed/` | `<your file name>_<campaign>_MISSED_CALLS.csv`: every candidate we couldn't reach (no answer or busy after the retry, failed, not called because of a problem in the row), with the reason. It is kept up to date with the output sheet. A file we can't use at all is also moved here, with a note saying what to fix (for `calls.csv`, the note is `calls.csv_ERROR.txt`). |

Once a file is picked up it leaves `inbox/`; the RESULTS file appearing in `send/` is your confirmation. You may
delete files from `send/` and `failed/` once you've read them.

## Uploading

- Upload whenever you like, as often as you like. A file can hold one candidate or many, with different call dates
  and times. **Every record is called at its own date and time**: a file uploaded at 10:30 AM with a record for
  11:15 AM the same day gets that call at 11:15 AM. Give every file its own name; your `<name>_<ams_id>.csv`
  names are fine.
- **For automated uploads, upload under a temporary name and rename the file when the upload is complete**, for
  example upload `calls.csv.tmp`, then rename it to `calls.csv`. Files ending in `.tmp`, `.part` or `.filepart`, or
  starting with a dot, are never read. (Without this, a file is read once it has stopped changing for one minute; an
  upload that stalls for longer could be read half-way.)
- Uploaded files must be readable by our system: the usual permissions (`rw-rw----` / 660, or 644) are fine. A file
  uploaded as private (600) can't be read and is moved to `failed/` with a note.
- **Nobody is called twice for the same booking.** A record that comes again in a later file (same phone number, same
  call date and time) is skipped; its Remarks say which earlier upload has it. Uploading exactly the same file again
  within 7 days is also skipped (it goes to `failed/` with a note).

## File format

CSV, UTF-8, comma-separated, **with a header row** (the first line holds the column names). We find columns by their
names, so their order doesn't matter, but a file without a header row can't be used.

Your form's export works as it is:

| Column | Required | What our agent gets | Example |
|---|---|---|---|
| `person_to_call` | Yes | The name it says | Rohit Verma |
| `phone_number` | Yes | The number it calls: an Indian mobile number; +91 and spaces are fine | 9876543210 |
| `person_notified_on` | Yes | The date the candidate was reminded | 03-12-2026 |
| `reason_for_calling` | Yes | **The pending documents**, which the agent asks the candidate for and reads out as written. Type the document names, separated by commas, not a sentence | Address Proof, PAN Card |
| `call_on_behalf_of` | Yes | The company the call is made for | ABC Company |
| `date_time_to_call` | Yes | When to call: India time, 24-hour, day first | 04-12-2026 15:00 |
| `ams_id` | No | Your reference for the candidate; kept in the results | 3711365 |
| `agent_persona`, `call_category` and any other columns | No | Kept and returned unchanged in the results | Kajal, Insuff |

- **To call straight away,** write `NOW` in `date_time_to_call`.
- **Dates:** write them day first, like `04-12-2026 15:00`. Month first (`12/04/2026`) and `YYYY-MM-DD` also work when
  a date in the file makes the order clear (for example `25-11-2026` can only be day first). A file must use one
  order throughout; a file that mixes them is refused as a whole, so no call goes out on a wrong day.
- Rows with a problem (for example an empty `reason_for_calling`) are listed in the results with the reason, using
  your column's name, and aren't called. The other rows go ahead.
- The same fields under your form's on-screen names (Person to Call, Phone Number to Call, Call on Behalf of, Reason
  for Calling, Date to Call, Time to Call) and under our template's names (Candidate Name, Phone Number, Hiring
  Company, Pending Documents, WhatsApp Message Date, Call Date, Call Time) are recognised too.

Calls are placed between 9:00 AM and 9:00 PM India time. A time outside those hours moves to the next morning. A time
that has already passed (within the last 24 hours) is called straight away; older times aren't called.

## Results

The results file has all your columns, then these:

Call Status, Call Date & Time, Call Duration, Attempt Count, Candidate Response, Commitment & Timeline, Call Summary,
Call Quality, Other Agent Outputs, Remarks, Recording Link (opens the call recording for 14 days), Transcript.

Call Status is one of: Scheduled, Calling, Connected, No Answer, Busy, Failed, Not called (invalid row), Cancelled,
Result pending (under review). A candidate who doesn't answer, or is busy, is called once more an hour later.
