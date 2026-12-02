# How we test

1. **Submit.** We run a handful of small web tools (AI, developer, finance and file tools). Each one gets submitted through the directory's normal public form, the same way anyone would. No paid tiers, no badges, no link swaps.
2. **Record.** Every attempt is logged: accepted, paid only, badge required, captcha, login wall, broken form.
3. **Check.** Once a week a crawler reads each directory's sitemap and site search looking for our listings, opens the page and reads the link's `rel` attribute. Some listings also come in by email.
4. **Export.** This repo is generated from that log. Products and accounts are stripped; only per-directory totals are published.

Caveats:

- **Not found ≠ not listed.** Some directories render with JavaScript or block site search, so our crawler can't see the listing. That's why `accepted_waiting` is a big group.
- **`days_to_listing_max` is an upper bound.** We check weekly, so a listing that went live on day 2 may show up as day 7.
- Weekly link checks started in late November 2026, so older listings may be missing a `rel` value.
- `authority` is DataForSEO's domain rank (0–100), the only number here we didn't measure ourselves.

## Fields

| Field | Meaning |
|---|---|
| `domain` / `name` / `submit_url` | The directory and where to submit |
| `verdict` | `dofollow_verified` listed, dofollow link verified · `listed_nofollow` listed, nofollow · `listed_rel_unknown` listed (link type not checked yet) · `accepted_waiting` submission accepted, listing not seen yet · `free_needs_badge` free only if you add their badge / backlink · `paid_only` paid only · `never_seen_live` accepted several times, never seen a listing · `not_accepted` tried, couldn't get through · `down` site down · `skip_link_network` skipped: part of a link-selling network |
| `authority` | DataForSEO domain rank, 0–100 (null = not scored) |
| `free_submission` | `true` free · `false` paid only · `"badge_required"` free only with a backlink · `null` unknown |
| `requires_badge_or_backlink` | Free tier asks you to link back |
| `paid_prices_seen` | Prices we saw on their submit / pricing page |
| `login_required` / `captcha` | What stood in the way (null = not seen) |
| `submissions_tested` | Different products we submitted |
| `submissions_accepted` | Of those, how many the directory accepted |
| `listings_verified` | Of those, how many we found live |
| `dofollow_seen` / `nofollow_seen` | Live listings by link type, as read from the page |
| `listing_rate` | Listings found ÷ submissions, for directories our crawler can check (null = can't check) |
| `days_to_listing_max` | Median days from submission to first seeing the listing (upper bound) |
| `link_network` | We think it's part of a link-selling network |
| `last_checked` | Last time we touched this directory |
