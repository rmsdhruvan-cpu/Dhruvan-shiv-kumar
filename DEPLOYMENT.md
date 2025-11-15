# Deployment Instructions for Android/iOS

This document provides a step-by-step guide for building and deploying the Flutter navigation app to both the Google Play Store and the Apple App Store.

## 1. Prerequisites

*   You have a completed Flutter application.
*   You have a Google Play Console developer account.
*   You have an Apple Developer Program account.

## 2. Preparing for Deployment

1.  **App Icon:** Create an app icon for your application. You can use the `flutter_launcher_icons` package to easily generate app icons for both platforms.
2.  **Splash Screen:** Create a splash screen for your application. The `flutter_native_splash` package can be used to create a native splash screen.
3.  **App Name:** Change the app's display name in `android/app/src/main/AndroidManifest.xml` (for Android) and `ios/Runner/Info.plist` (for iOS).
4.  **Bundle ID/Application ID:** Change the bundle ID (for iOS) and the application ID (for Android).

## 3. Android Deployment (Google Play Store)

1.  **Build the App Bundle:**
    *   Run the following command in your terminal:
        ```bash
        flutter build appbundle --release
        ```
    *   This will create a release app bundle at `build/app/outputs/bundle/release/app-release.aab`.

2.  **Create a new app in the Google Play Console:**
    *   Go to the [Google Play Console](https://play.google.com/console).
    *   Click "Create app".
    *   Fill in your app's details.

3.  **Upload the App Bundle:**
    *   In the Play Console, go to the "Production" page.
    *   Create a new release.
    *   Upload the `app-release.aab` file.

4.  **Fill in the Store Listing:**
    *   Provide a title, short description, and full description for your app.
    *   Upload screenshots and a feature graphic.
    *   Set the app's category, content rating, and pricing.

5.  **Roll out the Release:**
    *   Review the release and then roll it out to production.

## 4. iOS Deployment (Apple App Store)

1.  **Build the Xcode Project:**
    *   Run the following command in your terminal:
        ```bash
        flutter build ios --release
        ```
    *   This will create a release build of your app in the `build/ios` directory.

2.  **Open the Xcode Project:**
    *   Open the `ios/Runner.xcworkspace` file in Xcode.

3.  **Configure Signing & Capabilities:**
    *   In Xcode, go to the "Signing & Capabilities" tab.
    *   Select your development team.
    *   Make sure the bundle identifier is correct.

4.  **Archive the App:**
    *   Go to "Product" > "Archive".

5.  **Upload to App Store Connect:**
    *   After the archive is created, the "Organizer" window will open.
    *   Click "Distribute App".
    *   Select "App Store Connect" as the distribution method.
    *   Follow the on-screen instructions to upload your app.

6.  **Submit for Review:**
    *   Go to [App Store Connect](https://appstoreconnect.apple.com/).
    *   Select your app.
    *   Fill in the required metadata, such as screenshots, a description, and pricing.
    *   Submit your app for review.
