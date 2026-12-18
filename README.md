# Nelva post-op patient landing pages

Patient-facing pages that a text message links to after each Nelva Post-Op (Virtual Coach) email. The copy matches the emails word for word.

**Preview:** https://llambrano.github.io/nelva-postop-landing-pages/

## Pages

| Day | Procedure | File | Videos |
|---|---|---|---|
| Day 0 | Extraction / wisdom teeth | `day0-extraction.html` | Care of Mouth |
| Day 0 | Dental implant (incl. Teeth in a Day) | `day0-implant.html` | Care of Mouth + Dental Implants |
| Day 0 | Jaw surgery | `day0-jaw.html` | Care of Mouth + Jaw Surgery |
| Day 0 | Sinus involvement | `day0-sinus.html` | Care of Mouth + Sinus Precautions |
| Day 3 | All procedures | `day3.html` | Care of Mouth |
| Day 7 | All procedures | `day7.html` | Irrigation Instruction |
| Day 10 | All procedures | `day10.html` | none (Leave a review button) |

Day 14 (payment options) stays email only: no text, no page.

Only Day 0 changes by procedure. A patient only sees the video for their own procedure (no more three procedure videos for everyone).

## Day tabs

Every page has tabs for Day 0, 3, 7 and 10.

- The page being viewed is highlighted.
- Past days and today are links, so a Day 7 patient can go back to Day 0 and rewatch the video.
- Future days are locked (lock icon, not clickable) and show the date they open.
- The tabs reflect the patient's **current** day on every page, not the day of the page. Production: compute it from the surgery date.
- The Day 0 tab goes to the patient's own procedure version of Day 0.

Preview only: add `?today=7` to any page address to see it as a Day 7 patient. Without it, the page assumes today is the day it shows.

## Text messages

| Day | Sent with | Text |
|---|---|---|
| Day 0 | Sent at discharge, with the Day 0 email | Juniper Hill Oral Surgery: Hi Adam, it was a pleasure to take care of you today. Your recovery videos and reminders for today are here: juniperhill.hirenelva.com/r/7KQ2 Questions? Call Nelva at (XXX) XXX-XXXX. Medical emergency? Call 911. Reply STOP to opt out. |
| Day 3 | With the Day 3 email | Juniper Hill Oral Surgery: Hi Adam, today and tomorrow are the peak of swelling and discomfort. Your tips for today and a short video: juniperhill.hirenelva.com/r/7KQ2 Reply STOP to opt out. |
| Day 7 | With the 1 week email | Juniper Hill Oral Surgery: Hi Adam, you made it to 1 week! If you received an irrigation syringe, start using it today. Steps and video: juniperhill.hirenelva.com/r/7KQ2 Reply STOP to opt out. |
| Day 10 | With the Day 10 email | Juniper Hill Oral Surgery: Hi Adam, we care very much about the experience you had. Could you take a minute to leave us a review? juniperhill.hirenelva.com/r/7KQ2 Reply STOP to opt out. |

`juniperhill.hirenelva.com/r/7KQ2` is a placeholder. Each patient gets a unique, unguessable link on the practice's Nelva subdomain.

Every text ends with "Reply STOP to opt out", as US texting rules require. Nelva must honor STOP replies.

## Notes for production

- **Videos:** the players are stand-ins showing the real thumbnails (`assets/thumbs`). In production they play the Cloudflare Stream videos, with captions.
- **Patient name:** pages greet the patient by first name only. Links must be unique per patient and not guessable.
- **Medication schedule:** Day 0 shows the Exparel schedule from the current recovery guide PDF. Patients on a different regimen need their own schedule.
- **Practice details:** logo, phone, address, email and the Nelva phone number are placeholders, filled per practice.
- **Layout:** one column, full width on phones, max 720px on larger screens.
- **Day 0 guide:** shown on the page as tap-to-open topics (medication schedule open first), plus a download of the PDF (`pdfs/`).
- **Day 10 review link:** points to the practice's 5 Star Nelva review page.
