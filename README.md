# Early Leaders Atl

Single-page website for Early Leaders Atl, a nonprofit empowering kids through books,
workshops, and mentoring.

## Stack

React + TypeScript + Vite.

## Development

```bash
npm install
npm run dev      # start dev server
npm run build     # type-check + production build
npm run preview   # preview the production build
```

## Structure

- `src/components/` — one component per page section (Header, Hero, Shop, Programs,
  ProgramVideoSection, Events, Mascots, Board, DonateCta, Footer) plus the Lightbox /
  Get Involved / RSVP modals.
- `src/data/` — bundled sample book/event/program-video data, used as a fallback if
  the Google Sheet is unreachable (and as the data source in local dev, since
  `/api/*` doesn't run under plain `npm run dev`).
- `public/images/` — logo, mascots, and site chrome. Book cover images are hosted
  externally and referenced by URL in the sheet (see below).
- `public/videos/` — self-hosted site video(s), e.g. `thats-life-pitch.mp4` shown in
  the Program Video section, plus its auto-generated poster thumbnail
  (`thats-life-pitch.jpg`). Swapping to a different video file means replacing these
  directly (committed to the repo) — unlike books/events, the video binary itself
  isn't something a sheet cell can hold.
- `api/` — Vercel serverless functions: `get-involved.ts` / `rsvp.ts` (email forms via
  Resend), `books.ts` / `events.ts` / `program-video.ts` (read the Google Sheet
  catalog).

## Book & event catalog (Google Sheets)

Books and events are maintained in a single Google Sheet with two tabs, fetched at
runtime by `/api/books` and `/api/events` — no code changes or deploys needed to add
or edit one.

**Setup:**
1. Share the sheet as "Anyone with the link" → Viewer.
2. Set `GOOGLE_SHEET_ID` in Vercel (the long ID in the sheet's URL).
3. Set `GOOGLE_SHEET_BOOKS_GID` and `GOOGLE_SHEET_EVENTS_GID` to each tab's `gid`
   (visible in the URL, e.g. `...#gid=123456789`, when that tab is selected).

**Books tab columns:**

| Title | Cover Image URL | Description |
|---|---|---|
| The Champions Coloring Book | https://... | A joyful coloring book celebrating young leaders. |

`Description` is optional — leave it blank and the book's lightbox (opened by
clicking its cover) just shows the image and title with no paragraph. When
present, it's shown alongside the cover in that lightbox, so keep it to 1–2
short sentences; it isn't shown anywhere else on the page.

**Events tab columns:**

| Title | Date | Blurb | When | Capacity | Registered | Flyer URL | Registration URL |
|---|---|---|---|---|---|---|---|
| Book Fair Kickoff | 2026-09-14 | Community book fair with free titles for every child. | Sat · 10am–2pm · Atlanta, GA | 40 | 28 | https://... | https://... |

Column headers are matched case-insensitively and ignoring spaces, so exact
capitalization doesn't matter. `Date` accepts anything `new Date()` can parse (ISO
`2026-09-14` or `9/14/2026` both work); the site derives the day/month badge from it.
Row order in the sheet is the display order (among events not yet filtered out —
see below).

`Flyer URL` and `Registration URL` are both optional — leave either blank and its
link just doesn't show. When filled in, they render as small "Flyer" / "Register"
links on the event card (opening in a new tab), independent of the built-in RSVP
button — useful for an event that collects RSVPs through an external form instead
of (or alongside) the site's own RSVP flow.

**Past events are hidden automatically** — once an event's `Date` is before today
(compared by calendar date, not exact time, so an event still shows through the end
of its own day), it stops appearing in the Upcoming Events section and can't be
RSVP'd to, without needing to delete the row. You can leave old rows in the sheet as
a historical record, or delete them — either is fine, since old rows are just never
shown. An event with a `Date` that fails to parse is shown regardless (fails safe,
rather than silently hiding an event over a sheet typo).

## Program video section

The "Program Video" section (between Programs and Events) can show one or more
videos, each with its own heading/description, read from a third tab in the same
sheet — one row per video — fetched at runtime by `/api/program-video`. Add
`GOOGLE_SHEET_PROGRAM_VIDEO_GID` in Vercel pointing at that tab's `gid`. If it's
unset, or the sheet is unreachable, the site falls back to the single bundled video
in `src/data/programVideo.ts`.

**Program Video tab columns:**

| Heading | Description | Video Filename | Show Donate Button | Show Shop Button | Show Newsletter Button |
|---|---|---|---|---|---|
| See Our Programs in Action | Watch how Early Leaders Atl brings books, mentoring, and hands-on learning directly to kids and families. | thats-life-pitch.mp4 | TRUE | TRUE | TRUE |
| Behind the Scenes at a Book Fair | | book-fair-recap.mp4 | | | |

Add one row per video — `Heading` and `Video Filename` are required for a row to show
up; `Description` is optional. **`Video Filename` must exactly match the filename
actually committed in `public/videos/`** (case and extension included) — it's matched
literally, not case-insensitively like the other sheet tabs, so a mismatch (e.g. a
typo, or the Drive file's original name instead of what was actually committed)
results in a 404 for both the video and its thumbnail once the sheet's row loads and
replaces the working fallback. The three "Show" columns only matter on the **first**
row: there's a single shared row of Donate/Shop/Newsletter buttons below all the
videos (not one per video), so only the first row's values are read — leave them
blank on later rows. They accept `TRUE`/`FALSE` (or `yes`/`no`) and default to shown
if left blank. The buttons always link to the same destinations as the matching
buttons elsewhere on the site (Donate opens the Square donation link, Shop scrolls to
the book shop, Newsletter scrolls to the email signup).

**The video files themselves aren't managed from the sheet.** A spreadsheet cell can
hold a filename as text, but not a video's binary data, so adding or swapping a video
means sending the file to be committed as `public/videos/<filename>` matching
whatever you put in that row's `Video Filename` column, then redeploying — there's no
self-service upload flow for the file itself.

**Thumbnails** are shown before a video is played (the `poster` attribute) and are
auto-generated by extracting a frame from the video file — `thats-life-pitch.mp4` gets
`thats-life-pitch.jpg`, same name, `.jpg` extension, same `public/videos/` folder.
This happens as part of adding/swapping the video file, so there's nothing to fill in
in the sheet for it; if a particular auto-picked frame doesn't look great, say so and
a different frame (or a custom image) can be used instead.

## Form emails (Resend)

The Get Involved and RSVP forms POST to `/api/get-involved` and `/api/rsvp`, which
send a **confirmation email to the visitor** (not a notification to the org) via
Resend — "Thanks for Your Interest" / "You're Confirmed for {event}". `replyTo` is
set to `CONTACT_EMAIL` (`info@earlyleadersatl.org`, in `api/_lib/resend.ts`), so a
visitor replying to their confirmation lands in the org's inbox.

Admins don't get an email at all — the sheet logging (see "Form submission sheet
logging" below) is the record of who submitted what. Check the `RSVPs` and
`Get Involved` tabs for new entries rather than watching an inbox.

- Set `RESEND_API_KEY` in Vercel Project Settings → Environment Variables (see
  `.env.example`). Never commit the real key.
- These endpoints only run on Vercel — `npm run dev` (plain Vite) can't serve
  `/api/*`, so submissions will show the error state locally. Use `vercel dev` to
  test them locally, or test on a deployed preview.
- Sending from a verified domain (`FROM_EMAIL` in `api/_lib/resend.ts` is
  `info@earlyleadersatl.org`), so confirmations deliver to any visitor's address —
  this was a hard requirement once the recipient became the visitor rather than the
  org's own fixed address, since Resend's sandbox sender (`onboarding@resend.dev`)
  only delivers to the email the Resend account itself is registered under.

## Form submission sheet logging (Apps Script)

Both forms write to the sheet in addition to sending an email, via the same Apps
Script project used for the Cover Images sync (Extensions → Apps Script on the
sheet) — so you have a durable record of every submission even if the notification
email fails to send (e.g. before a domain is verified in Resend):

- **RSVP** increments that event's `Registered` count in the Events tab (rejecting
  the RSVP if it would exceed `Capacity` — see below), and appends a row to an
  `RSVPs` log tab (timestamp, event, name, email, guests).
- **Get Involved** appends a row to a `Get Involved` log tab (timestamp, name, email,
  interest, message).
- **Newsletter signup** appends a row to a `Newsletter` log tab (timestamp, email) —
  a backup record alongside the Resend Segment, which is the actual mailing list.

All log tabs are created automatically the first time they're needed — no need to
add them manually.

**Setup:**
1. Add this to the Apps Script project's `Code.gs`, alongside the existing
   `syncCoverImages` code (replace any previous `doPost`/`jsonResponse`/`getOrCreateSheet`
   if you added an earlier version):

   ```javascript
   function doPost(e) {
     try {
       const payload = JSON.parse(e.postData.contents);
       const expectedSecret = PropertiesService.getScriptProperties().getProperty("RSVP_SECRET");

       if (!expectedSecret || payload.secret !== expectedSecret) {
         return jsonResponse({ ok: false, error: "Unauthorized" });
       }

       const type = String(payload.type || "rsvp");
       if (type === "get-involved") {
         return handleGetInvolved(payload);
       }
       if (type === "newsletter") {
         return handleNewsletter(payload);
       }
       return handleRsvp(payload);
     } catch (err) {
       return jsonResponse({ ok: false, error: String(err) });
     }
   }

   function handleRsvp(payload) {
     const eventTitle = String(payload.eventTitle || "").trim();
     const guests = Math.max(1, parseInt(payload.guests, 10) || 1);
     const name = String(payload.name || "").trim();
     const email = String(payload.email || "").trim();

     if (!eventTitle) {
       return jsonResponse({ ok: false, error: "Missing eventTitle" });
     }

     const ss = SpreadsheetApp.getActiveSpreadsheet();
     const eventsSheet = ss.getSheetByName("Events");
     const numRows = eventsSheet.getLastRow();
     const headers = eventsSheet.getRange(1, 1, 1, eventsSheet.getLastColumn()).getValues()[0];

     const titleCol = headers.indexOf("Title") + 1;
     const registeredCol = headers.indexOf("Registered") + 1;
     const capacityCol = headers.indexOf("Capacity") + 1;

     if (!titleCol || !registeredCol || !capacityCol) {
       return jsonResponse({ ok: false, error: "Missing Title, Capacity, or Registered column" });
     }

     let updated = null;
     for (let row = 2; row <= numRows; row++) {
       const rowTitle = String(eventsSheet.getRange(row, titleCol).getValue() || "").trim();
       if (rowTitle === eventTitle) {
         const current = Number(eventsSheet.getRange(row, registeredCol).getValue()) || 0;
         const capacity = Number(eventsSheet.getRange(row, capacityCol).getValue()) || 0;

         if (current + guests > capacity) {
           return jsonResponse({ ok: false, error: "Full" });
         }

         updated = current + guests;
         eventsSheet.getRange(row, registeredCol).setValue(updated);
         break;
       }
     }

     if (updated === null) {
       return jsonResponse({ ok: false, error: "Event not found" });
     }

     const logSheet = getOrCreateSheet(ss, "RSVPs", ["Timestamp", "Event", "Name", "Email", "Guests"]);
     logSheet.appendRow([new Date(), eventTitle, name, email, guests]);

     return jsonResponse({ ok: true, registered: updated });
   }

   function handleGetInvolved(payload) {
     const name = String(payload.name || "").trim();
     const email = String(payload.email || "").trim();
     const interest = String(payload.interest || "").trim();
     const message = String(payload.message || "").trim();

     const ss = SpreadsheetApp.getActiveSpreadsheet();
     const logSheet = getOrCreateSheet(ss, "Get Involved", ["Timestamp", "Name", "Email", "Interest", "Message"]);
     logSheet.appendRow([new Date(), name, email, interest, message]);

     return jsonResponse({ ok: true });
   }

   function handleNewsletter(payload) {
     const email = String(payload.email || "").trim();

     if (!email) {
       return jsonResponse({ ok: false, error: "Missing email" });
     }

     const ss = SpreadsheetApp.getActiveSpreadsheet();
     const logSheet = getOrCreateSheet(ss, "Newsletter", ["Timestamp", "Email"]);
     logSheet.appendRow([new Date(), email]);

     return jsonResponse({ ok: true });
   }

   function getOrCreateSheet(spreadsheet, name, headerRow) {
     let sheet = spreadsheet.getSheetByName(name);
     if (!sheet) {
       sheet = spreadsheet.insertSheet(name);
       sheet.appendRow(headerRow);
     }
     return sheet;
   }

   function jsonResponse(obj) {
     return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(ContentService.MimeType.JSON);
   }
   ```

2. In the Apps Script editor, click the gear icon (**Project Settings**) in the left
   sidebar → **Script Properties** → **Add script property** → key `RSVP_SECRET`,
   value: a long random string (ask Claude to generate one, or run
   `openssl rand -hex 32` yourself). Save. Skip this if already set up from an earlier
   version — it's unchanged and now guards all three form types.
3. **If you don't have a Web app deployment yet:** click **Deploy → New deployment** →
   gear icon next to "Select type" → **Web app**. Configuration: Execute as **Me**,
   Who has access **Anyone**. Click **Deploy**, then copy the URL (ends in `/exec`).
   **If you already deployed an earlier version:** editing `Code.gs` alone doesn't
   update the live endpoint — go to **Deploy → Manage deployments**, click the pencil
   (edit) icon on the existing deployment, change **Version** to **New version**, and
   click **Deploy**. This keeps the same `/exec` URL, so you don't need to touch
   Vercel again.
4. In Vercel, set `GOOGLE_APPS_SCRIPT_RSVP_URL` to that URL, and `SHEET_RSVP_SECRET`
   to the *same* random value used for `RSVP_SECRET` in step 2 — these must match
   exactly, or every request will be rejected as unauthorized. Skip if already set;
   these two vars now serve `/api/rsvp`, `/api/get-involved`, and `/api/subscribe`
   despite the "RSVP" naming.

If either env var is missing, all three endpoints silently skip the sheet update
(the confirmation email / subscribe call still goes through normally) rather than
failing the visitor's submission — check the Vercel function logs for
`"Failed to record RSVP in sheet"` / `"Failed to record Get Involved submission in
sheet"` / `"Failed to record newsletter signup in sheet"` if rows aren't appearing
as expected.

## Email list signup (Resend Segments)

The "Join Our Email List" section (`Newsletter.tsx`, between the Donate CTA and the
footer) POSTs to `/api/subscribe`, which adds the email as a contact to a Resend
Segment — Resend's current name for what used to be called "Audiences"
(`resend.contacts.create({ email, segments: [{ id }] })`; the SDK's older
`audienceId`-based API is deprecated). This is the actual mailing list — send
newsletters to it from the Resend dashboard whenever you want. The sheet's
`Newsletter` tab (above) is just a backup record, not the list itself.

**Setup:**
1. In the Resend dashboard, create a Segment (Audiences/Segments section) and copy
   its ID.
2. Set `RESEND_SEGMENT_ID` in Vercel to that ID.

No Apps Script redeploy needed beyond the one already covered above (`doPost`
already dispatches `type: "newsletter"` once you've added `handleNewsletter`).

## External checkout/donate links

"Buy Now" links to the real Square Online Store (`https://earlyleadersatl.square.site/`,
supports a real multi-item cart), and "Donate Now" links to a Square Payment Link.
Both open in a new tab — true in-page embedding (iframe) isn't possible since Square
blocks it on checkout/payment pages by design (clickjacking protection).

Clicking either also shows a `RedirectNoticeModal.tsx` ("Thanks for Your Support!" /
"Thanks for Shopping With Us!"). It's not a pre-navigation transition — a new tab
steals focus the instant it opens, so anything shown in the origin tab at that exact
moment is never actually seen. Instead the notice persists (no auto-dismiss) until
the visitor clicks "Got it" or clicks outside it, so it's naturally still there
whenever they return to this tab, whether by closing the new tab or switching back.

Book cover clicks still just open the lightbox preview — they aren't purchase links.

## RSVP capacity enforcement

Once `Registered` reaches `Capacity`, the RSVP button on that event is replaced with
a disabled "Full" pill — no modal opens. This is enforced server-side too, not just
in the UI: the Apps Script's `handleRsvp` rejects any RSVP that would push
`Registered` over `Capacity` (returning `{ ok: false, error: "Full" }`), and
`/api/rsvp` treats that as a hard failure — it returns `409` and skips sending the
confirmation email entirely, rather than best-effort-logging it like other sheet
write failures. The frontend surfaces the exact message ("This event is now full.")
in the RSVP modal.
