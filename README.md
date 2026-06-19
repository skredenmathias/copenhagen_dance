# Copenhagen Summer Dance Calendar

A single-page, mobile-friendly calendar of open-air social dancing, classes and festival nights across Copenhagen — bachata, salsa, the Sommerdans programmes in both parks, Gaga, contact improv and more. One place to see what's on, filter by dance or venue, and submit anything that's missing.

**Live site:** `https://<your-username>.github.io/<your-repo>/`

---

## What it is

- One self-contained file — `index.html`. No build step, no server, no database. The only external thing it loads is Google Fonts.
- Filter by **dance style** or **venue**, toggle **free-only**, and **hide** events you don't care about (your choices are saved in your own browser).
- A **Submit an event** button that emails new listings to the curator for review.

---

## Updating it

Everything lives in the `<script>` block inside `index.html`. **After any edit, commit the change on GitHub and the live site rebuilds within about a minute** — same URL, no resharing.

Quickest way to edit: open `index.html` in your repo → click the pencil ✏️ (top-right of the file) → make your change → **Commit changes**.

### Add a one-off event (a specific date)

Near the top of the script there's a section marked **`ADD YOUR OWN ONE-OFF EVENTS HERE`** with an `EXTRA` array. Copy the template, remove the leading `//`, and fill it in:

```js
{ date:"2026-08-15", start:"19:00", end:"23:00", dance:"Salsa", venue:"blox", free:true,
  type:"Summer salsa rooftop party", sub:"Live band, then DJ till late", org:"Some Organiser",
  source:"https://example.com" },
```

| Field | What it is |
|-------|------------|
| `date` | `YYYY-MM-DD` |
| `start` / `end` | 24-hour `"HH:MM"` |
| `dance` | Must match a style in `DANCES` (e.g. `"Salsa"`, `"Swing"`). To use a new one, add it first — see below. |
| `venue` | A venue key: `jwp`, `dans`, `blox`, `kult`, `fors`. Add new ones below. |
| `free` | `true`, `false`, or leave it out if unknown. |
| `type` | The bold headline line. |
| `sub` | The smaller detail line under it. |
| `org` | Organiser (small uppercase line). |
| `source` | The link the "info ↗" button opens. Optional but recommended. |

### Add a recurring weekly event

Find the `SERIES` array (a bit further down). One entry auto-creates a session for every matching weekday across a date range:

```js
{ dance:"Zouk", days:[3], start:"20:00", end:"23:00", venue:"blox", free:true,
  type:"Zouk social", sub:"Open level, all welcome",
  org:"Some Crew", source:"https://example.com",
  seasonStart:"2026-06-22", seasonEnd:"2026-08-30",
  note:"Wednesdays — confirm summer dates." },
```

- `days` — weekday numbers, where **Sunday = 0, Monday = 1 … Saturday = 6**. So `[2]` is Tuesdays, `[1,3]` is Mondays and Wednesdays.
- `seasonStart` / `seasonEnd` — the range it runs.
- `note` — optional italic caption (handy for "confirm dates" caveats).

### Add a new venue

Add a key to the `VENUES` object, then add that same key to `VENUE_ORDER`:

```js
const VENUES = {
  ...
  vega: { name:"VEGA", area:"Vesterbro" },
};
const VENUE_ORDER = ["jwp","dans","blox","kult","fors","vega"];
```

### Add a new dance style

Add a name + any hex colour to `DANCES`, then add the name to `DANCE_ORDER` (which sets the order of the filter chips):

```js
const DANCES = {
  ...
  "Zouk": { color:"#ff7ab8" },
};
const DANCE_ORDER = [ ...,  "Zouk", ... ];
```

### Remove or edit something

Delete its line/object, or just change the values in place. For a recurring series, edit its `SERIES` entry or shorten its season.

### Change where submissions go

Near the top of the script: `const CURATOR_EMAIL = "...";` — set it to whichever inbox should receive submitted events and feedback.

### Keep the "updated" date current

When you change listings, edit the **Updated June 2026** line in the footer (in the HTML, near the bottom) so people can see at a glance that the calendar is being maintained.

---

## Add to calendar & subscribe

Every event card has a **+ calendar** button that downloads a single `.ics` file — opening it adds that one event to Apple Calendar, Google Calendar, Outlook, and so on.

The **📅 Add to calendar** button at the top exports whatever is currently shown. So if you've filtered to, say, salsa only, you get just the salsa nights — handy for sharing a focused set.

### Offering a live subscription link (optional)

You can give people a single link they subscribe to once, so the whole calendar lands in their phone and updates whenever you push changes:

1. In the app, click **Reset view**, switch to **All summer**, then **📅 Add to calendar**. You'll get `copenhagen-dance.ics` containing everything.
2. Rename it to `calendar.ics` and upload it to the repo (same way you uploaded `index.html`).
3. Share `https://<your-username>.github.io/<your-repo>/calendar.ics`. People add it through "Subscribe to calendar" / "From URL" in their calendar app.
4. When events change, repeat steps 1–2. Subscribers' calendars refresh on their own (usually once a day).

## How submissions work

The **Submit an event** form composes a pre-filled email to `CURATOR_EMAIL`. You read what comes in and add it using the steps above. There's deliberately no automatic database — that keeps it free, simple, and trustworthy. (A future version could read approved events from an Airtable or Google Sheet so they appear without editing code.)

The **Suggest a change** link in the footer works the same way — it emails feedback (wrong listings, requests, ideas about the app) to the same address.

---

## Sources

- **Bachata** — CPH Bachata Social Calendar (public Google Calendar)
- **Sommerdans** (Fælledparken & Frederiksberg) — sommerdans.dk
- **Outdoor salsa** — Salsa Libre
- **Gaga** — gagapeople.com / Forsøgsstationen
- **Contact improv** — CI CPH
- **Tango milonga** — M2tango (and tango.dk for the wider milonga calendar)

---

## Notes

- The listings are a **summer-2026 snapshot**. Most events are outdoors and are **cancelled in rain** — every listing links back to the organiser so people can confirm.
- Built to be shared freely: no tracking, no ads, no backend.
