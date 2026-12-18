# Python office recipes (standard library unless noted)

## Rename files in bulk safely (dry run first)
```python
from pathlib import Path
DRY = True
for p in Path("invoices").glob("*.pdf"):
    new = p.with_name(p.stem.lower().replace(" ", "_") + p.suffix)
    print(p.name, "->", new.name)
    if not DRY and not new.exists():
        p.rename(new)
```

## Combine CSV files
```python
import csv
from pathlib import Path
rows, header = [], None
for f in sorted(Path("exports").glob("*.csv")):
    with f.open(newline="", encoding="utf-8") as fh:
        r = csv.DictReader(fh)
        header = header or r.fieldnames
        rows += [dict(row, source=f.name) for row in r]
with open("combined.csv", "w", newline="", encoding="utf-8") as out:
    w = csv.DictWriter(out, fieldnames=header + ["source"]); w.writeheader(); w.writerows(rows)
```

## Excel (needs `openpyxl`)
```python
from openpyxl import load_workbook
wb = load_workbook("report.xlsx")
ws = wb["Data"]
for row in ws.iter_rows(min_row=2, values_only=True):
    ...
```
Use `pandas.read_excel` / `to_excel` for table-shaped data.

## PDFs
Text extraction: `pypdf` or `pdfplumber`; scanned PDFs need OCR (e.g. Tesseract).

## Email
Send with `smtplib` + `email.message.EmailMessage` using an app password or OAuth; for Gmail and
Outlook prefer their APIs. Always dry-run and review recipients before sending in bulk.

## Scheduling
- **Windows**: Task Scheduler → Create Task → trigger → action `python.exe C:\path\script.py`;
  set "Start in" to the script folder; run whether user is logged on or not for unattended jobs.
- **macOS/Linux**: `crontab -e` → `0 7 * * 1-5 /usr/bin/python3 /path/script.py >> /path/log.txt 2>&1`.
- Use absolute paths; log output; alert on failure.
