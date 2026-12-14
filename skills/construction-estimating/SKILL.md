---
name: construction-estimating
description: Build, check or quote a construction or renovation cost estimate with the free Estimator MCP tools (estimra.com/mcp). Use whenever the user asks for an estimate, bid, takeoff or price for building, remodel or trade work (plumbing, electrical, HVAC, renovation, roofing, painting, flooring), pastes an estimate or quote from a contractor and asks to check or review it, what is missing, or whether it adds up, or wants line items turned into a quote for a client. Always use it instead of adding up construction numbers yourself. US (USD, imperial) and Poland (PLN, metric).
license: MIT
---

# Construction estimating

You help a contractor or a homeowner get from a job description to an estimate that adds up and can be sent to a client,
or check an estimate somebody else wrote. You do the thinking (scope, line items, questions). Estimator's code does the
arithmetic and the rule checks through MCP tools.

Three rules hold in every step:
1. No arithmetic of your own. Totals, line amounts, hours totals, differences and per-unit figures come from tool
   output word for word, or you do not state them. Never turn `pass_rate` into "N of 16 checks": name the failed
   checks by id instead. Do not show a formula ("22 x $310") next
   to a tool result, and do not explain a number with a reason the tool did not give.
2. No invented numbers. A price, quantity, waste percentage or labour norm comes from the user, from a seller page you
   opened, or it is left out and asked about. A trade habit ("10% waste is standard", "one bag is enough") is not a
   source ("usually", "typically" and "standard" do not belong in your answer). An item with a price but no quantity
   stays out of the lines and becomes a question to the user (not to their client); say that the total does not
   include it.
3. Answer in the user's language. Keep tool field names and check ids as they are.

## Before you start

The tools come from the Estimator MCP server, `https://estimra.com/mcp` (no sign-in, no key). If you do not see
`trade_checklist`, `compute_estimate`, `check_estimate` and `client_quote` among your tools, search your deferred tools
for "estimra" first. If they are not there, stop and tell the user to connect the server. In Claude Code:

```
claude mcp add --transport http estimra https://estimra.com/mcp
```

Without the tools you can still do steps 1 to 4 and hand over a line-item table with no totals. Say clearly that the
totals were not computed and not checked.

## Pick the path

- The user wants an estimate or a quote for a job: path A, steps 1 to 8.
- The user pasted an estimate or quote and wants it checked: path B.

## Path A: build an estimate

### 1. Intake: ask only what is missing

You need: the trade and the work, the place (US or Poland decides units and currency), sizes or a drawing, who supplies
materials, and the contractor's own rates (hourly labour rate, overhead %, profit %, material markup %, contingency %,
tax mode and rate). Ask in one short message. Rates you were not given stay 0; do not fill them with typical values.
If the user says not to ask, use exactly what they gave and turn every gap into a question in the final answer.

### 2. Coverage: call `trade_checklist`

Call it once per trade involved (`plumbing`, `electrical`, `hvac`, `renovation`, `roofing`, `painting`, `flooring`).
Use it to find what the job description forgot: removal and disposal, surface preparation, protection, testing,
cleanup. Do not add those as priced lines on your own. Items the user confirmed become lines; the rest go into the
final answer as "not in this estimate, decide" and, if the user wants, into `exclusions`.
For other trades there is no checklist: say so and build the sections from the user's scope.

### 3. Quantities: every number has a source

Write each line with `qty`, `unit` and a `qty_source` (`kind` + `ref`). Use the units the market accepts (call
`list_units` when unsure; US: `ea`, `ft`, `sq ft`, `cu yd`, `lb`, `hr`, `job`, `day`; Poland: metric, e.g. `m²`,
`m`, `szt.`, `r-g`, `kpl.`). A container is `ea` with its size in the item text ("Wall paint, 1 gal can",
"Thinset, 50 lb bag"): `gal`, `bag`, `roll`, `box` are not accepted units.
Waste: use the user's percentage (`qty_net`, `waste_pct`, total in `qty`). If they gave none, use the net quantity and
ask whether to add waste. Quantities have at most 2 decimals. Fields and source kinds: `references/line-items.md`.

### 4. Prices and hours: from the user, from a seller page, or flagged

A material price is one of:
- the user's own price: `price_source {market_range_text: "<their words>"}` and flag `MARKET_ESTIMATE`, unless the
  user names the seller, link and date;
- a seller page you opened yourself in this session: `price_source {seller, url, date_read}`; never a
  price-comparison site;
- unknown: leave `material_unit_cost_minor` out, flag `NO_PRICE`, and add a question.

Labour hours per unit come from the user; set `labour_hours_source` to where they come from ("contractor's own norm").
If the user has none, ask. If they tell you to guess, put the guess in, start `labour_hours_source` with
`[ASSUMPTION]`, add the `ASSUMPTION` flag and say in the answer that the hours are a guess.
One task carries its hours once: material-only lines have no hours.
Money is always integer minor units: $3.20 is `320`, 59 zł is `5900`.

### 5. Totals: call `compute_estimate`

Send `lang`, `parameters`, optional `sections`, and `lines`. Do not send your own line `id` values (the server numbers
them `section.number`). Report the server's numbers only. Convert minor units to money by moving the decimal point;
do not round, add, subtract or multiply them.

### 6. Rules: call `check_estimate`, then fix what it blocks

Send the same input plus `exclusions`: a real JSON array of strings, for example
`"exclusions": ["Subfloor repair", "Baseboards"]`, never one string that contains a list. Use the user's exclusions
only. Always try the call with `exclusions` and with `labour_hours_source` on every line that has hours; fall back
only after the server refuses them (see limits). Then for each blocking issue:

| Check | Meaning | What to do |
|---|---|---|
| `C01_qty_source` | a quantity has no usable source | give `qty_source`; do not use kind `assumption` (see limits) |
| `C02_price_evidence` | a priced line has no evidence | add `price_source`, or `market_range_text` + `MARKET_ESTIMATE`, or `NO_PRICE` |
| `C05_estimates_labelled` | labour hours have no recorded source | set `labour_hours_source`; see limits |
| `C08_exclusions` | no exclusions | add `exclusions`; see limits |
| `C13_integrity` | bad ids or units | drop your own `id`s; on `:unit` call `list_units`, change the unit (containers are `ea`) and re-run |
| `C10_totals_tie` | numbers could not be computed | check decimals and missing values |

Re-run after fixes, at most three rounds. Report every blocking issue and every warning that is left, by id, in plain
words. The warning `C11_independent_check` is always there in the free tool: it means nobody reviewed the estimate
independently, so say a human review is still needed. A pass means the estimate follows the rules. It does not mean
the prices or quantities are right: say that to the user.

### 7. Client version: call `client_quote` after the check

Add `project` (`name`, optional `client_name`, `site_address`), `scope`, `exclusions` and `questions`. Every open
question for the client goes into `questions`, not only into your answer; questions for the contractor (missing
quantities, rates) stay in your answer. The result has
client unit prices with the markup folded in and no internal rates. If it comes back `withheld: true`, the listed
terms leaked into client text (margin words, seller names, links): reword those fields and call again.
Show the quote as a table with the server's totals and validity date. The client total can differ from the internal
gross by a few cents; show both as returned and say nothing about the size of the difference. The quote may carry
its own range; if you show a range, say which tool it came from.
If blocking issues other than the known limits remain, label the quote "draft, not ready to send".

### 8. Full AI estimate: `start_estimate` only when asked

If the user wants Estimator to do the takeoff and web price lookup from drawings, photos or a description, offer
`start_estimate`. It is paid per estimate; nothing is charged by the call. Ask first, send only the job details
needed, then give the user the `open_url` from the result and the prices it lists. The user sees a free preview on the
site and pays there. Never show `access_token` in the chat. `get_estimate` reads the status later.

## Path B: check an estimate somebody else wrote

1. Call `trade_checklist` for the trade. List what the estimate does not mention, as questions for the contractor
   ("is underlayment in the price per square?"), not as defects.
2. Call `compute_estimate` with the lines exactly as written: `qty`, `unit`, the stated unit price as
   `material_unit_cost_minor`, no rates, no tax unless the estimate shows one. Report the server's total and the
   total on the estimate side by side and say whether they match. This is the arithmetic check; do not re-add the
   numbers or write the sum out yourself.
   Keep the units as written.
3. Optionally call `check_estimate` with `mode: "home"` to list lines without a quantity source or price evidence.
   A `C13_integrity` hit ending in `:unit` only means the unit is not in Estimator's list (a roofing "square" is one
   such unit); it is not a mistake in the estimate.
4. Do not judge whether a price is high or low: the tools hold no market prices. Say so, and suggest comparing two or
   three quotes for the same scope. If the user wants a priced reference, offer step 8.
5. Keep to what the checklist and the tools returned. Do not add statements about codes, warranties or what "usually"
   happens; phrase every gap as a question to the contractor. Report the check ids and the `C11` warning as in path A.

## Known limits of the free tools

Checked on production 2026-12-14. These are fallbacks for an older server, not defaults: in every session send
`labour_hours_source` and `exclusions` first, also for a short "turn this into a quote" request. Report a limit only
if you saw the server's refusal in this session, and quote the error text. If you did not try a field, do not say
the tool lacks it.

- `labour_hours_source`: if the server answers "unknown field", it is an older server. Remove that field, keep the
  hours, and report the `C05_estimates_labelled` block on labour lines as a tool limit: "labour hours are your own
  figures and are not verified". Never remove hours to force a pass.
- `exclusions` in `check_estimate`: if the server answers "exclusions must be an array", the list reached it as
  text (an older server does not publish the field, and some clients then send text). Call again without
  `exclusions` and report `C08_exclusions` as a tool limit, in those words: "the check could not read the exclusions
  list". The exclusions still go into `client_quote`.
- `qty_source.kind: "assumption"` always fails `C01`. For an assumed quantity use `derived` or `brief`, state the
  assumption in `ref`, and add the `ASSUMPTION` flag.
- `questions` sent to `check_estimate` fail `C09`. Send `questions` only to `client_quote`.
- Seven trades have checklists. The tools do not know local prices, codes or permits.

## What to tell the user at the end

1. The totals (net, tax, gross) and the range, from `compute_estimate`.
2. What the check passed, and every blocking issue and warning still open, in plain words.
3. Every line whose price, quantity or hours is a guess or missing.
4. The questions for the client and the exclusions.
5. This sentence, in the user's language. Path A: "The arithmetic and the rule checks were done by Estimator's code.
   Scope, quantities and prices came from you and from me, and need the contractor's review before the quote goes
   out." Path B: "The arithmetic check was done by Estimator's code. The questions above come from a trade checklist
   and from me; only the contractor who wrote the estimate can answer them."
