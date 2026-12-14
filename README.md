# Smart Campus Android App

This is a native Android application based on the uploaded Smart Campus HTML project.

## Included features
- Email/password registration and login
- Local SQLite database (`smart_campus.db`)
- Campus navigation directory with search
- Room availability list, filtering and status updates
- Campus events list and add-event form
- Campus resources directory

## Requirements
- Android Studio (current stable version)
- JDK 17 (Android Studio's bundled JDK is suitable)
- Android SDK Platform 35
- Internet connection for the first Gradle dependency sync

## Open and run
1. Extract `SmartCampusAndroid.zip`.
2. Open Android Studio.
3. Select **Open** and choose the extracted `SmartCampusAndroid` folder (the folder containing `settings.gradle.kts`).
4. Allow Gradle to sync and install any requested Android SDK components.
5. Start an Android emulator, or connect an Android phone with USB debugging enabled.
6. Press **Run** and select the `app` configuration/device.

## Build an APK
In Android Studio select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
The debug APK is normally created at:
`app/build/outputs/apk/debug/app-debug.apk`

For a release APK, use **Build > Generate Signed Bundle / APK** and follow the signing wizard. Keep your signing key private.

## Database
The app creates a SQLite database on first launch. It seeds the sample rooms and events from the supplied HTML demo. User accounts, room status changes and added events persist on that device.

## Important limitations before real deployment
- Authentication is a local project/demo implementation. Passwords are SHA-256 hashed, but this is not a production authentication design. For a real university deployment use a secure backend, salted password hashing (such as Argon2id/bcrypt), HTTPS, account recovery and access controls.
- The app uses sample campus locations. It does not yet provide GPS, indoor positioning, turn-by-turn routing or a live map. Add verified campus coordinates, floor plans and a mapping/navigation provider for that.
- Room/event data is stored only on the device and is not synchronised between students or administrators. A shared production system needs a hosted API and central database.
- Event dates are entered as `YYYY-MM-DD`.
