# bookkeeper

Collects a quarter's purchase invoices and receipts, adds the invoices you issued, sorts each one into a VAT treatment,
checks it against the bank statements and shows the figures of the VAT return for you to check: Malta (VAT FORM 003/2011)
or the Netherlands (aangifte omzetbelasting).

It is for a sole trader or small business that files its own VAT return. Two countries are built in, Malta and the
Netherlands; a country is a set of rates, boxes and rules in `rules.yml` plus one function that fills the form. It
**never files or submits anything** and nothing in it is tax advice: you decide every tax question and you submit the
return yourself.

## What it does

- Searches Gmail (read-only scope) for invoices and receipts and downloads the attachments and hosted PDFs.
- Adds documents you collect by hand, including phone photos of receipts.
- Reads the facts of each document (type, net, VAT, gross, rate, VAT numbers), with a regex pass and optionally an AI model.
- Builds one table with a treatment per document: domestic input VAT, reverse charge (EU / non-EU), OSS risk, blocked,
  no tax invoice, personal, duplicate, and so on. Amounts are converted to EUR with the ECB reference rate and supplier
  VAT numbers are checked in VIES.
- Reads the invoices you issued from a CSV list and / or the PDFs (`output/sales/`) and puts each in its box: taxable
  sales per rate, VAT-registered EU customers (with the recapitulative statement), customers outside the EU, exports,
  exempt. It reports invoice numbers missing from the series.
- Matches the documents with bank statement CSV exports: money out against purchases, money in against sales. It lists
  payments without a document and money received without a sales invoice.
- Writes `summary.csv`, a worksheet, and merged PDFs (claimed documents, everything else, sales).
- Serves a local portal (127.0.0.1 only) to upload files, answer the open questions and see the return form. With
  `--lan` it can also be opened on a phone on the same network, to photograph a receipt when you get it.
- Adds the built quarters up to a year: income, expenses per category, wear and tear on assets, the profit and an
  estimate of the income tax, as a working paper for the annual return.
- Compares its figures with returns you really filed, box by box (`--compare`), so you can see how far to trust it
  before you use it for a new period.

## Screenshots

From the made-up quarter of `demo.py`: every company, number and amount is invented.

| Overview | Review |
|---|---|
| ![Overview: to do, collect, result](docs/screenshots/overview.png) | ![Review: open questions and payments](docs/screenshots/review.png) |

| Documents | VAT return |
|---|---|
| ![Documents: the table with tags](docs/screenshots/documents.png) | ![VAT return: every box of the form](docs/screenshots/return.png) |

| Year | On a phone |
|---|---|
| ![Year: income, expenses, profit, tax estimate](docs/screenshots/year.png) | ![Overview on a phone, with the receipt photo button](docs/screenshots/phone.png) |

## Setup

```bash
conda env create -f environment.yml
conda activate bookkeeper
cp config.example.yml config.yml
```

1. Put your Gmail addresses in `config.yml`.
2. Create an OAuth desktop client in a Google Cloud project with the Gmail API enabled and save it as `credentials.json`
   next to the script. The first run opens the browser once per mailbox.
3. Optional: to let an AI model read documents the regex pass cannot, set `ai_model` in `config.yml` and the
   `ANTHROPIC_API_KEY` environment variable.
4. Check the rates in `rules.yml`, and put your own facts and decisions in `output/decisions.yml`:

```yaml
home_country: MT                        # or NL; one output folder is one VAT registration
vat_number: MT00000000                  # or a list, when the number on invoices is not the one on returns
registration_date: 2026-01-01
registration_end:               # only when the registration was given up: its last day
suppliers:
  - {match: 'acme hosting', business: true, country: DE}
documents:
  INV-1039: personal
ignore_payments: ['rent', 'transfer to savings']
credit_brought_forward: {2026-Q4: 0}    # Box 44; without it, Box 42 of the return filed for the quarter before
income_tax:                             # for the year's working paper
  status: single                        # a table of income_tax_rates in rules.yml
  years: {2026: {other_income: 0, provisional_tax_paid: 0}}
  documents: {INV-2201: 'asset:computers'}   # or expense / private; the Year tab of the portal asks the same
assets:                                 # bought before you used the tool
  - {name: Desk, date: 2025-03-10, cost: 640, class: furniture}
```

## Try it with made-up data

```bash
python demo.py
python bookkeeper.py --portal --out demo_output --expenses demo_output/expenses
```

`demo.py` writes an invented quarter (purchases of every treatment, a sales list, two sales PDFs, one bank export),
smaller quarters before it in the same year, and runs the normal build on them. No mailbox, AI key or real document is needed.

## Use

```bash
python bookkeeper.py --dry-run             # list the candidate emails of the last completed quarter
python bookkeeper.py --quarter 2026-Q3     # download and build a quarter
python bookkeeper.py --portal              # the local portal on http://127.0.0.1:8765
python bookkeeper.py --portal --lan        # also on your phone: open the link with the access key it prints
python bookkeeper.py --year 2026           # the year's income and expenses, from the built quarters
python -m unittest                         # tests, on made-up documents
```

Hand-collected invoices and receipt photos go under `output/expenses/`, bank statement CSV exports under
`output/statements/`, and the invoices you issued under `output/sales/`; all three can also be added in the portal.

The sales list is a CSV with a header row; columns are found by name: invoice number, date, customer, country,
customer VAT (number), net, VAT, total, VAT rate, currency, supply (goods or services). A PDF with the same invoice
number is attached to its line. Without a list, the PDFs are read by the AI.

## The Netherlands

Set `home_country: NL` in `output/decisions.yml`. To keep a second registration next to a Maltese one, give it its own
folder (`--out`) with its own `decisions.yml`, sales, expenses and statements.

- The return is the aangifte omzetbelasting in whole euros, rounded per box in your favour: 1a / 1b / 1c for taxable
  sales, 3a for exported goods, 3b for sales to VAT-registered EU customers (with the list for the ICP statement), 4a and
  4b for services bought under reverse charge (their VAT is owed and deducted), 5a, 5b and 5c. Services to customers
  outside the EU and exempt sales are in no box.
- The Year tab adds the VAT of the whole year and compares it with the quarterly returns in `output/filed.json`
  (`{"2026-Q1": {"5c": 1234}}`): the difference is the supplementation (suppletie).
- The tax estimate is box 1 for a sole trader: self-employed deduction (only with `hours_criterion: true`), SME profit
  exemption, gifts, the bands, national insurance premiums, the rate adjustment for deductions, levy rebates and the
  health insurance contribution. The parameters per year are in `rules.yml` (`nl_income_tax`, 2023 to 2026).

- `registration_end: 2026-02-28` in `decisions.yml` closes a registration that was given up: later purchases are
  `post_registration` and not claimed, and a later sales document (a credit note for an earlier invoice) is reported in
  the last period and put in Review.

```yaml
home_country: NL
income_tax:
  years: {2026: {hours_criterion: true, starter: false, gifts: 0, other_income: 0, provisional_tax_paid: 0}}
```

## Checking against returns that were filed

Put the figures of returns that were really filed in `output/filed.json`, per quarter and, for a yearly return or
supplementation, per year: `{"2025-Q4": {"1a": 6480, "5b": 144, "5c": 1216}, "2025": {"5c": 45846}}`. Then
`python bookkeeper.py --compare` writes `filed_comparison.md`: every filed box next to the tool's figure, and under each
box that differs the documents the tool counted in it. A difference you have traced goes in the same file under
`"_explained": {"2025-Q4": {"5b": "two receipts were on paper"}}`. `python -m unittest` fails on every filed box that is
neither reproduced nor explained, so a change to the rules cannot silently break a period that used to match.

How far this got on the author's own filed returns (an accountant prepared the Dutch ones):

- Malta: one filed quarter, all 55 boxes of the form equal.
- The Netherlands, income tax: two filed years equal to the euro.
- The Netherlands, VAT: the sales boxes equal in every quarter that was built, apart from two invoices the accountant
  booked in another period. The input VAT differs by tens of euros per quarter: the accountant decided per purchase
  whether it was for the business and claimed late invoices in the next return, while the tool goes by invoice date
  and by the suppliers you mark `business: true`. Expect the same kind of difference on your own figures; the
  comparison lists the documents behind it.

## The year

The Year tab and `--year` add up the quarters that are built. A sales invoice is income without VAT. A purchase is an
expense without VAT when its VAT was claimed, and with VAT when it was not and the supplier is marked `business: true`.
Everything else waits for your answer and is not counted: purchases whose VAT is blocked, suppliers without a business
mark, documents still open in Review, and equipment above `capital_hint_eur`, which you make an expense or an asset
written off over the years of its class. The tax estimate uses the rate tables in `rules.yml` (2026 only so far).

## On a phone

`--portal --lan` listens on the local network and prints a link with an access key; the phone keeps the key as a
cookie (`output/.portal_key` holds it; delete the file for a new one). The page has a camera button for receipts.
The connection is plain http without encryption, so use it on a network you trust, and your computer's firewall may
ask to allow it. Without `--lan` nothing changes: the portal answers on 127.0.0.1 only.

## What stays private

`config.yml`, `credentials.json`, the tokens, `.env` and the whole `output/` folder (documents, ledger, decisions,
statements, cache with full email content) are gitignored. Only document text is sent to the AI provider, and only
when you configure one.

## Limits

- Malta and the Netherlands only. Malta: purchases as reverse-charge services and services / overheads at 18%, sales in
  Boxes 1, 2 and 18 to 26; goods for re-sale, capital goods, purchases at other rates and adjustments are not calculated.
- The Netherlands: private use (1d), 0% and reverse-charged sales (1e), domestic reverse charge (2a), distance sales
  (3c), the small business scheme (KOR), box 2 and box 3, a fiscal partner, the investment deduction and the labour
  rebate below its phase-out are not calculated. The year follows invoice dates; debtors, creditors and provisions at
  the year end are not booked. No balance sheet is made.
- The box a sale goes in is a proposal from the customer's country, VAT number and the VAT charged. Place-of-supply
  rules have exceptions the tool does not know; unclear cases are left for you in the review queue.
- The year is a working paper, not the return: the layout of the income tax return, Class 2 social security
  contributions, tax credits, other deductions and the 10% part-time option are not calculated. The rates come from a
  published summary, not from the tax authority's own table: check them. Wear and tear takes a full share in the year
  of purchase.
- Bank statements are read from CSV exports; there is no bank API and no PDF statement reader.
- Built-in handling exists for Bolt Business ride reports; other suppliers go through the general rules.

## Licence

MIT, see [LICENSE](LICENSE).
