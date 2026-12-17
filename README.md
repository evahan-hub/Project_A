# Atelier Hours

**The hours behind every piece.** A private studio on your phone for makers with day jobs.

Makers collect **fragments** of what inspires them (their own photos, screenshots of references, passing thoughts),
shape them into **concepts**, and mark finished work as **pieces** they can share with a buyer by link or QR label.
No feed, no likes, no followers. Everything stays on the phone unless the maker shares a piece.

Atelier Hours is a project by Eva Han ([Atelier Eva Han](https://evahan.org)).

## How it works

1. **Fragment:** your photos, saved references and thoughts, in one place.
2. **Concept:** group fragments around one idea. It grows into a collection.
3. **Piece:** mark the finished work, in any medium: a painting, a lamp, a flower piece, a listening room.
4. **Share with a buyer:** a buyer page by link or QR label, with "Make it yours" or "Inquire". Fragments stay private.

**Suggestions** are the agent: Atelier Hours looks at your new screenshots, crops away the app clutter, and suggests
which concept each one belongs to, all on the iPhone. Nothing is uploaded.

## Principles

- **Process over output:** fragments count as much as finished pieces.
- **No likes, no feed:** no followers, streaks or algorithm.
- **Private first:** everything stays on the phone unless you share a piece.
- **A visit can become a sale:** every piece is one link away from a buyer.

## Plans

| | Basic | Atelier Plus |
|---|---|---|
| Price | Free | €48 a year, with a 14-day free trial (proposed) |
| Ateliers | 3 | Unlimited |
| Suggestions | From Screenshots | From Screenshots and chosen albums |
| Also | Fragments, concepts, pieces | Pocket portfolio, buyer pages that represent you |

## Roadmap

| Phase | What | Revenue | Moves on when |
|---|---|---|---|
| 1 · Studio (now) | Fragments, concepts, pieces | None | 60% of pilot makers still capture at week 4 |
| 2 · Share & sell | Buyer pages, QR labels, payment | Subscription | 30 makers pay |
| 3 · Quiet hours | Booking idle hours in independent venues for pop-ups and workshops | Booking fee | Venues rebook |
| 4 · Explore | Ateliers and spaces nearby | Sales fee | 30+ active makers |

## What's in this repository

| Path | What |
|---|---|
| `prototype/` | The interactive web prototype: landing page, iPhone app demo with four maker accounts, onboarding, Suggestions, pieces, buyer pages and Atelier Plus. One self-contained `index.html`. Live on [GitHub Pages](https://evahan-hub.github.io/Project_A/prototype/) behind a passcode. |
| `app/index.html` | The same web app, at [evahan-hub.github.io/Project_A/app/](https://evahan-hub.github.io/Project_A/app/). |
| `AGENTS.md`, `CLAUDE.md` | Guide for coding agents and collaborators: product, rules, design system. |
| `docs/decisions.md` | Product decisions, their reasons, and open questions. |
| `docs/atelier-hours-ios-brief.md` | The build brief for the native iPhone app: architecture, data model and three milestones. |
| `artworks`, `location`, `ui`, `app/android`, `app/ios` | The native app, a Kotlin Multiplatform project (started as artly.io), being turned into Atelier Hours for iPhone. |

## The native app

A Kotlin Multiplatform app for Android and iOS. The iPhone version of Atelier Hours keeps the Kotlin core and gets
SwiftUI screens; see the [build brief](docs/atelier-hours-ios-brief.md).

### Modules

- `artworks`: the user's records in a Room database, and their photos in the app's private files, with when and where
  they were taken from their EXIF data. Atelier Hours extends it with fragments, concepts, pieces and suggestions.
- `location`: the location of the device and place names, with Google Play services and Android's geocoder, or Core
  Location and Apple's geocoder.
- `ui`: the shared Compose UI: theme, screens, navigation and dependency injection with Koin.
- `app/android`: the Android app. `app/ios`: the Xcode project of the iOS app, see its README.

### Building

```sh
./gradlew assembleDebug                      # Android app
./gradlew testDebugUnitTest :ui:testAndroidHostTest :artworks:jvmTest :location:jvmTest
```

For the iPhone, open `app/ios/iosApp.xcodeproj` in Xcode and run it.

The database holds the user's own data: never wipe it on a schema change. Bump the version of `ArtworkDatabase`
together with a migration, and keep the exported schemas in `artworks/schemas`.

## Design

- **Type:** Newsreader for titles, Geist for the interface.
- **Colour:** paper off-white, ink, and Dusk blue for accents.
- **Shapes:** iOS conventions: capsule buttons and floating bars, circular icon buttons, rounded image cards.
- **Logo and icon:** "atelier hours" in lowercase Newsreader, with a dusk-gradient app icon of a sun on the horizon.
