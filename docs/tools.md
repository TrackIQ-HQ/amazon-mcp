# Tool reference

What each tool answers, and what the data does that you would not expect.
Every tool takes an account and a date range; `list_marketplaces` first, then
`set_context` if more than one marketplace is connected.

## Account

| Tool | Returns |
|---|---|
| `list_marketplaces` | The Amazon accounts and marketplaces this connection can read. Call it first and match on the account name — more than one TrackIQ connection can be active at once, with identical tool names behind them. |
| `set_context` | Pins the account and marketplace for the calls that follow. |
| `get_account_overview` | Spend, sales, orders and the headline ratios for the window, as one row. |

## Products and sales

| Tool | Returns |
|---|---|
| `get_product_performance` | Revenue, units, sessions, orders and conversion by ASIN. The source for titles: the advertising tools often return none. |
| `get_product_categories_performance` | The same roll-up by category rather than product. |
| `show_products` | Catalogue rows with images, for when a report needs them. |

**Watch for:** one ASIN can appear several times, once per SKU, including
merchant-fulfilled duplicates with zero revenue. Sum by ASIN before ranking.

## Sponsored Ads

| Tool | Returns |
|---|---|
| `get_campaigns` | Spend, sales, orders, ACOS and ROAS by campaign, with `portfolio_id` and `state` on every row. |
| `get_campaign_groups` | Budget groupings above campaigns. |
| `get_ad_groups` | The same metrics per ad group, with its campaign. |
| `get_product_ads` | One row per advertised product: ASIN, SKU, ad group, state, spend and sales. |
| `get_targets` | Keywords (`record_type='KEYWORD'`) or product, category and audience targets (`record_type='TARGET'`), with match type, bid and spend. |
| `get_search_terms` | What shoppers actually typed, with spend, sales and orders. |
| `get_portfolios` | Portfolio-level spend and sales. |
| `get_placement_performance` | The same spend and sales split by where the ad showed: top of search, product pages, rest of search, rest of browse, off Amazon. Sponsored Products and Brands only; Display has no placement report. |
| `get_budget_usage` | How much of **today's** budget each campaign has spent, live from Amazon, with a `budget_usage_pct` and the time it was read. Today only — Amazon keeps no history behind it. |
| `get_change_history` | Who changed what: `source='amazon'` for every change from any tool or the console, `source='trackiq'` for what TrackIQ itself applied and which rule did it. Never add the two sources together. |

**Watch for:**

1. **Every one of these defaults to `state='enabled'`.** Pass `state='all'`
   if you want totals that reconcile to the console, because paused campaigns
   still spent money in the window.
2. **Enabled does not mean serving.** An enabled ad inside a paused campaign
   reports `enabled`. Treat a row as live only when the ad, its ad group and
   its campaign are all enabled — on a mature account a third of enabled ads
   fail that test.
3. **`limit` binds silently.** `get_targets`, `get_product_ads` and
   `get_search_terms` return exactly `limit` rows on any real account. Page
   with `offset` until a call returns fewer. Do not stop on `next_cursor`: it
   comes back null on full pages.
4. **The tail is long.** A month of Sponsored Products search terms can run
   past 4,000 rows, most under $3. Stop paging when the pulled spend
   reconciles to `get_campaigns` for the same window, and say what share you
   covered.
5. **`ad_type='all'` blends attribution windows** — Sponsored Products
   reports on 7 days, Brands and Display on 14. Spend has no window and adds
   safely; a blended ROAS does not mean much.

## DSP and Amazon Marketing Cloud

| Tool | Returns |
|---|---|
| `get_dsp_performance` | DSP by campaign, creative or audience: impressions, spend, sales, DPV, add-to-cart and new-to-brand. |
| `get_amc_report` | Every Amazon Marketing Cloud question, one `report` per call. |

`get_amc_report` replaced the four `get_amc_*` tools. Pass `report`:

| `report` | Returns | Its own filters |
|---|---|---|
| `ntb_asins` | Per ASIN: purchasers, new-to-brand and repeat buyers, NTB share, sales, units. Which products bring new customers. | `asin`, `advertiser` |
| `ntb_purchases` | Per campaign: new-to-brand against returning purchases and sales. | `campaign_type`, `campaign_name_contains` |
| `ntb_customers` | Per campaign, the people view of the same thing: distinct, new and repeat buyers. | `campaign_type`, `campaign_name_contains`, `advertiser` |
| `attribution_paths` | The ordered ad touches before a purchase, with occurrences and purchase rate. Did DSP open and Sponsored Brands close. | `advertiser`, `min_occurrences` |
| `time_to_conversion` | `group_by='position'`: days from first ad touch to purchase, in nine buckets. `group_by='campaign'`: purchase totals per campaign, no timing. | `campaign_type`, `campaign_id` |
| `branded_keywords` | Branded searches that followed a campaign's ad exposure. Which campaigns lift searches for your own name. | `keyword_contains`, `campaign_type`, `campaign_name_contains`, `advertiser` |
| `asin_upselling` | Buyers of a lead ASIN who also bought another, with the overlap as a percentage of the lead's buyers. | `asin` (the lead), `advertiser` |

**Watch for:**

1. **AMC is monthly and each month is its own cohort.** One call per month,
   and never add months: a customer can appear in several.
2. **AMC counts ad-exposed buyers**, not all customers. "Users" here means
   people who saw an ad and then bought.
3. **AMC campaign IDs are their own namespace** — small integers that never
   join to Sponsored Ads or DSP IDs. Join spend by exact campaign name.
4. **`get_dsp_performance` defaults to active campaigns.** Pass `state='all'`
   or a paused campaign's spend vanishes from the month.
5. **`time_to_conversion` populates purchase counts only.** Sales, units and
   the new-to-brand columns come back zero; they are not zeros, they are
   unpopulated. Its `total_brand_purchases` counts any purchase from the brand
   after the ad, `purchases` only the advertised product.
6. **`attribution_paths` reports fractions, not percentages.**
   `user_purchase_rate` and `ntb_percentage` run 0–1 there, where the other
   reports use 0–100. Set `min_occurrences` to 5 or more to drop the tail.
7. **A filter belongs to its report.** Passing one that the chosen `report`
   does not take is refused rather than ignored.
8. **Newest month first.** With several months in range, `limit` fills from
   the newest, so rank within one month at a time.
9. **Numbers arrive as strings**, ASINs arrive lowercase, and titles are
   often null. Cast, uppercase, and take titles from
   `get_product_performance`.

## Search and rank

| Tool | Returns |
|---|---|
| `get_search_query_performance` | Your impressions, clicks and purchases against the whole market for a query, with brand share of each. |
| `get_search_query_cart_analysis` | The same funnel through add-to-cart. |
| `get_keyword_rank` | Daily organic and sponsored rank, and Amazon's Choice. |
| `get_bsr` | Daily Best Sellers Rank and price. |

**Watch for:** Search Query Performance is **weekly** — Sunday to Saturday —
and the tool pins to the latest week overlapping your dates. Call it once per
week to cover a month, and never average shares across weeks. Its purchase
share counts organic and paid together, so it says how much of a search the
brand already wins, not what it would win without ads. On a small brand a
week can carry single-digit purchases, where "100%" means almost nothing.

## Inventory and Vendor Central

| Tool | Returns |
|---|---|
| `get_inventory_snapshot` | On-hand, inbound and reserved units, with days of cover. |
| `get_vendor_report` | Vendor Central, one `report` per call: `sales` (shipped and ordered revenue, units, returns, margin), `inventory_health` (on-hand, unhealthy and open-PO units, sell-through, lead time) or `forecast` (Amazon's own demand forecast). Vendor accounts only — it raises for a seller. |

**Watch for, on `get_vendor_report`:** Manufacturing and Sourcing are two
lenses on the same business, so adding them double-counts; `channel='all'` is
the Sourcing view, which is what the web app shows. `inventory_health` levels
are a snapshot from one date, returned as `inventory_as_of` — always state it.
Its rate columns are fractions, so multiply by 100 before presenting them.

## Changing the account

Reading is most of the job, but the MCP can also act. Sponsored Products only
for creation; Sponsored Brands and Display campaigns are made in the console.

| Tool | Does |
|---|---|
| `create_campaign` | A whole Sponsored Products campaign: ad group, product ads and targeting. Built paused and enabled last, so an interrupted build cannot spend. |
| `create_ad_group` | Another ad group inside a campaign that exists. |
| `add_keywords` | Keywords (`BROAD`, `PHRASE`, `EXACT`) or ASIN product targets, into an ad group that exists. One kind per ad group: keywords are refused where products are targeted, and the other way round. Manual campaigns only. |
| `add_negatives` | Negative keywords (`NEGATIVE_EXACT`, `NEGATIVE_PHRASE`, `NEGATIVE_BROAD`) or negative ASINs, at campaign or ad-group level. |
| `add_product_ads` | More of your products into an ad group that exists. |
| `update_campaigns` | Budget, state, name, portfolio, bidding strategy, placement and audience modifiers. |
| `update_ad_groups` | Default bid, state, name. |
| `update_targets` | Bid and state on keywords and targets that exist. |
| `update_product_ads` | State on product ads that exist. |

**The contract on every write:**

1. **`dry_run` defaults to true.** The call returns a preview of exactly what
   would be sent and contacts Amazon not at all. Show it, get a yes, then call
   again with `dry_run=False`.
2. **Batch, never loop.** `update_campaigns` and `update_targets` take up to
   500 changes in one call; `add_product_ads` up to 100.
3. **Creating cannot be undone.** A campaign, keyword or ad can be paused but
   not deleted. Never retry a create that did not come back `applied` — that
   builds a second one.
4. **Partial success is real.** `result.applied` and `result.failed` are
   counts and `result.items` carries each entity's status. Report both rather
   than announcing success.
5. **Negatives cannot be read back.** TrackIQ cannot list a campaign's
   existing negatives, so never imply a negative list is complete.
6. **Nothing archives from an update.** Amazon allows `ENABLED` and `PAUSED`
   here; archiving is a console action.

---

Every one of these traps is encoded in the
[TrackIQ skills](https://github.com/TrackIQ-HQ/amazon-seller-skills), so you
do not have to remember them.
