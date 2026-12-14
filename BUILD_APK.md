# Building the Belize National Spelling Bee Android APK

This folder is a complete native Android (Kotlin + Jetpack Compose + Material 3) project (`com.hexaspell.studio.game`).

## Option 1: Build in Android Studio (Recommended)
1. Open **Android Studio** -> **Open** -> select this extracted folder.
2. Wait for Gradle Sync to finish automatically.
3. Click **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
4. Your APK will be created at:
   `app/build/outputs/apk/debug/app-debug.apk`

## Option 2: Build Online via GitHub Actions (No Android Studio Needed)
1. Upload this extracted folder to a new GitHub repository.
2. Open the **Actions** tab -> select **Build Android APK** -> **Run workflow**.
3. Download `BelizeNationalSpellingBee-debug-apk` (`app-debug.apk`) directly from the workflow artifacts.
