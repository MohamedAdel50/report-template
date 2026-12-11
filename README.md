# Daily Operations Report Template

[![CI](https://github.com/MohamedAdel50/report-template/actions/workflows/ci.yml/badge.svg)](https://github.com/MohamedAdel50/report-template/actions/workflows/ci.yml)

A clean, empty template for the daily IT operations report, plus one filled example so the shape
is obvious.

Every field is a placeholder. Nothing in this repository comes from a real property, and the
example uses made-up numbers.

## What is inside

| File | What it is |
| --- | --- |
| [`daily-operations-report.md`](daily-operations-report.md) | The empty template. Copy it, fill it, send it |
| [`examples/example-filled.md`](examples/example-filled.md) | One filled report with fictional data, as a reference |

## Why a template

The value of a daily report is not the report. It is that somebody checks the same things every
morning and writes down what changed. A template makes that fast and makes a missed line visible.

It also protects you. When a system fails for the third time, a month of reports showing the same
warning is evidence. "I think it happened before" is not.

## How to use it

1. Copy `daily-operations-report.md` to a new file named `YYYY-MM-DD-operations-report.md`.
2. Fill the header and the system status table first. That is the part management reads.
3. Add incidents as they happen, not from memory at the end of the shift. Keep the time.
4. Write the handover section last, for the person taking over from you.
5. Send it, then keep the file. One folder per month, one file per day, and you have a searchable
   history of every fault in the building.

## Filling rules that keep it useful

- **Times, not durations in words.** "14:05 to 14:40" beats "about half an hour".
- **What you did, not what you think.** "Restarted the NVR service and recording came back" is a
  fact. "Probably a glitch" is not.
- **An empty incident table is a statement.** Only leave it empty if nothing happened.
- **Open issues carry forward until they are closed.** A line that disappears without being fixed
  is a line someone will ask about later.
- **No guest names, no room numbers, no card details.** Describe the system, not the guest. That
  rule protects the guest and it protects you.

## Using it outside IT

The same layout works for a shift handover note or a weekly summary: keep the header, the system
status table and the open issues, and drop the rest.

## Licence

MIT. See [LICENSE](LICENSE).
