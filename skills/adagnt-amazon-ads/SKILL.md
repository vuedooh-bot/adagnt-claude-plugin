---
name: adagnt-amazon-ads
description: Amazon Ads through AdAgnt — Sponsored Products, Brands and Display, DSP, keyword harvesting from search terms, budget rules, bidding and attribution. Profiles come first. Use for any Amazon ads task. 67 tools.
---

# Amazon Ads

67 tools: 33 read, 34 write. The largest surface AdAgnt has after Google.

## Profiles come first — always

**Every Amazon call needs a profile.** A profile pairs an advertiser account
with a single marketplace: a US profile cannot see UK campaigns.

1. `amazon_list_profiles`
2. `amazon_get_profile` for detail
3. Pass the profile explicitly from then on

Skipping this is the single most common Amazon failure. `amazon_list_ad_accounts`
and `amazon_list_portfolios` show the wider account structure.

## The whole account in one call

`amazon_get_account_structure` returns a profile's Sponsored Products campaigns,
their ad groups, the products (ASIN, SKU) in each, keyword, target and negative
counts, budgets, bids and Amazon's status, and where each product runs. One
call reads what `amazon_list_sp_ad_groups` and `amazon_list_sp_product_ads`
read one campaign or ad group at a time. It holds no spend or sales; the
reports do.

`amazon_get_product_performance` answers which products earn: each advertised
ASIN's spend, sales, orders and ACOS across the profile, and the campaign where
it spent most.

## Three ad products, three build paths

**Sponsored Products** — the workhorse, keyword and product targeted:

`amazon_create_sp_campaign` → `amazon_create_sp_ad_group` →
`amazon_create_sp_product_ad` → `amazon_create_sp_keywords` /
`amazon_create_sp_targets`

Each step needs the ID from the one before.

**Sponsored Brands** — banner and brand presence:
`amazon_create_sb_campaign` → `amazon_create_sb_ad_group` →
`amazon_create_sb_ad` → `amazon_create_sb_keywords` / `amazon_create_sb_targets`.
`amazon_get_sb_landing_page_options` shows valid destinations.

**Sponsored Display** — retargeting and audiences:
`amazon_create_sd_campaign` → `amazon_create_sd_ad_group` →
`amazon_create_sd_product_ad` → `amazon_create_sd_targets`, creative via
`amazon_create_sd_creative`.

## Search terms are the goldmine

`amazon_get_negative_keyword_suggestions` is Amazon's wasted-spend answer. It
reads Amazon's Sponsored Products search-term report and runs AdAgnt's
wasted-spend ledger over it, with orders as conversions:

1. A search term is **wasted** only when its spend without orders is proven,
   against the profile's own orders, not to be luck (under 1 in 20). Each comes
   with the change that stops it (`amazon_create_sp_negative_keywords`, or
   `amazon_create_sp_negative_targets` for a product page), filed for approval.
2. A term with spend and no orders that is not proven is counted in
   `unproven_without_orders`. It is not wasted: say what it spent and that it
   has no orders so far.
3. Sponsored Brands and Display search terms are not read.

`amazon_get_sp_search_terms_report` shows the same rows as Amazon reports them.
And the same report in reverse finds growth:
`amazon_get_keyword_harvest_suggestions` lists converting search terms that are
not yet an exact keyword where they converted, each with a bid from the
profile's own numbers.

Harvest is one approval. Ask which manual ad group takes the winners, then call
`amazon_get_keyword_harvest_suggestions` with `target_ad_group_id`. The answer
carries `plan`: the terms added to that ad group as exact keywords, each at the
cost per click the search already paid (the plan never lowers a bid), then the
same terms negated (negative exact) in the ad groups they came from, never in
the target. `propose_plan` with that title and those steps files it as one plan
for one approval; where the answer holds `one_change` instead, call that
change's own tool. The steps run in order and stop at the first Amazon refuses,
and each negative is added only while the target holds the exact keyword and
Amazon reports it delivering, so a negative approved without its keyword is
not added.

No plan is made unless Amazon reports the target ad group, its campaign and a
product ad in it as delivering: say why, in Amazon's words, from the answer.
Terms left out of the plan (held paused in the target, held there at a bid
below what the search paid, blocked by a negative there, or already reaching an
exact keyword as a close variation) are named in the answer's note; say which
and why. AdAgnt has no tool that lists or removes
Sponsored Products negative keywords: they are seen and removed in the Amazon
Ads console, and undoing the plan does not remove them.

This harvest-and-negate loop is the core of Amazon account management. Run it
regularly rather than once.

## Reporting

`amazon_get_sp_campaigns_report`, `amazon_get_sp_targeting_report`,
`amazon_get_sb_campaigns_report`, `amazon_get_sd_campaigns_report`,
`amazon_get_brand_metrics_report`, and
`amazon_get_top_of_search_impression_share` — the last is the one that explains
why a well-bid campaign is not being seen.

`amazon_create_report_export` for bulk, `amazon_create_attribution_report` for
off-Amazon traffic.

## Bids and budgets

`amazon_set_bidding_strategy`, `amazon_set_bid_adjustments`,
`amazon_update_campaign_budget`, `amazon_create_budget_rule`.
`amazon_get_bid_recommendations` and `amazon_get_budget_recommendations` before
guessing. `amazon_get_account_budget_usage` shows pacing.

## Amazon's own recommendations

`amazon_list_recommendations` then `amazon_apply_recommendation`. **Applying is
a write that changes a live campaign** — propose it with the actual change
shown, never apply in bulk because Amazon suggested it.

## Amazon has no pause tool

Campaigns are created in an enabled state and start spending, and there is no
`pause_*` tool for Amazon. Use `amazon_update_sp_campaign` (or
`amazon_update_sb_campaign`) with `state` set to paused, immediately after
creating, unless the user asked for it to go live. Read it back before saying
it is paused.

## DSP

`amazon_list_dsp_advertisers`, `amazon_create_dsp_order`,
`amazon_create_dsp_line_item`, `amazon_create_dsp_creative`,
`amazon_get_dsp_report`. Programmatic display, separate from the Sponsored
products above.
