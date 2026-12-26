# ICAC Meets

The Meets page shown on [icacswim.com](https://www.icacswim.com/page/meets). It reads the **ICAC Meets** Google Sheet each time someone opens it, so there is nothing to rebuild. Edit the sheet, not this code.

- **Sign up by**: shows the deadline and a Sign up button through that date, then hides both.
- **Results link**: filled in from SI after the meet, or paste one. It moves the meet to the Results tab. A meet also moves there the day after it ends.
- **Logo**: add a club to the sheet's Logos tab first.
- **Type, Course, Travel**: labels on upcoming meets. The sync guesses Type for new meets from the name and fills in Course for April to August. Travel is always set by hand. What each Type means is in `TYPES` in index.html and shows at the bottom of the page.
- **New meets**: the "ICAC Meets sync" Apps Script checks every hour. From [San Diego-Imperial's meet schedule](https://www.gomotionapp.com/team/sandiegoimperial/page/home) it adds new meets and fills in dates, location, meet info and logo, then the results PDF once the meet is over. When SI runs a meet at two sites, ICAC's is the one whose team list includes ICAC; until SI lists teams, both sites are shown. From ICAC's SE Motion calendar it fills in Sign up by and Sign up link once a coach posts the meet.
- **Automatic cells** carry a "From SI" or "From SE Motion" note and follow later changes. Type over one and it is left alone. Rows are never deleted.
- **Seasons** run September 1 to August 31 and come from each meet's start date. The results page has a button for each season back to 2023-24, and a new one appears by itself every September 1.
- **Past Seasons tab**: meets from 2023-24 through 2025-26, with the same columns as the Meets tab where they apply. Finished seasons can stay on the Meets tab or be moved there; the page reads both.
- **More than one results file**: put a label before each extra link in the same cell, such as `Friday https://... Saturday https://...`.

Links straight to a view: `#teal-black`, `#age-group`, `#seniors`, `#results`, `#results-teal-black`, `#results-2025-26`, `#results-2025-26-seniors`, and so on.

On icacswim.com the page sits in a frame, which can't grow by itself. The Meets page has both tabs and shows as many meets as fit, with links to two taller pages that list them all: Meet Results (this address with `#results` at the end) and all upcoming meets (`#all`). If a list ever outgrows its frame, a "See all" link appears; raise the frame height in that page's stylesheet.

The sheet must stay shared as "Anyone with the link: Viewer".
