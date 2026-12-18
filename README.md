# Legacy Jam — Website

A simple, accessible, single-page website for **Legacy Jam**. The October 2026 event has
concluded; the site is currently a **2027 "Save the Date" placeholder** (September 24–26,
2027, Toronto, Battle Day Saturday Sept 25 at 918 Bathurst St) — see "2026 → 2027
transition" below. No build step — just `index.html` + `style.css` + `assets/`, plus
standalone pages `volunteer.html`, `generations-partner.html` and `past-events.html`.
The only JavaScript is a ~10-line progressive enhancement that shows/hides the
back-to-top button; the button's `href="#top"` link works with plain CSS scrolling
even if it never runs.

## 2026 → 2027 transition

Every nav tab/section from the 2026 site is still live; only the 2026-specific
details inside each were swapped for "coming soon" copy pointing to
`@legacy.jam` on Instagram (tickets, battle registration, schedule, Travel's
confirmed Generations Partner logos). The Partners & Funders logo rows were
restored shortly after, labeled "Our 2026 partners — the 2027 lineup is
still being confirmed." **Nothing was deleted** — the full original 2026
copy (prices, schedule, prizes) is preserved in `index.html` as HTML
comments marked
`<!-- ARCHIVED 2026: ... -->`, in place inside each section, ready to restore
or adapt as a template once 2027 (or a future year's) details are confirmed.
A new `past-events.html` page summarizes the 2026 event (stats, artists,
links) and is linked from the nav and footer as "Past Events". See
`CONTENT.md` section 0 for the full rundown.

**Design:** gold-on-navy palette pulled from the Legacy Jam logo set (deep navy `#0c111c`,
cream `#f4e9cf`, gold `#e4c73d`, maroon `#64251e`), with a script typeface (Yellowtail) echoing
the brand wordmark, gold-gradient headings, subtle film grain, hairline gold rules echoing the
"— JAM —" mark, and a timeline-styled schedule. All decorative; content order and reading
clarity come first, and `prefers-reduced-motion` disables the entrance animation.

## How to publish

Easiest option — GitHub Pages:

1. Merge this branch to `main`.
2. Repo **Settings → Pages → Source: Deploy from a branch → `main` / root**.
3. The site goes live at `https://<username>.github.io/legacyjam/`.

Or drag the folder into Netlify / Vercel, or upload to any web host.

## ✅ Replace-before-launch checklist

These placeholders are marked with `TODO` comments in `index.html`:

| Placeholder | Where | Replace with |
|---|---|---|
| ~~`https://www.eventbrite.ca/e/legacy-jam-2026`~~ | every "Get Tickets" button | ✅ done — links to `https://legacyjam2026.eventbrite.ca` |
| ~~`https://www.eventbrite.ca/e/REPLACE-ME-WORKSHOPS`~~ | "Register & Get Tickets" button (covers both panels and workshops), `#tickets` section | ✅ done — links to `https://legacyworkshopsandpanel.eventbrite.ca` |
| ~~`https://forms.gle/REPLACE-ME`~~ | "Register to Battle" buttons | ✅ done — links to `https://breakkonnect.com/event/4898` |
| ~~`https://forms.gle/REPLACE-ME-PARTNER`~~ | "Become a Generations Partner" button | ✅ done — links to `generations-partner.html` |
| ~~`https://www.instagram.com/legacyjam`~~ | hero, artists, schedule, footer | ✅ done — confirmed handle `@legacy.jam` |
| `info@legacyjam.com` | travel, footer, volunteer button | confirmed email address |
| ~~`assets/legacy-jam-logo.svg`~~ | header, hero, footer | ✅ done — official logo (vector, transparent background) |
| Crew bio + milestones | `#about` section | ✅ done — real bios/milestones from confirmed source copy |
| Artist Instagram handles | `#artists` section | verify every handle — several are best guesses (djbbad, djtimber, switchb, deadlymike, bgirltiff, bboymadtrack, bboystripes, mgbility, boobjester) |
| ~~Legacy Party venue address~~ | `#schedule` section (Sat, Oct 24 card) | ✅ done — Lovers and Friends Bar, 10 PM, 19+, no cover, DJs B Bad & Switch B |

### Logos

All partner and funder logos are real files in `assets/logos/` — nothing left to swap.
To add a new partner: drop the logo file in `assets/logos/` and add an `<li>` to the
matching `logo-row` list in `index.html`.

**Keep images optimized:** every asset in `assets/` is sized and compressed to roughly
2x its largest on-page display size (e.g. `.logo-row` logos ≈300×104px, `.avatar`
photos ≈200×200px, `.instructor-duo` cutouts ≈260px tall) and re-saved with
lossless/high-quality compression — this cut the folder from ~5 MB to ~1.4 MB with no
visible quality loss. When adding a new image, resize it to roughly 2x its CSS display
size before committing rather than dropping in a full-resolution export.

### Volunteer, Media Pass & Generations Partner applications

"Apply to volunteer for Legacy Jam" and "Become a Generations Partner" are
built-in application forms (`volunteer.html`, `generations-partner.html`)
that submit via [FormSubmit](https://formsubmit.co/) to info@legacyjam.com,
no backend required. "Request a Media Pass" is a plain `mailto:` link.

**Important — activate FormSubmit before launch:** the very first submission
to `formsubmit.co/info@legacyjam.com` triggers a one-time confirmation email
that must be clicked before FormSubmit will deliver any submissions. Until
that's confirmed, submissions are silently accepted but never arrive — send
a test submission through each form and confirm the activation email lands
(check spam) before relying on these forms for real applications.

## 📋 Internal production notes (keep off the public site)

- [ ] Check if **Mad Track** is still available Oct 24
- [x] Look into Exchanges opponents — resolved as 2 Legacy Exchange battles: Riko vs Konatsu, East vs West Coast Youth Battle
- [ ] Confirm airport shuttle logistics for Generations Partners (now the only guests offered a pre-booked shuttle) + who monitors the info@legacyjam.com inbox
- [ ] Confirm Eventbrite ticket tiers match: $20 competitors / $25 audience / $5 kids under 10 / $20 each workshop (or $30 for 2) — Full Festival Pass tier removed from the site
- [x] Get Lazylegz's (Luca Patuelli) cutout photo from the client to add next to Phil Wizard's in the Panelists row
- [ ] **Activate FormSubmit for info@legacyjam.com** — click the one-time confirmation link (see note above) or submissions will keep going nowhere
- [x] Set up the Generations Partner sign-up form (school registration, promo code, VIP meet & greet) — later replaced with a mailto: link, see note above

## Confirmed details baked into the site

- **Oct 23 (Fri)** — Welcome Jam, Collective, 389 Spadina Ave, Toronto, 4–10 PM,
  free / no registration required (just show up), family & youth friendly —
  Welcome Jam (cyphers, music & good vibes) and Graffiti Workshops (open &
  youth sessions); kids under 14 must be accompanied by a guardian
- **Oct 24 (Sat)** — Battle Day, 918 Bathurst St, Toronto (not wheelchair accessible),
  12–7:30 PM; Legacy Party after at Lovers and Friends Bar, 10 PM, 19+, no cover,
  DJs B Bad & Switch B (replaces the earlier unconfirmed DJ Mensa × Cypher Playground slot).
  Battle registration closes at 12:45 PM sharp — no late registration; called out
  in bold `.urgent-notice` boxes in the Battles section and Schedule section,
  plus an inline hint on the "12:00 PM Arrive · register" schedule line.
- **Oct 25 (Sun)** — Workshops & Panels, Unity Studio, 1560 Yonge St Suite 204, Toronto (wheelchair accessible) — cyphers, 2 panel discussions ("Each One Teach One: Mentors, Parents & the Legacy We Leave" with Lazylegz; "Building Breaking Careers: Skills, Mindsets & Pathways" with Phil Wizard, additional panelists TBA), 2 workshops: Workshop 1 "Creativity" taught by Ronnie (Full Force, SuperCr3w, 7 Commandoz, SuperWockeez, District Arts), Workshop 2 "From Foundation to Style" taught by Puzzles (Supernaturalz, Nooma Space Academy)
- **Battles** — Generations (2v2 teacher×student, 10-yr age gap), Youth Cypher (Under 19), Pro Cypher (19+); Legacy Exchanges (Canada vs. international) is a showcase, not a competitive battle — lives in "The Festival" copy
- **Prizes** — Pro Cypher winner: flight to Outbreak Europe 2027. Youth Cypher winner: Youth is the Future Camp + flight to Outbreak Europe 2027. Generations Battle: $2,500 cash purse.
- **2026 winners** — Generations Battle: Stray Curt & Gryffin. Pro Cypher Battle: Mas. Youth Cypher Battle: Amp.
- **Judges** — Ronnie (Full Force), MGability, Mezu, Puzzles, Momo, Toby
- **MCs** — Boobjester, Switch B, Benzo
- **Panel Moderator** — Piecez
- **Legacy Exchange showcases that actually ran** — Riko vs Konatsu, East vs West Coast Youth Battle (an earlier draft had planned Madtrack vs Stripes and TIFF vs Logistx; those did not happen, and Logistx did not judge)
- **DJs** — Timber, B Bad; B Bad & Switch B for the Legacy Party
- **Funders** — Toronto Arts Council
- **Food Sponsor** — Nando's
- **Sponsor** — Red Bull, Inclusive Dance Fest
- **Academic partner** — Sheridan College
- **Program partners** — Unity Charity, Balancing Act, Collective, No Excuses No Limits Movement, WNTR MSSV, Outbreak Europe / The Legits
- **Generations Partners** — schools/crews that register students for the Generations Battle; confirmed for 2026: Now or Never Crew, 519 School of Hip Hop, The Heart, Steadfast Dance Center, The Breaks YYC
- **MEC Crew** — produces Legacy Jam; organizing team is Piecez (Michael Prosserman), Boobjester (Roberto Veruela Jr.), B Bad (Andel James), Switch B (Adrian Bernard), and MEDÊIO (Rei Misiri)
