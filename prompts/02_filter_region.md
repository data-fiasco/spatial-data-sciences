# Step 2: Filtering to a Specific City

## Prompt
> There is an attribute named `'addr_city'`. I want the map only for Pune.

## Goal
Add conditional attribute filtering to narrow the plotted features down to records where `addr_city` matches `'Pune'`, reducing visual clutter and automatically centering or fitting the map view to the filtered extent.

## What to Verify
* Inspect the attribute table spelling and capitalization (`'Pune'` vs. `'pune'` or trailing spaces).
* Confirm the map viewport centers or zooms cleanly around the filtered Pune points (e.g., using `fit_bounds`).
* Check the feature count printed or plotted to ensure no valid records were accidentally dropped.
