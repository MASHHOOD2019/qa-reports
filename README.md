# QA Reports

Independent QA reports on AI and software products, written by
Mashhood Ali. Each report reads the product's public pages the way
a buyer would, checks every claim against the page that makes it,
and writes down each finding with reproduction steps and a fix.

## What this is

This repo holds finished QA reports, not code. There is one report
so far: a check of LunaBill, a company that builds AI voice agents
for hospital billing teams. The report is 146 lines of markdown
with 5 findings, and the evidence is 3 PDF page captures saved in
`evidence/`.

The method is simple and it is written on every report: read the
public pages, test the claims, write down what does not line up,
and give the fix. No account created, no call placed, no pilot run,
unless the report says otherwise.

## Screenshots

There is no app to screenshot. These two images are renders of the
real repo contents, made from the actual files and checked by
opening them.

![Repo directory listing](screenshots/qa-reports-directory.png)
*Real file listing of this repo: 2 markdown files and 3 evidence
PDFs, with byte sizes.*

![Report excerpt](screenshots/lunabill-report-excerpt.png)
*Verbatim excerpt from `lunabill-qa-report-v2.md`: the title, the
company and scope lines, the summary, and the start of Finding 1.*

## What is real, and what is not

Real: the LunaBill report is a real 146-line file with 5 findings,
2 rated High and 3 rated Medium. The 3 evidence PDFs are real files
in `evidence/`, 2.0 MB in total. The report states its own limits
plainly: public pages only, fetched as text on 19 Nov 2026, no
account, no call, no pilot. The numbers it quotes come from
LunaBill's own homepage, trust page, Trust Center, and YC page, and
the report quotes each one with its source.

Not real, and not claimed: this is not a test of LunaBill's product.
Nobody placed a call, ran a pilot, or looked inside the company.
The proposed check script in Finding 1 is marked in the report
itself as rebuilt and not tested against LunaBill's repo. The report
checks the words on the pages, not the software behind them.

## The LunaBill report

File: `lunabill-qa-report-v2.md`. Full summary in `README.md`.
Checked 19 Nov 2026. Company: LunaBill, YC Fall 2025. Product: AI
voice agents that automate insurance calls for healthcare billing
teams.

| Finding | Severity | Short version |
|---|---|---|
| 1. The $22.28 vs $2.00 comparison is not like for like | High | The headline compares a fully loaded internal cost with a vendor price. The 11.1x gap is built into the comparison. |
| 2. Pricing is a share with no published rate | High | The price is a share of collections, but no rate, range, or worked example is published anywhere. |
| 3. "Any billing software" narrows to five named systems | Medium | The YC page says "any billing software". The homepage names five: Epic, Cerner, GoRev, Waystar, Availity. |
| 4. SOC 2 Type II names no auditor | Medium | The homepage claims SOC 2 Type II with no auditor, date, or scope. Date and scope exist only in the Trust Center. |
| 5. The headline numbers disagree between pages | Medium | The homepage and the YC page use different numbers for the same results, and the YC page disagrees with itself by 10,000 calls. |

Each finding has reproduction steps, why it matters, a root cause,
and a fix. The report ends with a plan reference: the verified
facts about pricing, the Nutex Health result, the integrations
list, and security, all with their sources.

## Evidence

| File | Size | What it is |
|---|---|---|
| `evidence/lunabill-homepage.pdf` | 1,476,680 bytes, 12 pages | Browser capture of lunabill.com, 19 Nov 2026 |
| `evidence/lunabill-trust.pdf` | 190,668 bytes, 4 pages | Browser capture of lunabill.com/trust |
| `evidence/lunabill-trust-center.pdf` | 412,711 bytes, 9 pages | Browser capture of trust.lunabill.com |

Page counts are the report's own record of the captures. File
sizes were measured from the files in this repo.

## How to read it

There is nothing to install and nothing to run. This is a docs
repo.

    git clone <this repo>
    cat README.md
    cat lunabill-qa-report-v2.md

Open the PDFs in `evidence/` to check any quote against the page
it came from. Start with Finding 1: open lunabill.com, read the
Nutex section, then read the footnote under it. The mismatch is
visible in two lines.

## Requirements

- Nothing. A text reader for the markdown files and a PDF reader
  for the evidence.
- No build, no dependencies, no keys, no accounts.

## Verification status (11 Dec 2026, plain words)

Verified by reading the files on this machine: the report is 146
lines with the 5 findings listed above; the 3 PDFs exist with the
sizes in the table; the two screenshot PNGs in this README were
rendered from the real files and opened and read back to check
they match. The report's own evidence section records the browser
captures as done on 19 Nov 2026.

Not verified: the LunaBill pages were not re-fetched on this
machine, so the findings describe the pages as they were on
19 Nov 2026. LunaBill may have changed its homepage since. The
PDFs were not re-opened page by page here; their page counts come
from the report's own record.
