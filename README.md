# bay-area-first-check-angels

Bay Area angel investors, built for Spencer Brown. Private. Built by Instinct. No outreach from this repo.

Day 1 (2026-12-03): **808 people**, in `bay-area-first-check-angels_2026-12-03_partNN.csv` (100 rows per part). Every row has a LinkedIn URL.

## Honest read on "first check"
Almost no angel publishes "I write first checks" on a page we can verify. So rows are tiered by evidence, and the tier is in the `segment` column:

| segment | rows | meaning |
|---|---|---|
| A_first_check_signal | 83 | Bay Area, describes themselves as angel/solo GP/scout AND their own LinkedIn headline or About says first check, pre-seed, seed, inception or similar |
| B_active_angel | 609 | Bay Area, describes themselves as an angel investor/investing on their own LinkedIn headline or About. First-check behavior not confirmed |
| C_angel_group_member | 116 | Member of Sand Hill Angels (early-stage angel group), LinkedIn linked from the group's own member page. Personal city and first-check behavior not confirmed |

Fund partners, associates and VC staff are not included unless they also describe themselves as angels.

## Columns
- `rank`: order in the file (A first, then B, then C).
- `name`, `headline`, `location`: as printed on the person's own LinkedIn profile (segment A/B) or the Sand Hill Angels member page (C).
- `first_check_evidence`: the snippet of the person's About text the tier is based on.
- `linkedin`, `linkedin_source`: profile URL. `own_linkedin_profile_text` means the profile itself was the source and states the angel/location facts. For C it is the link on sandhillangels.com.
- `email`, `email_tier`, `email_source_url`: only filled when the address is printed on the person's own LinkedIn About text (`verified_self_published`, source URL is that profile). Org inboxes found on a profile are tagged `org_generic`. One address printed in a profile job entry is tagged `self_published_in_profile_experience_entry`. No guessed or pattern emails, no people-search or aggregator emails. Most angels publish none, so the column is mostly blank by design.
- `phone`, `phone_tier`, `phone_source_url`: same rule. Direct cells are essentially never public. Blank means none published.
- `source_url`: page the row came from.
- `notes`: caveats.

## Dedupe
By LinkedIn slug and normalized name within this list, and against SpencerBrown1717/angel-investors and SpencerBrown1717/early-investors-bay-area (Dec 2-3 files). People already in those repos were skipped.

## Known limits
- LinkedIn text came from search-index excerpts of the profiles, so About text is partial.
- Location is what the person lists on LinkedIn.
- Not every row is verified as currently investing.

## QA repairs (Dec 3)
Credentials, emoji, CJK and nickname glue stripped from names. One-letter-surname rows, the Bay Angels org profile and rows with LinkedIn slug/name conflicts or not-active investors were dropped.

## Enrichment columns (Dec 3, pass 1)
All taken from the person's own LinkedIn profile text (search-index excerpts), so partial. Blank means not found, never guessed.
- `current_role`: first current/most recent position listed.
- `sectors_from_profile_text`: sectors whose keywords appear in the profile text. A keyword match, not a confirmed thesis.
- `stages_mentioned`: pre-seed / seed / series A if the profile text names them.
- `check_size_stated`: only when the profile states a dollar range next to words like check or invest.
- `portfolio_self_described`: portfolio or "invested in" text as the person wrote it. Not independently checked.
- `websites_on_profile`, `x_handle_on_profile`: non-LinkedIn links printed in the profile.
- `email` additions this pass: `verified_own_site` = an address printed on the person's own website, where the page names them and the domain matches (source URL on the row). 9 rows added.


## Update (Dec 3, 3:30 PM): emails and Midas List segment
- Email pass 2: searched each person's own site, profile-listed sites and the web. Kept an address only if its domain matches the person's firm/site as listed on their profile. People-search sites, free-mail addresses and role inboxes (info@, hello@, invest@) were rejected. New tiers: `verified_own_site` (page on the same domain names the person), `verified_firm_or_own_site` (firm page on the same domain), `third_party_unverified` (aggregator or press page, may be stale or pattern-based by that site; verify before use).
- New segment `D_midas_list_2026` (67 rows): Bay Area investors on the Forbes Midas List 2026 (list mirror: https://superscout.co/rankings/forbes-midas-list/2026). These are institutional VCs, not first-check angels. Bay Area basis is in `notes` (LinkedIn text, or firm HQ for 9 where the profile text had no location).
- `warm_intro_*` columns come from the warm-intro mapper and are preserved.


## Update (Dec 4): QA labels
- `retired_status` / `retired_status_note` (9 rows): headline says retired. `*_still_investing` = retired from a career but investing per headline or role. `retired_status_unclear_may_not_invest` = headline gives no sign of current investing. Rows are kept so nothing is lost; prune as needed.
- Ming Yong email: tier set to `self_published_on_linkedin_unconfirmed`. Not found on any first-party page.
- Phones (Peter Morris, Roshni Suresh): remain `self_published_on_linkedin_about_unconfirmed`.


## Update (Dec 4): Signal NFX segment
- New segment `E_solo_angel` and `E_fund_investor` (was `E_signal_nfx_directory`): Bay Area investors from public Signal (signal.nfx.com) profile pages, `source_url` = the Signal profile. Pulled through the public search index of Signal profile pages (not a bulk crawl; Signal's robots.txt sets an 8 second crawl delay). Name, headline/fund, location and range come from the profile text; Signal is community-edited.
- LinkedIn found by name + headline/fund match against Bay/California location. Deduped by LinkedIn slug and name against this repo and the angel-investors, usa-first-check-angels, early-investors-asia, early-investors-europe, early-investors-bay-area and lead-round-investors repos.
- Signal shows no emails, so these rows have email tier `none`. Many are VC partners, scouts or associates, not solo angels; see `headline` and `first_check_evidence`.

- Segment E split (Dec 4): `E_solo_angel` vs `E_fund_investor`, set mechanically from the Signal headline (fund_investor if it names a partner/principal/associate/scout/VC/capital/ventures/fund/managing director role; otherwise solo_angel). Both are Signal-sourced and community-edited. Headline-based, so check borderline rows.

- Dec 4 later pass: +53 Signal rows from the shared dump (angel-investors/nfx_shared/profiles_part001.jsonl, Bay Area in the profile header), deduped by name and LinkedIn slug against nfx_shared/dedupe lists for all 7 investor repos.


- Dec 4 (1:40 PM) pass: +35 Signal rows (part15) from angel-investors/nfx_shared parts 002 and 003. 140 of 960 profiles had a Bay Area location, 104 were already in this repo or one of the 7 sibling dedupe lists (by name or LinkedIn slug), 1 had no LinkedIn URL. LinkedIn URL is the one printed on the Signal profile (not name-searched). Same E_solo_angel / E_fund_investor headline split. No emails (Signal shows none).


- Dec 4 (9:10 PM) pass: +322 Signal rows (part16) from angel-investors/nfx_shared parts 004-009 (2,880 profiles). 502 had a Bay Area location, 173 were already in this repo or the 7 sibling dedupe lists (name or LinkedIn slug), 7 had no LinkedIn URL on the Signal profile. LinkedIn URL is the one printed on the Signal profile. Split E_solo_angel 43 / E_fund_investor 279 by the same headline rule (many are VC staff, not solo angels). No emails (Signal shows none).


- Dec 4 (9:15 PM) pass, public LinkedIn search-index route (part17): 180 queries (Bay cities x angel/first-check/pre-seed phrasings), 753 distinct profiles, filtered to Bay location, angel or early-stage-investor wording in the person's own headline/About, no fund-staff-only roles, deduped by name and LinkedIn slug against this repo and the 7 sibling lists. Segment A only when headline/About says first check, pre-seed, inception or day 0 along with investing; otherwise B. Excerpts are partial, first-check behavior is unconfirmed for B, no emails found on this route (tier none).
