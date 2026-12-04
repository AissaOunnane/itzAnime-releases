# itzAnime privacy policy

**Effective date:** 3 December 2026

itzAnime is an open-source, Arabic-first desktop anime client. Using the app
does not require an account. The optional Google sign-in exists only to keep
your profile and your app data in sync across devices.

## What is collected

When you choose **Sign in with Google**, Google and Firebase Authentication
process your Google account identifier, email address, display name and profile
picture URL. Firebase Authentication returns a user ID and tokens to the app.

While signed in, the app stores the following in **Cloud Firestore**, inside the
Firebase project that ships with the app:

- your display name, unique username and optional profile picture;
- your app settings (except machine-local settings);
- your library (favorites, watching, want to watch, done watching, custom
  lists), playback progress and history.

The catalog cache, poster images, the download queue, downloaded video files,
your TMDB API key and your download folder stay on your device. They are never
uploaded.

## Why it is used

The data is used only to provide the account page and to synchronise your
profile and app data between devices where you sign in with the same Google
account. It is not used for advertising, profiling or analytics.

## Where it is stored

- Cloud data: Google Cloud Firestore and Firebase Authentication, operated by
  Google as the infrastructure provider for the app's Firebase project.
- Local data: `%APPDATA%\itzAnime` on your Windows PC. The account session
  (tokens and cached profile) is protected with Windows DPAPI where available.

## Sharing

The app does not sell your data and does not share it with advertisers. Data is
processed by Google only as the hosting provider. Anime metadata and stream
lookups go to the public providers the app already uses (AniList, TMDB and the
selected streaming providers); those requests are not linked to your Google
account by the app.

## Retention and deletion

Signing out stops cloud sync and leaves your local data untouched. To remove
your cloud account data, contact the maintainer through
<https://github.com/AissaOunnane/itzAnime-releases/issues> and ask for deletion.
The profile, username claim and synced collections are removed; the Firebase
Authentication record (email and provider link) is removed as part of the same
request. Deletion requests are handled within 30 days.

You can always delete the local copy by closing the app and removing
`%APPDATA%\itzAnime`.

## Security

Firestore security rules only allow a signed-in user to read and write their
own documents. The Firebase Web API key and the desktop OAuth client secret that
ship with the app are public identifiers, not secrets; access control relies on
Authentication and those rules.

## Children

The app is not directed to children under 13 and does not knowingly collect
personal data from them.

## Changes

Material changes to this policy are published in this file and in the app's
release notes.

## Contact

Questions or deletion requests:
<https://github.com/AissaOunnane/itzAnime-releases/issues> or
<proissgamer21@gmail.com>
