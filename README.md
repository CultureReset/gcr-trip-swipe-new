# gcr-trip-swipe-new

A late-May 2026 copy of the [`gulf-coast-radar`](https://github.com/CultureReset/gulf-coast-radar) working tree that adds the CyberCheck login pages and a restaurant menu editor alongside the Gulf Coast Radar site, API and data scripts.

Despite the name, most of the work here went into the menu editor in `restaurant-menu-editor/`: editing menu and drink sections, daily specials with meal times, rotating items like catch of the day, and image uploads to the GCR API's storage. Work continued in [`restaurant-menu-editor`](https://github.com/CultureReset/restaurant-menu-editor). Nothing runs from this repo.

| Path | What it holds |
|---|---|
| `restaurant-menu-editor/` | The menu editor |
| `cybercheck-login/` | A copy of the CyberCheck platform pages |
| `gulf-coast-radar/`, `saas-api/`, `saas-dashboard/` | The site, API and dashboard, as in `gulf-coast-radar` |
| `CSV-TEMPLATES/`, root scripts | Import templates and data scripts |

Last changed May 29, 2026.

## Secrets and environment

`populate-all-data.js` now reads `SUPABASE_SERVICE_ROLE_KEY` from the environment and stops if it is missing (Nov 17). Removing a value from the latest commit does not remove it from git history, so any key that was committed earlier should be treated as exposed until it is rotated.
