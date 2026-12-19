# Official notification feed

`notifications.json` is the only production notification source. Currently empty: do not add examples or treat old schemes as fresh launches. The UI count is unread eligible entries, not the total number of schemes or an invented marketing count.

Each item needs:
- `id`: stable lowercase hyphenated ID; `revision`: stable version, changed only for a material source-backed change.
- `te`, `en`: plain text titles; `summaryTe`, `summaryEn`: careful scope, distinguish announcements/proposals from launched schemes and open applications.
- `source`: verified exact HTTPS government source URL (`gov.in` or `nic.in`). Read the source first, never only a search excerpt.
- `quote`: verbatim passage supporting the alert.
- `published`, `checked`: ISO YYYY-MM-DD actual source publication date and check date. Do not use check date as a launch date.
- `expires`: optional ISO date for a real deadline. Remove obsolete notices during the existing currency review.

No HTML. No private contact details. No examples in production. No new watcher/service needed: the existing scheme-currency duty publishes source-checked notices here with the normal Pages deploy/cache QA gate.

Read status uses local storage per device/browser, keyed by id:revision. Reading is explicit. Opening the bell does not clear the count. Revised notices become unread again. Expired/future/unverified items are filtered out. The feed is refreshed on page load, return to foreground, online reconnection or manual Refresh, without polling. Failed reads are labelled offline/stale and use the last saved feed.

There is no background push infrastructure. Closed apps do not fetch new notices. `setAppBadge` is attempted where available and failures are caught; OS/browser support, installation, permissions and icon color vary. The app cannot force green OS icons. In-app green count is the reliable UI. No permission prompt or device-token collection is implemented.

## Courses and accommodation (24 October2026)
User permits paid course listings, not spending or registration. The same feed supports `category`: `scheme`, `course` or `accommodation` (legacy omitted = scheme); `cost`: `free`, `paid` or `unknown` (omitted = unknown). These are displayed, with a category filter; total unread badge still covers ALL categories. No fake event is added merely because a listing was added.

Accepted exact HTTPS sources: gov.in/nic.in domains, nptel.ac.in (added 16 Dec 2026 for the official NPTEL online-course platform, onlinecourses.nptel.ac.in - a host allowlist entry only, the notice itself was read and verified), aptonline.in (added 19 Dec 2026 for tgemrs.aptonline.in, the Telangana government's online admissions portal used by the TGES for the EMRS selection test - host allowlist entry only, the notification document was read and verified), plus explicitly allowlisted bank hosts `sbi.bank.in`, `bankofbaroda.bank.in`, `www.unionbankofindia.bank.in`. This validates a source HOST, not the contents or its author. Read and verify the actual source/quotation/date/current scope before publication. Unlisted provider sites are not silently accepted; require independently verified identity and a reviewed allowlist change. No rseti.in government-identity assumption.
Optional `applyUrl`: a notice may carry one extra link to an application portal. It must be HTTPS and pass the same host allowlist; a notice whose applyUrl fails that check is rejected like any other invalid item. When present the card shows a second link, "Open application portal"; notices without it render exactly as before. Added 19 Dec 2026 with the EMRS 2027-28 notice.

Course notices must distinguish beginner CTS from CITS instructor training and name trade-specific eligibility, true deadline, published fees, certificate costs and current batch status. Accommodation notices must distinguish a general policy from available hostel places; state gender/safety/residency restrictions and meals/mess costs where verified. Unknowns remain explicit. Do not invent a publication date or turn old fees/course catalogues into fresh batch notices. If no new dated announcement has been verified, leave feed empty. Existing source-check responsibility continues; no duplicate monitor.

## Category/index notice bars (24 October2026)
A verified notice can carry `sectionIds`: an array of existing GS_DATA section IDs. Explicit mapping only: never guess a notice's audience from similar words. Each index tile and its opened section shows the mapped notices, including the separate application and course windows. No mapped notices means a clear empty state, NOT open admissions. Unread status never hides current date information from index bars.
Optional ISO YYYY-MM-DD fields: `applicationStart`, `applicationEnd`, `courseStart`, `courseEnd`. Missing dates remain unknown. Bad calendar dates and inverted windows are rejected. Application date status and course date status are calculated separately in Asia/Kolkata; being within date bounds is labelled precisely, not a seats/eligibility/acceptance guarantee. An application window may close while the course is still running. Set `expires` only for the actual notice's relevance end, not automatically the application cutoff if the course should remain visible. Do not infer course dates from the admission deadline. Quote must support dates too.
