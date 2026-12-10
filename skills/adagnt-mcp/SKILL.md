---
name: adagnt-mcp
description: The AdAgnt tool-call contract — how to resolve accounts, the hard argument limits that reject calls, what each error code means, and how quota works. Load this before calling AdAgnt tools so calls succeed first time instead of failing validation.
---

# AdAgnt tool-call contract

352 tools across eight ad platforms. Most failed calls are not hard problems —
they are the same handful of avoidable mistakes. This is that list.

## 1. Resolve the account before anything else

Tools operate on the user's *primary* account for a platform unless told
otherwise.

- `get_connections_status` — what is connected: every platform, its live accounts by name, and a Connect link for the rest
- `list_connected_accounts` — the account ids the other tools take, and which is primary
- `switch_primary_account` — change the default (a write)

`get_connections_status`, `list_connected_accounts` and `list_pending_actions` start with the AdAgnt login they are for: a chat can hold more than one AdAgnt login, and each answers for its own accounts.

**Amazon is different.** Every Amazon tool needs a **profile**, which pairs an
advertiser account with one marketplace. Call `amazon_list_profiles` first and
pass the profile explicitly. A US profile cannot see UK campaigns.

**AppLovin** uses accounts from `applovin_list_accounts`.

AdAgnt answers only from the ad accounts the person connected. Nothing is
answered from sample data. When a platform cannot answer you get `NO_ACCOUNT`,
and the message says which of four things it is:

- **Not connected** — the message carries the Connect link (it opens that
  platform's own sign-in). Give the user the link, or call
  `get_connections_status` to show the card.
- **The login has no ad accounts** — the message says which login to use.
- **The platform did not answer just now** — ask again in a few minutes.
- **Coming soon** — "Meta Ads is coming soon to AdAgnt. Today AdAgnt works
  with …". That is the whole answer for that platform: say it, name the
  platforms that work today, and stop.

## 2. Hard argument limits that reject the call

These are enforced by schema. Getting them wrong returns `INVALID_ARGS` and
nothing is created.

| Tool | Field | Limit |
|---|---|---|
| `create_search_campaign` | `ad_groups[].headlines` | **exactly 15** |
| `create_search_campaign` | `ad_groups[].descriptions` | **exactly 4** |
| `create_search_campaign` | `ad_groups[].keywords` | **at least 5** |
| `create_ad` | `headlines` | 3–15 |
| `update_ad_headlines` | `headlines` | 3–15 |

**Write the full set yourself.** Do not ask the user for fifteen headlines, and
never promise them a smaller number — Google itself allows 3–15 headlines and
2–4 descriptions, so this constraint is AdAgnt's and stricter than the platform's.

## 3. Order of operations that actually matters

- **`get_revenue_attribution` throws without saved revenue assumptions.** Check
  `list_revenue_sources` first; if empty, propose `set_revenue_assumptions`
  (a provider label plus the user's average order value — nothing is connected
  to GA4, Shopify, Stripe or Klaviyo; revenue is modelled as conversions ×
  order value for the days each report covers) and wait for approval. Do not
  call it and report the error as a finding. `get_roas_estimates` answers
  without them, from each platform's own conversion value.
- **Keyword research before campaign creation.** `research_keywords` returns
  real volumes, competition and bid ranges. Inventing keywords wastes the
  user's money.
- **Assets before campaigns** on Meta and TikTok —
  `validate_and_prepare_*_assets`, `upload_tiktok_images`, `validate_video`.
- **Amazon:** profile → campaign → ad group → product ad → keywords. Each step
  needs the ID from the one before.

## 4. Error codes, and what each one actually means

| Code | Meaning | What to do |
|---|---|---|
| `INVALID_ARGS` | Arguments failed validation | Read the message — it names the field. Fix and retry **once**. |
| `NOT_FOUND` | The named object does not exist | List first, then act on a real ID. Never guess an ID. |
| `NO_ACCOUNT` | The platform cannot answer for this person: not connected, a login with no ad accounts, the platform did not answer, or the platform is coming soon. The message says which. | Report the message as written (it carries the Connect link when there is one). Do not retry, and do not answer from memory or examples instead. |
| `FORBIDDEN` | This agent may not do that, for example approve a proposal it filed itself | Say who can: the account owner, on the card or in the AdAgnt app. Do not retry. |
| `NOT_SUPPORTED` | The operation is not available on this driver | Not a bug. Say so plainly and stop. |
| `PLATFORM_ERROR` | The ad platform itself rejected the call | Report the platform's reason. Do not retry a write. |
| `QUOTA_EXCEEDED` | A monthly allowance was reached (Free plan: 100 reads and 10 changes a month). The message says when the allowance starts again and where the plans are | Pass the message on as it is. `get_usage_status` shows what is left, the reset date and the plans above. |

**Known `NOT_SUPPORTED`: AppLovin on a live account.** All writes throw, plus
creative-set listing, asset listing and targeting search. Campaign reads and
the whole reporting surface work. Tell the user which they are hitting rather
than implying a bug.

## 5. Writes

- **On a connected ad account a write files a proposal.** The call returns
  `status: pending_approval` with the current and proposed values, and nothing
  has changed. The account owner approves it on the card shown with the result
  or in the AdAgnt app; AdAgnt then makes the change once and reads the
  platform back. `list_pending_actions` shows what is waiting. Approving your
  own proposal with `manage_action` is refused (`FORBIDDEN`).
- A few write tools change only AdAgnt's own records (monitors, schedules,
  strategy, revenue assumptions, to-dos, the primary account). Their
  descriptions say "Changes AdAgnt's own settings, not the ad account"; they
  run when called.
- Every write tool is annotated **destructive**, so ChatGPT raises its own
  permission prompt. That prompt describes intent, not values — it is not a
  substitute for showing the user the actual budget, keywords and ad copy.
- **Never auto-retry a write after an ambiguous failure.** That is how
  duplicate campaigns and double spend happen. Retry only `INVALID_ARGS`, which
  provably did nothing.
- **Verify with an independent read.** Do not report success or failure from
  the write's own return value alone. A write here has come back looking like a
  failure while the campaign was in fact created — reporting that verbatim
  would have had the user create it a second time. Call the matching list/get
  tool and report what you observed there.

## 6. Quota

Every plan, free included, connects any number of ad accounts. The free plan
allows 100 reads (reports, analysis, diagnostics) and 10 writes a month; paid
plans read without limit and allow more writes (Agency has no cap). A call
past the plan's monthly allowance returns `QUOTA_EXCEEDED`; when 20 are left, when 10 are left and when three or fewer are left, the answer carries a note saying how many. `get_usage_status` returns the plan, this month's reads and
writes so far, how many are left (null = no limit on this plan), the reset
date, and the plans above. When an allowance is hit, the tool stops cleanly —
nothing is left half-changed.

## 7. Results

Every tool returns a JSON object, and the MCP layer sends it as
`structuredContent` alongside the text. Read fields directly rather than
re-parsing the text block.
