# ZERO MANAGER — first mobile-ready offline prototype

## Included
- Worker profiles and editable daily rates with effective dates / rate history
- Daily work entries with editable agreed amount
- Mark work entries paid or pending; worker earned/paid/pending totals
- Income and expense records
- Daily journal with created-at and last-updated timestamps
- Habit checklist
- Full JSON backup and restore
- CSV exports for Excel / spreadsheet apps
- Local browser storage (IndexedDB), no account or cloud required

## Open on Android
1. Extract this ZIP.
2. Host the folder on an HTTPS static host (for example GitHub Pages) to enable PWA install and offline caching.
3. Open the HTTPS site in Chrome, use browser menu → Install app / Add to Home screen.
4. For an APK, open the published HTTPS PWA URL in PWABuilder and package it for Android.

## Important limitations of this first version
- CSV files open in Excel; native `.xlsx` import/export is not included in this starter build.
- Data is local to the browser/app profile. Clearing browser storage or uninstalling may erase it. Export JSON backups regularly.
- Weekly settlement is represented by dated work entries and paid/pending status; the next iteration can add a dedicated weekly settlement screen and receipt history.
- This is a prototype, not audited accounting software. Review records before relying on totals.

## Development
The app is a static PWA using IndexedDB. No build step or external runtime library is required.

## Version 1.1 menu
- Three-dot menu at the top-right: About, Import, Export.
- Export offers JSON (full backup) or Excel-compatible CSV files (one CSV per data section).
- Import offers JSON (restores the full backup) or Excel-compatible CSV (imports one section at a time; choose the matching `zero-manager-<section>.csv` file).
- Note: Excel option currently uses CSV files that open in Excel; native `.xlsx` workbooks are not yet supported.
