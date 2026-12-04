# VIA-OLS

VIA RWY 18/36 obstacle height check. Pin any point, enter the height of an erection, and the tool reports whether it infringes, which surface governs, and the maximum permissible height. It covers two schemes, selectable separately or side by side:

- **Current OLS**: ICAO Annex 14 Vol I, 9th edition (until 20 Nov 2030). Code 4F, precision approach CAT I. Table 4-1 / 4-2.
- **New OFS + OES**: ICAO Annex 14 Amendment 18 (from 21 Nov 2030). ADG V. Tables 4-2 to 4-15.

All surfaces are calculated from the ICAO dimensions in `index.html` (objects `RW`, `CUR`, `NEW`). The tool's "How it's checked" panel lists every value used, the verdict rules and the assumptions. Runway geometry comes from `VIA_RWY18-36_OLS_1.kmz` (approximate public coordinates), so this is a screening tool, not a formal aeronautical study.
