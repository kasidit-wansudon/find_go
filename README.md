# find_go

A study project from March and April 2023: a Flutter app to share your place with friends on a map (rooms, invitations by QR code, pins, roles), with a small Flask and MySQL server. It was never finished, has no users and is not maintained.

What exists: the screens, the map with markers, reading and writing users and rooms on the server. What is missing: chat and social links only show fixed example content, and several buttons do nothing.

**Do not put the server online.** It has no login check on its routes, builds some SQL by joining strings, and stores passwords as plain text.

## Parts

- `lib/`: the Flutter app
- `server/main.py`: the Flask API, port 5050
- `server/Geo.sql`: the empty database tables

## Run

Written for Flutter 3.7 (Dart 2.19). With a current Flutter, `flutter pub get` works and `flutter analyze` finds no errors (only warnings and hints), but the Android project still uses the old Gradle setup and has to be created again before it builds.

1. Create your own Google Maps key and put it in place of `YOUR_GOOGLE_MAPS_API_KEY` in `android/app/src/main/AndroidManifest.xml` and `ios/Runner/AppDelegate.swift`. Do not commit it.
2. Load `server/Geo.sql` into a local MySQL (user `root`, no password), then:
   ```bash
   pip install flask flask-cors pymysql
   python server/main.py
   ```
3. Set `lServer` in `lib/server/config.dart` to the address of that server. The address in the file was a temporary tunnel and is gone.
4. `flutter pub get`, then `flutter run`.

There are no tests.
