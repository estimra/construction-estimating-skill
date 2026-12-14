# Line items: fields, sources and flags

Input shared by `compute_estimate`, `check_estimate` and `client_quote`. Unknown fields are refused.

## Top level

| Field | Notes |
|---|---|
| `lang` | `en` = USD, imperial, estimra.com. `pl` = PLN, metric, wycenko.pl. |
| `mode` | `pro` contractor estimate (default), `tnd` tender or RFQ, `home` homeowner price range. |
| `parameters` | `labour_rate_minor` (per hour, minor units), `overhead_pct`, `profit_pct`, `material_markup_pct`, `contingency_pct`, `tax_mode` (`on_total`, `materials_only`, `none`), `tax_rate_pct`. All optional, default 0 and no tax. |
| `sections` | Optional list of `{id, title}`. Without it every line goes to one section. |
| `lines` | 1 to 300 lines, see below. |
| `exclusions` | Short sentences. Needed for `check_estimate` to pass in `pro` and `tnd`. |
| `project`, `scope`, `questions` | For `client_quote`. |

## A line

| Field | Notes |
|---|---|
| `item` | What is supplied or done, specific enough to buy or to do. |
| `unit`, `qty` | Unit from `list_units` (US: `ea`, `ft`, `sq ft`, `cu yd`, `lb`, `hr`, `job`, `day`). `qty` max 2 decimals, waste already included. |
| `qty_net`, `waste_pct` | Optional: the net quantity and the waste % that led to `qty`. |
| `section_id` | Only when you sent `sections`. |
| `type` | `firm` (default), `allowance`, `by_owner` (client supplies), `pass_through` (permit, rental, disposal fee), `subcontract`, `credit`. |
| `material_unit_cost_minor` | Net material cost per unit in cents or grosze. Leave out when unknown. |
| `labour_hours_per_unit` | Hours per unit, max 3 decimals. The user's figure. |
| `labour_hours_source` | Where the hours come from ("contractor's own norm", or "[ASSUMPTION] ..." for a guess). Send it with every line that has hours. |
| `qty_source` | `{kind, ref}`. Kinds: `drawing`, `specification`, `boq`, `user_measurement`, `brief`, `photo`, `derived`. `ref` says where exactly ("Sheet A2, bath 1", "5 ft x 8 ft measured by the contractor", "40 sq ft net + 10% waste"). |
| `price_source` | Either `{seller, url, date_read}` for a seller page you opened, or `{market_range_text}` for a price that is not a quoted seller price. |
| `flags` | `ASSUMPTION`, `NO_PRICE`, `MARKET_ESTIMATE`, `CLIENT_SUPPLIED`, `ALLOWANCE`, `EDITED`, `PRICE_OVERRIDE`, `CONTRADICTION`, `OUT_OF_REQUEST`. |
| `note` | Internal note, max 300 characters. Not shown to the client. |

Do not send `id`: the server numbers lines `section.number` (1.1, 1.2). The check results use those ids.

## Price evidence, in order of strength

1. Seller page: `price_source {seller, url, date_read}`. The line cost must equal the price on the page (net).
2. The user's own price: `price_source {market_range_text: "Contractor's own price, 2026-12"}` and flag `MARKET_ESTIMATE`.
3. No price: no cost, flag `NO_PRICE`, and a question for the user.

## Habits that keep an estimate honest

- One task carries the hours once. Material-only lines (adhesive, grout, fasteners) have no hours.
- Paint, primer, levelling compound: material as its own line, unit `ea` per container with the size in the item
  text ("Wall paint, 1 gal can"); labour as its own line per area.
- Fixed fees (permit, dumpster, rental) are `pass_through` lines with no hours.
- Everything the price does not cover is an exclusion in plain words.
- A question to the client is about the job (access, finish level, who supplies), never about the contractor's rates.
