# ICAC Meets

The Meets page shown on [icacswim.com](https://www.icacswim.com/page/meets). It reads the **ICAC Meets** Google Sheet each time someone opens it, so there is nothing to rebuild. Edit the sheet, not this code.

- **Sign up by**: shows the deadline and a Sign up button through that date, then hides both.
- **Results link**: moves the meet to the Results tab. A meet also moves there the day after it ends.
- **Logo**: add a club to the sheet's Logos tab first.
- Results show the current season (from September 1). Older results link to icacswim.com.

Links straight to a view: `#teal-black`, `#age-group`, `#seniors`, `#results`, `#results-teal-black`, and so on.

On icacswim.com the page sits in a frame, which can't grow by itself. The Meets page has both tabs and shows the latest results, with a link to all of them on the Meet Results page. That page uses this address with `#results` at the end and has a frame tall enough for the full season. If a list ever outgrows its frame, a "See all" link appears; raise the frame height in that page's stylesheet.

The sheet must stay shared as "Anyone with the link: Viewer".
