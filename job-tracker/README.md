# Job Search Tracker

Live site: https://brey1997.github.io/MY-PROJECTS/job-tracker/

A one-page dashboard of Brey Chihota's 2026 job applications, published with GitHub Pages.

- `index.html`: the dashboard (summary tiles, applications per month, searchable and sortable table).
- `data/applications.json`: the data. The page reads this file on load.

## Data format

```json
{
  "updated": "YYYY-MM-DD",
  "applications": [
    {"date": "YYYY-MM-DD", "company": "", "title": "", "jobId": "", "source": "",
     "status": "Applied | Interviewing | Offer | Rejected | Withdrawn | Ready to Apply",
     "count": 1, "note": "Latest update, e.g. Rejected 2026-12-05"}
  ]
}
```

## Updates

A daily scheduled task checks Gmail for application confirmations, rejections, interview invitations and assessment requests, then updates `data/applications.json` and pushes the change. Contact details and private notes are never published here; the full tracker lives in the private MABASA project.
