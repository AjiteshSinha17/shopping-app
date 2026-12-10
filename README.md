# Shopping App

A Flutter grocery-list practice application using HTTP requests and Firebase Realtime Database.

## Features

- Load grocery items from the configured database.
- Add items through a separate input screen.
- Display item quantity and category color.
- Swipe to remove an item.
- Display loading, empty and error states for supported responses.

## Project structure

| Path | Responsibility |
| --- | --- |
| `lib/main.dart` | App entry point and theme |
| `lib/data/` | Category definitions |
| `lib/model/` | Grocery data models |
| `lib/widget/` | Grocery list and item input screens |

## Local development

Install Flutter with a Dart SDK compatible with `^3.6.0` in `pubspec.yaml`.

```sh
flutter pub get
flutter run
```

The existing list screen uses a configured Firebase Realtime Database endpoint. Before running integration checks, review database access rules and use a disposable development database rather than real user data. Do not publish credentials or change access rules simply to make a request succeed.

## Review checklist

- Verify loading an empty and populated list.
- Verify valid grocery input and category display.
- Verify deletion using disposable data only.
- Check behavior under network failures and unsuccessful HTTP responses; server-confirmed deletion is not guaranteed by the current optimistic UI implementation.
- Run `flutter analyze` and `flutter test` before proposing code changes.

These are recommended checks, not completed test results.

## Network failure regression scenarios

Use a disposable database for these manual checks.

| Scenario | What to inspect |
| --- | --- |
| Offline on launch | Loading ends and an error or retry path is available. |
| Connection drops while adding | No duplicate item is created when retrying; verify against the database. |
| Delete request rejected | Compare the visible list with the database after reloading. |
| Empty database response | The screen shows an empty state rather than a parsing error. |

Record actual behavior separately; these scenarios are not assertions that the app currently passes.

## Safe test data lifecycle

For manual integration checks, use an isolated development database. Start with an empty list, create a uniquely named disposable item, record its quantity and category, reload the screen to verify persistence, then remove only that item. Reload again to compare the visible state with persisted data. If a request times out, inspect the database before retrying to avoid duplicate writes. Record any mismatch as a defect rather than assuming the operation succeeded. Never clear a shared database as part of cleanup.
