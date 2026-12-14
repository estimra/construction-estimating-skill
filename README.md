# Construction estimating skill for Claude

A Claude skill that turns a job description into a construction or renovation estimate that adds up, checks it against
a rule list, and produces a quote for the client. It can also check an estimate a contractor gave you.

Claude does the thinking: scope, line items, questions for the client. The arithmetic and the rule checks are done by
code, through the free tools of the [Estimator MCP server](https://github.com/estimra/estimator-mcp)
(`https://estimra.com/mcp`, no sign-in, no key). The skill tells Claude not to add up money itself and not to invent
prices, quantities or labour hours.

Works for US jobs (USD, imperial units) and Polish jobs (PLN, metric units). Trade checklists: plumbing, electrical,
HVAC, renovation, roofing, painting, flooring.

## Install

Checked in Claude Code. Two steps: connect the MCP server, then add the skill.

```
claude mcp add --transport http estimra https://estimra.com/mcp
```

Then either with the skills CLI:

```
npx skills add estimra/construction-estimating-skill
```

or by hand:

```
git clone https://github.com/estimra/construction-estimating-skill
mkdir -p ~/.claude/skills
cp -R construction-estimating-skill/skills/construction-estimating ~/.claude/skills/
```

Other clients that load `SKILL.md` folders and support Streamable HTTP MCP servers may work. We name a client here only
after we ran the skill in it.

## What you can ask

- "Estimate retiling a 5 ft x 8 ft bathroom floor. My rate is $65/h, markup 15%, tile costs me $3.20 per sq ft, ..."
- "Turn these line items into a quote I can send to the client."
- "A roofer gave me this estimate. What is missing, and does it add up?"
- "What should a plumbing estimate for a bathroom remodel cover?"

## What the skill makes Claude do

1. Ask only for what is missing: the work, the place, sizes, who supplies materials, your rates.
2. Call `trade_checklist` to find what the description forgot (removal, preparation, protection, cleanup).
3. Write line items where every quantity says where it comes from.
4. Take prices and labour hours from you or from a seller page it opened. Unknown prices stay empty and become
   questions.
5. Call `compute_estimate` for line totals, net, tax, gross, client unit prices and a range.
6. Call `check_estimate` and fix what it blocks: missing quantity sources, prices without evidence, no exclusions.
7. Call `client_quote` for the version you can send: markup folded into unit prices, no internal rates. A leak scan
   withholds the quote if internal terms slipped into client text.
8. Only if you ask for it, start a full Estimator estimate (`start_estimate`). That one is paid per estimate on
   estimra.com; you see a free preview first and nothing is charged by the call.

## Worked example

Real calls on the production server, 2026-12-14. The input is in
[`references/example-bathroom-floor.json`](skills/construction-estimating/references/example-bathroom-floor.json):
4 lines for a 40 sq ft bathroom floor, labour $65/h, overhead 10%, profit 10%, material markup 15%, contingency 5%,
6% tax on materials only.

`compute_estimate` returned (money in cents):

| Field | Value |
|---|---|
| `totals.subtotal_minor` | 155933 ($1,559.33) |
| `totals.contingency_minor` | 7797 ($77.97) |
| `totals.net_minor` | 163730 ($1,637.30) |
| `totals.tax_minor` | 1549 ($15.49) |
| `totals.gross_minor` | 165279 ($1,652.79) |
| `client_totals.gross_minor` | 165288 ($1,652.88) |
| `range_minor` | 141648 to 200533 ($1,416.48 to $2,005.33) |

`check_estimate` on the same input: 16 checks run, `pass: true`, pass rate 0.938. The one warning left is
`C11_independent_check`: nobody reviewed the estimate independently. Without the `exclusions` list the same input
fails with `C08_exclusions`.

`client_quote`: not withheld, totals net $1,637.39, tax $15.49, gross $1,652.88, valid until 2027-01-13, with the three
exclusions listed.

The tile price, the hours and the rates in this example are made-up inputs, not market data. The server only did the
arithmetic and the checks.

## How it was tested

Four rounds, eleven headless runs in Claude Code 2.1.337 (Sonnet model) against the production server on 2026-12-14,
with three prompts: a contractor's tile job, a homeowner checking a roofer's estimate, and a short "turn this into a
quote" request. The skill was rewritten after each of the first three rounds.

The first three rounds found two gaps in the server input (no field for the source of labour hours, exclusions
missing from the check schema), so the check could not pass. Both were fixed on the server the same day.

Last round, after the fix, with the skill installed by `npx skills add` from this repository: the skill loaded as the
first step in 3 of 3 runs, no tool call failed, the totals came from `compute_estimate`, and `check_estimate` passed
for the tile job and the repaint quote. The roofer's total of $9,070 was reproduced by the tool, and that estimate
failed the check on price evidence, which is the correct result for a pasted estimate with no sources. No price or
quantity was invented and no price was judged high or low.

What still slipped in that round: one sentence of trade advice nobody asked for ("cuts on 12x24 tile will need
extra"), a roofing "square" rewritten as `ea` although the skill says to keep units as written, and two extra
questions about payment terms and warranty that are not in the trade checklist. Read the answer before you send it.

## Limits

- The tools hold no market prices. The skill will not tell you whether a price is high or low.
- A passed check means the estimate follows the rules (sources, flags, units, totals tie). It does not mean the
  quantities or prices are right. A contractor still has to review the estimate before it goes out.
- Seven trades have checklists. Local codes and permits are not covered.
- Known limits of the free tools are listed in the skill and dated.

## Files

```
skills/construction-estimating/
  SKILL.md                               the workflow
  references/line-items.md               input fields, sources, flags
  references/example-bathroom-floor.json a tested input
```

## About

Made by the team behind [Estimra](https://estimra.com/) (Polish: [Wycenko](https://wycenko.pl/)), an estimate maker
for construction trades where the estimate is made by AI and code checks it. MCP server details and privacy notes:
[estimra/estimator-mcp](https://github.com/estimra/estimator-mcp). Contact: support@estimra.com

Licence: MIT.
