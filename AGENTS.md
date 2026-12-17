# Working on Atelier Hours

Guide for coding agents (Claude Code, Codex and others) and new collaborators. Read this first, then the file for your
task: `docs/atelier-hours-ios-brief.md` to build the iPhone app, `docs/decisions.md` for why things are the way they
are.

## The product

Atelier Hours is a private studio on the phone for makers with day jobs: painters, photographers, florists, lighting
and interior designers. Makers collect **fragments** (their own photos, screenshots of references, short thoughts),
group them into **concepts**, and mark finished work as **pieces** they can share with a buyer by link or QR label.

- No feed, no likes, no followers, no algorithm.
- Private first: everything stays on the phone unless the maker shares a piece.
- **Suggestions** are the agent: new screenshots are found, cleaned up and matched to a concept on the iPhone itself.
  Nothing is uploaded.
- Positioning: "the studio between inspiration and sale". Not an inspiration or moodboard app; Savee and Cosmos already
  cover that.

## Where things are

| Path | What |
|---|---|
| `prototype/index.html`, `app/index.html` | The interactive web prototype, one self-contained file. It is the design reference for every screen, flow and word of copy. Passcode-protected when served. |
| `docs/atelier-hours-ios-brief.md` | Build brief for the native iPhone app: architecture, data model, milestones |
| `docs/decisions.md` | Product decisions, reasons and open questions |
| `artworks/` | Kotlin Multiplatform data layer: Room database and picture storage |
| `location/` | Device location and place names |
| `ui/` | Shared Compose UI (still used by Android; iPhone moves to SwiftUI) |
| `app/android`, `app/ios` | The Android app and the Xcode project of the iPhone app |

## Rules

- **Never wipe the database.** It holds the maker's own work. Every schema change bumps the version of the database
  with a migration and a test, and the exported schemas stay in `artworks/schemas`.
- **The iPhone app is built with SwiftUI on top of the Kotlin core.** Native-only features (PhotoKit, Vision, share
  extension, StoreKit, background tasks) stay in Swift.
- **Match the prototype** for layout, copy and behaviour. Where the brief and the prototype disagree, the brief wins.
- **Bundle identifier:** `com.evahan.atelierhours`.
- **Copy:** short and plain. One idea per line, no filler, sentence case. Privacy wording stays explicit: "Processed on
  this iPhone", "Nothing uploaded".
- Don't commit secrets, signing certificates or personal photos.

## Design system

- **Fonts:** Newsreader for titles, Geist for the interface (both SIL Open Font License).
- **Type scale (pt):** Display 32, Title 28, Section 24, Body 16, UI 14, Small 14, Caption 12, tab labels 12. Scale
  with Dynamic Type.
- **Colours:** paper `#FBFAF4`, ink `#0E1616`, Dusk blue `#2F4A73` (dark mode `#9DB4DA`) for accents only: links,
  selection, the active tab. Main buttons are ink (light in dark mode). Destructive actions are red.
- **Shapes:** iOS conventions. Capsule buttons and floating bars, circular icon buttons, 12 pt fields, 16 pt cards and
  sheets. Only the Suggestions banner on Home uses 8 pt.
- **Navigation:** native tab bar (Home, Concepts, Pieces), a separate round + button, the account avatar top right.
- **Logo:** "atelier hours" in lowercase Newsreader. The app icon is a dusk gradient (peach sky to slate sea) with a
  cream sun cut at 2/5 by the horizon.
- **Accessibility:** 44 pt tap targets, VoiceOver labels on every icon and image, nothing moves when Reduce Motion is
  on.

## Building

```sh
./gradlew assembleDebug                                                          # Android
./gradlew testDebugUnitTest :ui:testAndroidHostTest :artworks:jvmTest :location:jvmTest
open app/ios/iosApp.xcodeproj                                                    # iPhone, run from Xcode
```

To run on an iPhone, pick your own team under Signing & Capabilities in Xcode. If you aren't Eva, also change the
bundle identifier to one of your own.
