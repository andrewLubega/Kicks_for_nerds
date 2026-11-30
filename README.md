# Kicks for Nerds

A social app prototype for sneaker collectors, built in Flutter with Firebase.
Users create an account, set up a profile, and post photos of their shoes to a shared feed that updates in real time.

> **Status:** Working prototype (MVP), built July to September 2021. The account, profile, and posting flows work. The shop, store, direct messages, tagging, and camera screens were planned and are placeholders.

## Why I built it

Sneaker collectors share and trade on general-purpose apps that weren't built for them. I wanted to test a dedicated space where collectors, shoe artists, and restorers could show their work, with a marketplace added later.

## What works

- **Sign-up and login:** two-step registration with email and password through Firebase Authentication, plus sign-out.
- **Profiles:** choose a handle and username, upload a profile photo, and see your posts in a grid with a post count.
- **Posting:** pick a photo from the gallery, add a title and caption, and publish. Images go to Firebase Storage and post data goes to the Realtime Database.
- **Live feed:** the home screen listens to the database, so new posts appear without refreshing.

## Planned, not built

- Shop and store (the marketplace side of the idea)
- Direct messages
- Tagged posts
- In-app camera
- Working search (the screen layout exists, but results aren't connected)
- Password reset (the screen layout exists, but it doesn't send a reset email)

## Tech stack

| Area | Tools |
| --- | --- |
| App | Flutter, Dart |
| Sign-in | Firebase Authentication |
| Data | Firebase Realtime Database |
| Images | Firebase Storage, `image_picker` |
| App state | `provider` |

## Project structure

```
lib/
  screens/      app pages (login, register, home feed, profile, upload, settings)
  components/   reusable widgets (nav bar, post cards, buttons, form fields)
  services/     auth.dart (Firebase Auth) and database.dart (posts and users)
  models/       user and post models
```

## Running it

This project uses 2021 versions of Flutter and Firebase (pre-null-safety), so it won't compile on current Flutter without updating its dependencies.

To run it on a 2021-era Flutter setup:

1. Create a Firebase project with Authentication (email and password), Realtime Database, and Storage turned on.
2. Add your own `google-services.json` to `android/app/` and `GoogleService-Info.plist` to `ios/Runner/`. These files aren't included in the repo.
3. Run `flutter pub get`, then `flutter run`.

## My role

Solo project. I designed and built the app, including the Firebase integration.
