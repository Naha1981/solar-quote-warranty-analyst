# Solar Quote-to-Warranty Profit Analyst

A one-page analyst for a Gauteng solar EPC. It reads three CSV exports — ad spend, the quote pipeline and the installs with warranty tickets and support hours — and answers four questions from those files only:

1. Which inverter brands create the highest warranty tickets and support load after installation?
2. How do gclid Google leads compare with fbclid Meta leads on Commercial and Body Corporate conversion?
3. How much deposit value is sitting older than 14 days, by salesperson?
4. Which promos looked busy but produced low margin after support load?

Built from the "Industry 3: Solar, Inverters & Backup Power" spec in the Gauteng Outreach Pack.

## Running it

Open `index.html`. One self-contained file: no build step, no dependencies, no network calls, no sign-in. The built-in sample (120 days, four branches, fictional and clearly labelled) loads first; "Load your own exports" reads your three CSVs in the browser and never uploads them.

## Expected columns

`marketing_spend.csv`: date, branch, channel, campaign, spend_zar
`quotes_pipeline.csv`: quote_id, date, branch, channel, gclid_or_tag, salesperson, brand, property_type, quote_value_zar, status, days_open
`installs_warranty_margin.csv`: install_id, quote_id, completion_date, branch, brand, revenue_zar, hardware_cost_zar, coc_sseg_cost_zar, gross_profit_zar, warranty_tickets_90d, support_hours_90d

Column names are matched loosely (case, spaces and underscores ignored, a few aliases accepted). A file missing a required column is rejected with the column named.

## Rules the page follows

- Gross profit per install = revenue − hardware − COC/SSEG, rechecked against the export's own profit column.
- Brand warranty rates use only installs at least 60 days old, because a 90-day ticket window must have run.
- A brand needs at least 10 mature installs before its rate is treated as a verdict; below that the page says so.
- Quotes are matched to installs by quote number; unmatched rows are flagged.
- Quote age is recalculated from the quote date, not read from days_open.
- Support hours stay in hours: the exports carry no support cost rate, and inventing one would be a made-up figure.

## Note on the spec

The spec asks which promo campaigns produced low margin after support hours, but its quote export carries a channel and no campaign, so installs cannot be tied to a campaign — only to a channel. Support hours also carry no cost rate, so "margin after support hours" has no rand value in these exports. The page shows campaign spend, channel-level margin, and support load in hours per install rather than inventing the rest.

It also asks for a 60–90 day maturity rule on a 120-day export: in the sample only 49 of 138 installs are old enough, and only 3 of 5 brands clear 10 mature installs, so the page reports sample sizes next to every brand rate instead of ranking brands it cannot judge.
