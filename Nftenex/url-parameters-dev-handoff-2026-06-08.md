# URL Parameters Dev Handoff

Date: 2026-06-08  
Site: `https://nftenex.com/`  
Scope: `url_parameters.csv` / `?p=INTERNAL_...`

## Summary

The `url_parameters.csv` export contains a large set of indexable parameter URLs such as:

- `https://nftenex.com/?p=INTERNAL_VIETNAM_CRYPTO`
- `https://nftenex.com/?p=INTERNAL_UK_TREASURY`
- `https://nftenex.com/?p=INTERNAL_LEDGER_IPO`
- `https://nftenex.com/page/2/?p=INTERNAL_VIETNAM_CRYPTO`

These are not valid SEO URLs. They are query-string variants that WordPress currently accepts and renders as:

- homepage for `/?p=...`
- paginated archive pages for `/page/N/?p=...`

This means Google can crawl and index large numbers of useless URLs.

## Current Findings

From `url_parameters.csv`:

- Total `INTERNAL_*` parameter URLs found: `774`
- Unique tokens:
  - `INTERNAL_LEDGER_IPO`
  - `INTERNAL_UK_TREASURY`
  - `INTERNAL_VIETNAM_CRYPTO`

Pattern:

- `/?p=INTERNAL_*`
- `/page/2/?p=INTERNAL_*`
- `/page/3/?p=INTERNAL_*`
- continues across pagination

Observed behavior on live site:

- `/?p=INTERNAL_VIETNAM_CRYPTO` -> `200 OK`, title `NFTenex`
- `/page/2/?p=INTERNAL_LEDGER_IPO` -> `200 OK`, title `Page 2 – NFTenex`
- no canonical present on these URLs
- robots currently allow index/follow

## Content Cleanup Already Completed

The content source that was still emitting these bad links was identified and fixed:

- Post ID: `7735`
- Title: `Senate Confirms Kevin Warsh as Fed Chair in 54-45 Vote`
- URL: `https://nftenex.com/senate-confirms-kevin-warsh-federal-reserve-chair-54-45-vote/`

Fixed replacements in that post:

- `INTERNAL_VIETNAM_CRYPTO`
  -> `https://nftenex.com/vietnam-q3-launch-regulated-crypto-asset-market/`
- `INTERNAL_UK_TREASURY`
  -> `https://nftenex.com/uk-treasury-digital-assets-transform-financial-markets/`
- `INTERNAL_LEDGER_IPO`
  -> `https://nftenex.com/ledger-pauses-us-ipo-plans-weak-crypto-market-conditions/`

Verification status:

- WordPress REST `content.raw` for post `7735` no longer contains any `INTERNAL_*` URLs
- full scan of all accessible `posts` and `pages` via REST `context=edit` returned `0` remaining `INTERNAL_*` links in raw content

Important:

- content cleanup is done
- router/query handling cleanup is still not done

## Root Cause

This is now a routing/query handling issue, not a remaining content issue.

WordPress is still treating invalid `?p=` values as valid requests instead of rejecting them.

Expected behavior:

- numeric shortlinks like `?p=123` may continue to work
- non-numeric `?p=INTERNAL_*` should not return `200`

Current behavior:

- any non-numeric `?p=` still resolves to a crawlable page

## Required Dev Fix

Implement a global rule to reject invalid non-numeric `?p=` requests.

### Preferred behavior

- allow: `?p=123`
- block: `?p=INTERNAL_*`
- block: any other non-numeric `?p=...`

### Recommended response

- HTTP `410 Gone`
- `X-Robots-Tag: noindex, nofollow`

### Implementation options

#### Option A: server-level rewrite rule

Recommended if Apache/Nginx access is available.

#### Option B: PHP-level early request block

Example logic:

- if `$_GET['p']` exists
- and it is not an integer string
- then return `410 Gone` and exit before rendering template

This can be implemented in theme/plugin code if server rules are not available.

## Why This Must Be Fixed Globally

Do not try to solve this by editing individual posts only.

Reason:

- content has already been cleaned
- the bad URLs still exist because the system accepts the query pattern itself
- any manually typed or discovered `?p=INTERNAL_*` URL still returns `200`

## Verification Checklist After Dev Fix

These URLs should stop returning `200`:

- `https://nftenex.com/?p=INTERNAL_VIETNAM_CRYPTO`
- `https://nftenex.com/?p=INTERNAL_UK_TREASURY`
- `https://nftenex.com/?p=INTERNAL_LEDGER_IPO`
- `https://nftenex.com/page/2/?p=INTERNAL_LEDGER_IPO`

Numeric shortlink behavior should remain unchanged for valid cases:

- `https://nftenex.com/?p=7489`

Post-fix validation:

1. Test the four sample `INTERNAL_*` URLs above
2. Confirm they return `410` or at minimum non-200
3. Confirm valid numeric `?p=123` behavior still works
4. Re-crawl `url_parameters.csv`
5. Verify the `INTERNAL_*` set is no longer indexable

## Notes

- Homepage and `/news/` source no longer expose `INTERNAL_*` links
- This issue is now isolated to URL handling rather than frontend link generation
