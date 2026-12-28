# Minute Proof · Time card calculator for multiple employees

[**Open the free calculator**](https://macouinea-web.github.io/team-time-card-calculator/) to enter a week and print it, or choose **Check multiple employees** to review a spreadsheet.

[Download the calculator](https://github.com/macouinea-web/team-time-card-calculator/raw/refs/heads/main/index.html). Save the HTML file and open it in a modern browser. No install, sign-in or network connection is needed to calculate.

Paste tab-separated cells from Excel or simple CSV. Use anonymous IDs. The tool groups overnight shifts by person, flags overlaps and duplicate time ranges, and holds the whole person out of the subtotal if a row needs attention. It never deletes an entry.

## Try an example

Select **Start with my rows** and paste the block below.

```csv
Employee,Date,Start,End,Break
A1,2026-10-12,22:00,06:00,30
A1,2026-10-13,05:30,08:00,0
A2,2026-10-13,05:30,08:00,0
```

A1 has a 30-minute overlap across midnight. Only A2's 2h 30m are included. If your records confirm that A1 returned at 06:00, change 05:30 on line 3 to 06:00. The included total becomes 12h.

## Limits

1,000 shifts. IDs are case-sensitive. Use 24-hour local time and whole minutes of unpaid breaks. End times earlier than start times mean the next day. Equal times are flagged. No quoted CSV, pay rates, legal rules or daylight-saving adjustments. This is a review aid. Check the original records before making decisions.

## How do I save a separate PDF for each employee?

For one person, use **Print / Save PDF** in the free weekly calculator. The free team checker also flags conflicts without requiring a purchase.

If you need a folder of separate time cards from a single sheet, the optional [Team PDF Pack](https://macouinea.gumroad.com/l/minute-proof-team-pdf?utm_source=github&utm_medium=readme&utm_campaign=team_pdf) costs CHF 9 once. It runs offline in desktop Edge. Paste the same five columns with short anonymous IDs. Export pauses if any shift conflicts. Fix the example above and the ZIP will contain two PDFs, one for A1 (9h 30m) and one for A2 (2h 30m). Keep the ZIP private.

## Feedback

Use fictional rows in Issues. Never upload payroll files or personal information.
