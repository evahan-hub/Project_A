# Atelier Hours: decisions

The product decisions behind Atelier Hours, with their reasons, and the questions still open. Newest first within
each section.

## Product

- **Positioning: "the studio between inspiration and sale."** Savee and Cosmos already do calm, ad-free inspiration
  saving, with large communities. Atelier Hours differs on what goes in (the maker's own photos and screenshots, from
  the camera roll), where it ends (a finished piece and a buyer), and privacy (on the device, no public profiles).
- **Suggestions are the core differentiator.** New screenshots are found, cropped and matched to a concept on the
  iPhone. This needs a native app: a web app can't read the photo library or appear in the iOS share sheet.
- **Three fragment kinds:** your photo, saved reference (from Instagram, Pinterest and similar), and thought (text).
  Saved references are never shown to buyers.
- **Steps: Fragment → Concept → Piece → Share with a buyer.** Earlier names were dropped: "trace" sounds like parcel
  tracking, "glimpse" undersells the work, "series" describes output rather than thinking.
- **Buyer actions:** "Make it yours" with a price, or "Inquire about this piece" when there is none. Shared by link or
  QR label.
- **No feed, no likes, no followers.** Process over output; private first.
- **Explore (a map of ateliers and spaces) is deferred,** to be built only if interviews show strong demand.

## Business

- **Two models, launched in phases:**
  - *Process as proof:* makers collect fragments, and each piece gets a buyer page.
  - *Quiet hours:* independent venues rent idle hours to makers for pop-ups and workshops (Phase 3).
- **Phases and their gates:**

  | Phase | What | Revenue | Moves on when |
  |---|---|---|---|
  | 1 · Studio | Fragments, concepts, pieces | None | 60% of pilot makers still capture at week 4 |
  | 2 · Share & sell | Buyer pages, QR labels, payment | Subscription | 30 makers pay |
  | 3 · Quiet hours | Venue booking | Booking fee | Venues rebook |
  | 4 · Explore | Ateliers and spaces nearby | Sales fee | 30+ active makers |

- **Plans:** Basic is free (3 ateliers, suggestions from Screenshots). **Atelier Plus** is €48 a year with a 14-day
  free trial (proposed): unlimited ateliers, suggestions from chosen albums, pocket portfolio, buyer pages that
  represent the maker. Plus is offered once in onboarding, selected by default, with Basic equally easy to choose and
  the full App Store subscription terms shown. €48 is below Cosmos ($72 a year) and Savee (about $108 a year).
- **Invite-only pilot in Amsterdam** first.

## Brand and design

- **Name: Atelier Hours**, "the hours behind every piece". "Atelier Origin" and "Studiolo" were considered and
  rejected.
- **Logo:** "atelier hours" in lowercase Newsreader. The earlier "a.h." mark was dropped: it reads like Albert Heijn.
- **App icon:** a dusk gradient taken from Eva's Dusk photographs, with a cream sun cut at 2/5 by the horizon.
- **Interface:** follows iOS (capsules, circles, native tab bar), ink buttons, Dusk blue for accents only, few boxes and
  outlines. See `AGENTS.md` for the full design system.

## Technology

- **Native iPhone app first,** built on the existing Kotlin Multiplatform core (Room database), with SwiftUI screens.
  Android later.
- **Local-first:** no accounts or cloud sync in the first versions. The database is never wiped on a schema change.
- **Build order:** see the three milestones in `docs/atelier-hours-ios-brief.md`.

## Open questions

- Subscription, or a fee per piece sold?
- Quiet hours: does the maker, the venue, or both pay the booking fee?
- Should makers be able to show selected fragments on a buyer page, as proof of process?
- Trademark checks for "Atelier Hours" (EUIPO and BOIP, classes 9, 35, 41 and 42), the domain, and the Instagram
  handle.
- When to register with the KVK.
- Possible conflicts with Eva's employment contract (IP, side ventures, payments): not checked yet.
- Pricing (€48) and the trial length are to be tested in interviews.
