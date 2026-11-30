Delivery Profit Tracker v8

Changes:
- Google Maps driving time entry is now split into Hours and Minutes, matching Google Maps display.
- Total work time displays as e.g. 3 hr 14 min.
- Saved plans retain their existing total-minute data and load into the new Hours/Minutes fields.
- Existing local storage key is unchanged.
- Service worker cache version bumped to delivery-profit-tracker-v8.

Upload index.html and sw.js to the repository root. Existing manifest and icons can remain unchanged.


Version 13 upgrades:
- Active form draft auto-saves to localStorage key profit_tracker_active_draft_v1.
- Monthly report includes fuel, wear & tear, and toll cost allocations.
- Copy Backup / Import Backup moves saved data between devices.
- Service worker cache is delivery-profit-tracker-v12. Cache updates do not clear localStorage.
