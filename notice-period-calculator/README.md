# Notice Period Calculator (Aaron Wallis)

A self-contained calculator block for the Aaron Wallis website (Umbraco + uSkinned).
The whole tool is one file: `notice-period-calculator.html`.

## What it does

A compact calculator with no tabs (about 440px tall on desktop), in two parts:

1. **When does my notice end?** - inputs: notice period (weeks, months or days), date notice is handed in, holiday days left (optional), and bank holiday region (England & Wales, Scotland, Northern Ireland). Result: the date notice ends, the last working day (only shown if it differs - for example a weekend, bank holiday or holiday used), and the earliest start date for a new job.
2. **When do I need to resign?** - enter a new job start date. Uses the same notice period and region to show the latest working day to hand in notice. If the start date is too soon, it shows the earliest start if you resign today and how much early release you would need.

Bank holidays come live from GOV.UK, with a built-in copy for 2026-2028.

## Rules used (checked against GOV.UK, November 2026)

- Notice runs from the day after it is handed in. N weeks ends on hand-in date + 7N days. N months ends on the same date N months later (or the last day of the month if that date does not exist).
- Employee resigning: minimum 1 week after 1 month's service (shown as a hint under the inputs).
- Working days: Monday to Friday, not bank holidays.

## How to add it to a page (uSkinned)

1. Open the page in the Umbraco backoffice.
2. Add a **Code** component where the calculator should go (the same component the mileage calculator uses).
3. Paste the full contents of `notice-period-calculator.html` into it.
4. For the employer page, change `data-audience="candidate"` to `data-audience="employer"` near the top of the block.
5. Save and preview, then publish.

Suggested placement:

- Candidate: `/candidates/advice/sales-interview-advice/resigning-and-starting-new-job/working-out-your-notice/`, under the Page Overview.
- Employer: `/employers/advice/managing-sales-teams/employee-notice-periods/` with `data-audience="employer"`.
- Optional: a page of its own, such as `.../resigning-and-starting-new-job/notice-period-calculator/`, like the mileage calculator, to target "notice period calculator" searches.

## Settings

| Attribute on `#aw-notice-calc` | Values | Default |
| --- | --- | --- |
| `data-audience` | `candidate`, `employer` | `candidate` |
| `data-region` | `ew`, `sc`, `ni` | `ew` |

## Analytics

If Google Tag Manager is on the page, the block pushes events to `window.dataLayer`:

- `event: "aw_notice_calculator"` with `awnc_action` = `calculate` (first use)
- Also `awnc_audience` and `awnc_notice`.

Add a GTM trigger on the custom event `aw_notice_calculator` to send these to GA4.

## Maintenance

- Bank holidays come live from `https://www.gov.uk/bank-holidays.json`. The built-in copy covers 2026-2028. Update the `FALLBACK` object in early 2028.
- All CSS is scoped under `#aw-notice-calc` and all classes start with `awnc-`, so the block does not change the rest of the page.
