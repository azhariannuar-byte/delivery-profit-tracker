DELIVERY PROFIT TRACKER — ROUTE & STACKING EDITION

Installable Android PWA. Upload every file in this folder to the root of the existing GitHub Pages repository, replacing files with the same names.

New Route & Stacking Simulator:
- Add multiple job payouts and calculate combined earnings/20% uParcel commission.
- Open Google Maps directly and build the stops there; return to the app to enter total distance and driving time.
- Saved estimates are clickable and reopen the original job payouts and route assumptions for actual-result entry.
- Add a configurable distance buffer (default 5%) for route uncertainty; actual odometer distance should replace the estimate after the trip.
- Enter toll, parking and other expenses manually. Toll charges are not guessed or automatically fetched.
- Fuel is calculated from route km, traffic fuel efficiency and the current fuel price entered by the user.
- Vehicle wear reserve defaults to RM0.25/km as a provisional planning estimate; change it if your current assumption changes.
- Shows gross RM/km against the user's hard floor >RM1.00/km and preferred target >RM1.20/km, plus net profit and net RM/km after costs.
- Flags work scheduled on a rest day (e.g. Friday).
- Saves plans locally on this device; record actual odometer km, fuel spent, toll and other expenses after the trip. The existing job history retains CSV export.

Existing settings: 2013 Perodua Myvi SE 1.5 Automatic; smooth traffic 13 km/L; heavy traffic 8.5 km/L; uParcel commission 20%; 15 minutes handling overhead per extra stop; extra-stop payment allowance defaults to RM0.00 and remains manually editable.

All records remain in this browser/device localStorage. No delivery platform, GPS, Maps API, bank or vehicle telemetry connection is made. Google Maps route distance/time are planning estimates; tolls are manually entered; record actual odometer and expenses after each run.


Version 2.2 update:
- Saved stacking estimates can be tapped to reload their original details.
- Saving an actual result updates the selected estimate instead of creating a duplicate.
- Removed the in-app stop-address box; Google Maps opens directly.
- Job payout is now the first and primary field; sender/job description is optional.


Version 2.3 update:
- Single-job extra-stop payment allowance now defaults to RM0.00.
- The allowance remains editable; enter a value only when an actual helper payment or extra stop-related cost applies.
- Resetting the calculator returns this allowance to RM0.00.
- The 15-minute handling-time allowance per extra stop remains separate from payment.
