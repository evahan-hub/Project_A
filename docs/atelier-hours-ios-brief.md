# Atelier Hours for iPhone: build brief

Instructions for building the first native version of Atelier Hours in this repository. Work through the milestones in
order, and stop at the end of each one so the build can be tried on a real iPhone before the next.

## What Atelier Hours is

A private studio on the phone for makers with day jobs. Makers collect **fragments** (their own photos, screenshots of
references, and short thoughts), group them into **concepts**, and mark finished work as **pieces** they can share
with a buyer. No feed, no likes, no followers. Everything is stored on the device.

The interactive prototype in `prototype/index.html` is the design reference for every screen, flow, word of copy and
visual detail. Open it in a browser (passcode 1234, then "Try the app" on a narrow window) and match it. Where this
brief and the prototype disagree, this brief wins.

## Architecture

- **Keep the Kotlin core.** The `artworks` and `location` modules stay the data layer: Room database, picture storage,
  EXIF date and place, geocoding. Extend them; don't replace them.
- **Build the iPhone screens in SwiftUI**, in `app/ios`. The iOS app stops showing the shared Compose UI of the `ui`
  module. Android keeps using it and is out of scope for now: keep it compiling, but don't build new Android screens.
- **Expose the core to Swift through a new umbrella framework** (e.g. a `shared` module exporting `artworks` and
  `location`, built by the Xcode build phase in place of `ArtlyUi`). Use **SKIE** so Kotlin `Flow`s arrive in Swift as
  `AsyncSequence`s and `suspend` functions as `async` functions.
- **Native-only features stay in Swift:** PhotoKit, Vision, the share extension, StoreKit, background tasks.
- **Never wipe the database.** The README's rule applies: every schema change bumps the version of the database with a
  migration, the exported schemas stay in `artworks/schemas`, and each migration gets a test.

## Data model (database version 2)

Migrate version 1 to 2 without losing any existing row. Existing artworks become fragments of the kind "photo".

| Table | Fields |
|---|---|
| `artworks` (kept, now fragments) | existing fields, plus `kind` (`photo`, `saved`, `thought`; default `photo`), `text` (for thoughts), `source` (e.g. Instagram, Pinterest, null for own photos), `assetId` (PhotoKit local identifier, null if imported from elsewhere) |
| `concepts` | `id`, `name`, `idea`, `startDate`, `createdAt` |
| `fragment_concepts` | `fragmentId`, `conceptId` (a fragment can belong to several concepts) |
| `pieces` | `id`, `fragmentId`, `conceptId`, `title`, `medium`, `size`, `price` (nullable: price on request), `status` (`available`, `sold`), `createdAt` |
| `suggestions` | `assetId` (unique), `suggestedConceptId` (nullable), `source`, `status` (`pending`, `kept`, `skipped`), `foundAt` |

Rename the Kotlin types to match the product (`Fragment`, `Concept`, `Piece`, `Suggestion`) while keeping the table
name `artworks`, so the migration only adds columns and tables.

Deleting a fragment that a piece is made from deletes the piece too, after confirmation (see the prototype). A skipped
suggestion is never suggested again.

## Design system

Match the prototype. In short:

- **Fonts:** Newsreader for titles, Geist for the interface. Both are under the SIL Open Font License: bundle them and
  add their licence files, as the Android app does for its fonts.
- **Type scale:** Display 32, Title 28, Section 24, Body 16, UI 14, Small 14, Caption 12, tab labels 12. Support
  Dynamic Type by scaling from these sizes.
- **Colours:** paper `#FBFAF4` background, ink `#0E1616` text, Dusk blue `#2F4A73` accent (`#9DB4DA` in dark mode).
  Dusk blue is for accents only (links, selection, active tab); main buttons are ink, or light in dark mode.
- **Shapes:** follow iOS: capsule buttons and floating bars, circular icon buttons, rounded rectangles for cards (16)
  and fields (12). Only the Suggestions banner on Home uses 8.
- **Navigation:** the native tab bar (Home, Concepts, Pieces) so it gets the system's Liquid Glass look, with a separate
  round + button for adding a fragment. The account avatar sits top right on every main screen.
- **App icon:** the dusk gradient icon from the prototype (sun on the horizon); use the 1024 px version.
- **Accessibility:** 44 pt minimum tap targets, VoiceOver labels on every icon button and image, and no motion when
  Reduce Motion is on.

## Milestone 1: the studio (fragments and concepts)

Goal: Eva uses it daily on her own iPhone.

1. Umbrella framework with SKIE, database version 2 with its migration and tests.
2. Home: title, Concepts row, Fragments grid (photo, saved reference with a bookmark badge, thought as a paper tile).
3. Add a fragment from the + button: camera, photo library (several at once), or a thought. Read date and place from
   EXIF, as the app does now.
4. Fragment sheet: large image, kind, date and place, its concepts, "Add to concept", and ⋯ → Delete with confirmation.
5. Concepts tab and concept page: create, rename, add fragments, remove fragments.
6. All fragments: grid with the filter stack above the + button (All, Your photos, Saved references, Map) and Select
   mode for adding several to a concept or deleting them.
7. Run it on Eva's iPhone from Xcode with her personal team.

## Milestone 2: the agent (Photos, Suggestions, sharing)

Goal: inspiration arrives without hunting for it.

1. **Onboarding** as in the prototype: splash (about 3 seconds), four intro slides, Photos access, About your practice,
   Ready. Skip the plan step until milestone 3.
2. **Photos access** with a clear purpose string ("Atelier Hours suggests fragments from your Screenshots. Photos are
   processed on this iPhone and never uploaded."). Support limited access. Screenshots only by default, with chosen
   albums as an option.
3. **Finding new screenshots:** read the Screenshots smart album and any chosen albums for assets newer than the last
   check, on launch, when returning to the app, while the app is open (photo library change observer), and in a
   background refresh task when iOS allows one.
4. **Sorting on the device with Vision:**
   - recognise text to tell where a screenshot came from (Instagram, Pinterest, Savee, a website) and set `source`;
   - crop the app's buttons and captions away, keeping the main image;
   - compare image feature prints with each concept's fragments to suggest a concept, or none if nothing is close.
5. **Suggestions** banner on Home and the Suggestions page (Keep, Skip, Keep all, change the suggested concept).
6. **Share extension** "Atelier Hours" in the share sheet, for images and links from Instagram, Pinterest, Safari and
   other apps. It saves into an inbox folder in a shared App Group container; the app imports the inbox when it opens.
   Keep the database in the app, not the extension.
7. **Photos & privacy** settings: the access level, suggestions on or off, and clearing pending suggestions.

## Milestone 3: pieces and Atelier Plus

1. Make a piece from a fragment; the Pieces wall; the piece page; ⋯ → Delete piece.
2. Share with a buyer: for now, a share sheet with the piece's image, title, price and Eva's contact. Hosted buyer pages
   with payment need a server and come later; don't build a backend in this milestone.
3. **Atelier Plus with StoreKit 2**, tested in the sandbox: plan step in onboarding with Plus selected and a 14-day free
   trial, the account's Plus screen, Restore purchase, Terms and Privacy links, and the renewal terms. The billed amount
   (€48 a year) must be the most prominent price on the screen. Basic: 3 ateliers, Screenshots only. Plus: unlimited
   ateliers, chosen albums, and the features listed in the prototype.
4. Multiple ateliers per person, with the Basic limit of 3.
5. TestFlight build.

## Out of scope for now

Accounts and cloud sync, hosted buyer pages and payments, quiet hours (venue booking), Explore, and new Android
screens.

## Done means

For each milestone: the app builds and runs on a real iPhone, the database migration tests pass, existing data
survives an update from the previous build, VoiceOver can reach every control, and the screens match the prototype.
