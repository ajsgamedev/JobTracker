# Job Search Log

A job-application tracker that runs entirely in your browser. It's one HTML file: no install, no account, no backend.

![The dashboard, showing what needs doing next and charts of your search so far (made-up data)](screenshots/hero.png)

## Use it

**[Open it in your browser](https://ajsgamedev.github.io/JobTracker/job_tracker.html)**, with nothing to install. It's the full app, not a demo: your entries are saved in your browser, just like the downloaded version.

Or download `job_tracker.html` and open it locally; it works fully offline. Either way, go to **Export → Your details** and add your name.

## Your data stays with you

Your applications are saved in your browser's local storage, on your own computer, and are never sent anywhere. The page makes no network requests, apart from loading its own icon from the same site, so it also works offline. That also means:

- **Back it up.** Use **Export → Export data (.json)** now and then; the app reminds you every 14 days. Clearing your browser data deletes your entries.
- **It doesn't sync.** A different browser or computer starts empty. Import your backup file there to carry your entries over.
- **Safari, iPhone and iPad:** Apple's browsers can delete a site's saved data after 7 days of browsing without a visit. Add the page to your Home Screen, or to the Dock on a Mac, and it keeps its data. The app shows a note explaining how.

## What it does

- Track each application from **To Apply** through **Applied** or **Speculative**, numbered interview rounds, and the outcome. **Talent Pool** and **On Hold** cover processes that are parked rather than dead, and **Role Cancelled** covers jobs the company scrapped, so they don't count as rejections or as you pulling out.
- An **Action Needed** panel for closing deadlines, overdue follow-ups, upcoming interviews, and applications that have gone quiet. **Not now** quiets an entry for a while without pretending you contacted anyone, and **Remind me…** lets you pick your own date, such as "they'll be hiring again in January". Speculative applications wait 90 days before nudging you at all.
- A **funnel** showing your response rate by application method and how far you get through interview rounds.
- A **flow diagram** (a Sankey chart) of where your applications went: no reply, rejected after the 2nd interview, offer, and so on. Hover over an end point to see which companies are in it. Save it as an image to share; the image doesn't include company names.
- **Archive** finished applications to keep your list short; they still count in your stats and report.
- **Add interviews to your calendar**: each upcoming step can be downloaded as a calendar event.
- **Pick your own app colour** under Export → Your details, or paste one in as `rgb(30, 58, 95)` or `#1E3A5F`.
- **Job application report:** a dated, printable list of your applications for any date range, grouped by month with the newest first, with summary numbers and charts. Useful as proof of job-search activity. You can also download the same range as a spreadsheet (.csv) that opens in Excel.

## Screenshots

All companies and people shown are made up.

**An application's details**, with its interview timeline:

<img src="screenshots/detail.png" alt="Detail view of one application: status, dates, salary, a timeline showing Applied, 1st interview done and 2nd interview scheduled, contact and notes" width="720">

**On a phone** (dark mode) and **the printable report**:

<p>
  <img src="screenshots/phone-dark.png" alt="The dashboard on a phone in dark mode" width="260">
  <img src="screenshots/report.png" alt="The printable job application report: summary numbers, applications per month, outcomes, and a table of applications grouped by month, newest first" width="440">
</p>

**The whole dashboard**, including the funnel and the flow diagram at the bottom:

<img src="screenshots/dashboard.png" alt="The full dashboard: action needed, charts, status counts, a funnel from applied through three interview rounds to offers, and a flow diagram showing where each application ended up" width="720">

## License

MIT, see [LICENSE](LICENSE).
