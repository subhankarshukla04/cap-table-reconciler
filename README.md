# Cap Table Reconciler

A valuation starts with the client's cap table, the Excel file that says who owns what. Those files usually arrive messy, with merged cells, missing terms and totals that don't add up, and an analyst spends the first hours just cleaning them. This tool reads the file, checks it against 60 rules, works out who gets paid what in a sale, and gives back an Excel workpaper with live formulas and a log of every decision.

I built it during my valuations internship. All the data in here is made up. No client files.

Demo: https://cap-table-reconciler.vercel.app

## How a review goes

1. You upload one `.xlsx` cap table. You can add side letters as PDFs. A scanned one also needs Tesseract, see below.
2. The app runs the 60 rules over it. They cover things like anti-dilution terms, participation caps, SAFEs, the option pool, voting, round terms, side letters and India or currency issues.
3. The analyst goes through what it found and records an answer for each problem. The serious ones have to be closed before the review can be signed.
4. It works out the waterfall, meaning the order each share class gets paid in and the exit values where that order changes.
5. The review gets signed, and then you download everything: the Excel workpaper, a PDF memo, a JSON file, or a zip with all of it.

If the client sends a newer cap table later, you can add it to the same review and see what changed. The log is chained, so editing an old entry shows up.

There is no AI model anywhere in this. The rules are plain Python and the same file always gives the same answer.

## Run it

You need Python 3.11 or newer. The PDF memo uses WeasyPrint, which also needs the Pango library on your machine (`brew install pango` on a Mac).

```bash
git clone https://github.com/subhankarshukla04/cap-table-reconciler.git
cd cap-table-reconciler
python3 -m venv .venv && source .venv/bin/activate
pip install flask pydantic openpyxl numpy scipy jinja2 httpx selectolax feedparser apscheduler rapidfuzz python-dotenv pdfplumber weasyprint
ALLOW_PHASE_0_DEMO=1 ALLOW_STUB_SSO=1 python app.py
```

Open http://localhost:5050 for the quick version (upload, waterfall, what-if). The full review is at http://localhost:5050/engagement/?html=1, and any word works as the login token. The two settings in the last command turn those on, and both are off by default so that a public copy isn't left open by mistake. There are sample files to try in `fixtures/` and `sample_uploads/`.

## Where things are

- `rule_packs/` and `src/`: the rules, the Excel reader, the waterfall and the exports
- `src/opm/`: option pricing (Black-Scholes, OPM backsolve, volatility)
- `templates/` and `static/`: the pages
- `fixtures/`: five made-up cap tables, from a clean one to a down round with a ratchet
- `tests/`: the tests
- `radar/`: a separate small app that reads Indian IPO filings, explained in its own README

## What it doesn't do

- It doesn't choose valuation inputs. The OPM backsolve is in the app, but volatility, time to exit, the risk-free rate, the dividend yield and the DLOM all come from the analyst, and it won't run while serious problems are still open.
- It can't read a scanned PDF out of the box. You need Tesseract on your machine plus `pip install pytesseract pdf2image`, and I'd check what it reads by eye.
- A file with one row per shareholder gets a warning report and not a clean read. The code to roll those up exists in `src/rollup.py`, but it isn't connected yet.
- The login is a stand-in for demos and it always signs you in as an analyst. Signing a review needs a reviewer or partner, so on the demo login you can go as far as sending it for review. Don't put real client data on a public copy.

## Tests

```bash
pip install pytest reportlab formulas
pytest
```

There are 841 tests. On a fresh clone, 12 of the IPO reader's tests stop with an error because they need data files that aren't in the repo.

## If you host it

| Setting | What it does |
|---|---|
| `SESSION_SECRET_KEY` | Signs logins. If you leave it out, a random one is made at each start and everyone is logged out. |
| `ALLOW_STUB_SSO=1` | Turns on the stand-in login |
| `ALLOW_PHASE_0_DEMO=1` | Turns on the quick demo pages |
| `QAPITA_ENGINE_COMMIT` | The version stamp written into the exports |

`/healthz` and `/readyz` tell you if it's up. Three cleanup commands need to be put on a schedule, because nothing runs them for you:

```bash
flask --app app prune-deny-list        # expired logins
flask --app app prune-rate-limits      # old rate-limit counts
flask --app app hard-delete-archived   # archived reviews past the restore window
```

## License

MIT, see `LICENSE`.
