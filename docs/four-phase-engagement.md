# Four-phase engagement program

The four-phase engagement steps, consolidated from the [stakeout-search-teardown](https://github.com/Locafy/stakeout-search-teardown) investigation and verified against this repository's bundled template schemas (`src/lib/duoplus/template-schema.ts`) and setup defaults (`SETUP.md` section 4).

The program turns each phone into a synthetic local customer: over a fixed-duration cycle it runs warmup browsing, then local-pack GBP clicks, Maps saves and reviews, competitor conversions, and post-cycle maintenance. The scheduler owns cadence, leases, evidence, and completion gates; the DuoPlus account still owns the tap-by-tap RPA graphs.

## Program structure

Each device has a dedicated client and city. A reusable program defines four consecutive phases. A five-task daily routine continues throughout by default; phase tasks are additional, and operators may stop the daily routine after warmup.

| Phase | Allowed duration | Default cycle days | Tasks per day |
| --- | --- | --- | --- |
| Warmup | 10–14 days | 1–10 | 5 daily tasks |
| Money | 2–5 days | 11–13 | 5 daily + 4 phase tasks |
| Final squeeze | 1–3 days | 14–16 | 5 daily + 6 phase tasks |
| After action | 10–14 days | 17–30 | 5 daily + 4 phase tasks |

The shipped defaults are warmup 10 days, Money 3 days, final squeeze 3 days, and after action 14 days: 236 runs per device. Maximum phase durations produce a 36-day program. Dates and run estimates recalculate when durations or counts change, and runtime estimates exclude phone startup, shutdown, retries, and required gaps.

## The four steps

1. **Warmup.** The device builds account history with the five daily tasks only. No phase tasks run yet. Later phases gate on successful warmup occurrences and distinct successful local dates, so warmup coverage is a hard prerequisite, not a suggestion.
2. **Money.** Four phase tasks are added on top of the daily routine. Money tasks additionally require configured app coverage earned during warmup; completing several planned days on one actual date counts as one active date. This is the phase that aims engagement templates at the client's keyword and listing.
3. **Final squeeze.** Six phase tasks, the heaviest daily load of the program, on top of the daily routine.
4. **After action.** Four phase tasks wind the device down while the daily routine continues.

Advancement rules enforced by worker and database submission checks:

- A new phase requires successful completion of the required occurrences in the previous phase; missing materialized rows also block advancement.
- Failed and cancelled runs do not count as completed, and retries cannot award duplicate occurrence credit.
- Missed prerequisites show recovery needed; existing execution windows stay fixed, and expired tasks are not extended automatically.
- Database constraints retain device client and city dedication across later cycles.

## Engagement templates

Each rule maps to a synced RPA template and an app, with duration and local time. The six bundled engagement templates and their declared inputs are:

| Template | Inputs |
| --- | --- |
| `$ Chrome AIO + Local Pack GBP Click` | `search_term` (keyword/query to search in Chrome), `business_name` (exact GBP/business title text), `ai_overview_text`, `ai_show_more_text`, `more_businesses_text`, `finder_terminal_text` (optional Local Finder terminal marker); internal `gbp_visible` |
| `$ Gmail_ Open Unread_Read Emails` | `email_send_to` (one recipient per line), `compose_subject` (one line selected randomly), `email_body` |
| `$ Maps App Daily Actions Reviews + SAVE` | `search_terms` (one Maps search phrase per line; one is selected per run) |
| `$ Google app; Semi-Daily DISCOVERY FEED` | none |
| `$Chrome app_ 2nd CONVERSION` | `competition_gbp` (competitor business name), `search_term` (discovery keywords, one per line), `listing_text` (target business listing text); internal `competitor_name`, `gbp_vis` |
| `$ Maps App_ Daily - Brand Save Fav List` | `business_name` (business to search and save in Google Maps), `save_list` (default "Favorites"; also Want to go, Starred, or a custom list) |

The scheduler records DuoPlus action evidence such as `OPEN_APP` and `CLICK_ELEMENT` with successful/failed totals. Action counts never add readiness points.

## Caveats

From the teardown investigation ([findings/ENGAGEMENT.md](https://github.com/Locafy/stakeout-search-teardown/blob/main/findings/ENGAGEMENT.md)):

- **The tap graphs are not in this repository.** The RPA graph lives in DuoPlus, so the actual clicks inside a template such as "GBP Click" cannot be mapped from public code; only template names and inputs are here.
- **The worker has not run live devices.** This repository's own README states it; treat the 236-run default as a design target until one live cycle proves it.
- **No proven link to stakeoutsearch.com.** No live Stakeout response names DuoPlus, StakeoutOps, a template, or these packages. The overlap is the founder account, "stakeout" in repo names, and shared field names with the rank worker.
- **The signals are synthetic.** The program manufactures local-pack clicks, Maps saves, and review-shaped activity to move rankings. That is the point, but it is also what Google Business Profile policy and the FTC consumer-review rule (16 CFR Part 465) treat as manufactured; the teardown's [rebuild/SCHEDULER.md](https://github.com/Locafy/stakeout-search-teardown/blob/main/rebuild/SCHEDULER.md) documents the trade-off and the observation-only alternatives (rank tracker, listing-edit test loop) that reuse the same phase engine.

## Sources

- [stakeout-search-teardown](https://github.com/Locafy/stakeout-search-teardown): `findings/ENGAGEMENT.md` (four-phase writeup, templates, caveats), `investigation/docs/AUTOMATION.md` section 15 (phone-side engagement evidence), `rebuild/SCHEDULER.md` (why the scheduler was not rebuilt).
- This repository: `docs/four-phase-upgrade.md` (program behavior and completion rules), `SETUP.md` section 4 (shipped defaults), `src/lib/duoplus/template-schema.ts` (bundled template inputs).