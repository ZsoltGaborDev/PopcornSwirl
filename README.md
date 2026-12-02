# PopcornSwirl

A native iOS movie discovery app built with Swift and UIKit.

Browse movies, watch video previews, save bookmarks, keep track of watched titles, and add personal notes. PopcornSwirl combines Firebase authentication and Firestore persistence with native video playback and Google Mobile Ads integration.

## Features

### Movie discovery
- Browse movies with artwork, descriptions, genres, and release information.
- Filter the movie list by title or genre.
- Watch inline video previews with playback and mute controls.

### Personal collections
- Bookmark movies for later.
- Mark movies as watched.
- Remove movies from saved collections.
- Add and edit notes on bookmarked movies.

### Authentication and persistence
- Register with an email address and password.
- Sign in with an existing account.
- Sign out from the app.
- Store movie collection data and notes in Cloud Firestore.

### Advertising
- Banner ads on the bookmarks screen.
- Interstitial ad integration.
- Google-provided test ad unit IDs for development.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Swift | Application logic |
| UIKit | Screens, navigation, and reusable table view cells |
| Storyboards and XIBs | Interface layout and cell design |
| AVFoundation | Inline video playback and player layers |
| Firebase Authentication | Email and password authentication |
| Cloud Firestore | Movie collection and note persistence |
| Codable | Model serialization |
| Google Mobile Ads SDK | Banner and interstitial ads |
| CocoaPods | Dependency management |

## Screens

- **Welcome:** entry point for registration and sign-in.
- **Latest:** movie browsing, search, and video previews.
- **Bookmarks:** saved movies and editable notes.
- **Watched:** movies marked as watched.

## Project Structure

```text
PopcornSwirl/
├── Components/        # Movie cells and reusable interface components
├── Controllers/       # Authentication and movie-list screens
├── Firestore/         # Firestore service and serialization helpers
├── Model/             # Movie models
├── Supporting Files/  # App lifecycle, data management, and API services
├── Utils/             # Shared constants and UI helpers
├── VideoPlayLibrary/  # Included inline video playback helper
└── View/              # Storyboards and XIBs
```

## Getting Started

### Requirements

- macOS with a compatible version of Xcode.
- iOS 17.0 or later.
- CocoaPods.
- A Firebase project configured for the app's bundle identifier.
- An internet connection for authentication, remote data, video previews, and ads.

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ZsoltGaborDev/PopcornSwirl.git
   cd PopcornSwirl
   ```

2. Install the dependency versions recorded in `Podfile.lock`:

   ```bash
   pod install
   ```

3. Open the workspace:

   ```bash
   open PopcornSwirl.xcworkspace
   ```

4. Configure Firebase as described below.
5. Select the **PopcornSwirl** scheme and an iOS simulator or connected device.
6. Configure signing when running on a physical device.
7. Build and run with **⌘R**.

> Open the `.xcworkspace`, rather than the `.xcodeproj`, so Xcode includes the CocoaPods dependencies.

## Firebase Configuration

To run your own instance:

1. Create a Firebase project and register an iOS app with your bundle identifier.
2. Add its `GoogleService-Info.plist` to the app target.
3. Enable **Email/Password** authentication.
4. Create a Cloud Firestore database.
5. Review the collection names and model fields used by `FIRFirestoreService`, `FIRCollectionReference`, and `DataManager`.
6. Populate the movie data expected by the app.
7. Configure Firestore Security Rules for your intended access model.

Some screens expect an existing movie collection. Creating a Firebase project alone does not populate that content.

Do not rely on client-side filtering to protect user data. Review data ownership and server-side authorization before deploying a production backend.

## Advertising Configuration

The project integrates Google Mobile Ads for banner and interstitial advertisements.

For development:

- Keep Google-provided test ad unit IDs.
- Verify that the application identifier in `Info.plist` matches your advertising configuration.
- Test loading, presentation, dismissal, and failure handling.

Before a public release, review the applicable consent, privacy, and advertising requirements.

## Dependency Maintenance

The project was originally developed in 2019 and has since undergone a dependency modernization:

- Firebase Authentication and Firestore upgraded to the Firebase 12 series.
- Google Mobile Ads integration migrated to newer SDK APIs.
- Generic Firebase imports replaced with explicit framework imports.
- Minimum deployment target aligned with iOS 17.
- Obsolete dependency compatibility workarounds removed.

`Podfile.lock` is committed to preserve the resolved dependency versions. The generated `Pods` directory is excluded through `.gitignore`.

Firebase 12 is the final major Firebase version distributed through CocoaPods. Migration to Swift Package Manager is a future maintenance task.

## Validation

Following the dependency upgrade:

- The app built successfully.
- New-user registration was manually verified.
- Existing-user sign-in was manually verified.
- Core application features received manual smoke testing.

These checks do not constitute comprehensive regression testing.

## Project Status

PopcornSwirl is a personal learning and portfolio project. It demonstrates movie browsing, native video playback, authentication, cloud persistence, and advertising integration.

The codebase reflects an earlier stage of my iOS development experience. Current improvement areas include:

- Separating presentation, networking, and persistence responsibilities.
- Reducing force unwraps and improving error handling.
- Reviewing user-specific data isolation and Firestore Security Rules.
- Adding automated tests for collection management, search, and notes.
- Improving accessibility and adaptive layouts.
- Refining video playback lifecycle and resource management.
- Reviewing privacy and consent flows before public distribution.
- Migrating dependencies to Swift Package Manager.

## Roadmap

A modernization of PopcornSwirl is planned, focusing on:

- Redesigning the interface with a modern, accessible UI.
- Incrementally migrating UIKit screens to SwiftUI.
- Introducing an MVVM architecture guided by SOLID principles.
- Separating presentation, business logic, and data access.
- Using dependency injection to improve testability.
- Adding automated tests for core application behaviour.

These improvements are planned and are not yet implemented.

## Attribution

The repository includes an inline video playback helper with source attribution to **Ashish Singh**, alongside source files containing other original author notices.

Original notices are retained. Included code, artwork, movie metadata, and video previews remain subject to their respective licenses and usage terms. Review those rights before redistribution or commercial publication.

## Author

**Zsolt Gábor**

- [GitHub](https://github.com/ZsoltGaborDev)
- [LinkedIn](https://www.linkedin.com/in/zsolt-gabor/)
