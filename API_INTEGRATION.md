# API Integration Steps

This document outlines the steps to integrate the Google Maps Platform into the Flutter application.

## 1. Google Cloud Platform Project Setup

1.  **Create a new Google Cloud Platform (GCP) project:**
    *   Go to the [GCP Console](https://console.cloud.google.com/).
    *   Create a new project.
2.  **Enable the required APIs:**
    *   In the GCP Console, go to the "APIs & Services" > "Library".
    *   Search for and enable the following APIs:
        *   **Maps SDK for Android**
        *   **Maps SDK for iOS**
        *   **Directions API**
        *   **Geocoding API**
        *   **Places API**
3.  **Create API keys:**
    *   Go to "APIs & Services" > "Credentials".
    *   Click "Create credentials" > "API key".
    *   Create two API keys: one for Android and one for iOS.
    *   **Restrict the API keys:** For security, it is crucial to restrict the API keys.
        *   The Android key should be restricted to your app's package name and SHA-1 certificate fingerprint.
        *   The iOS key should be restricted to your app's bundle ID.

## 2. Flutter Project Setup

1.  **Add the `google_maps_flutter` package:**
    *   Open the `pubspec.yaml` file in your Flutter project.
    *   Add the following dependency:
        ```yaml
        dependencies:
          flutter:
            sdk: flutter
          google_maps_flutter: ^2.1.1
        ```
    *   Run `flutter pub get` in your terminal.

2.  **Configure Android:**
    *   Open the `android/app/src/main/AndroidManifest.xml` file.
    *   Add the following meta-data tag inside the `<application>` tag, replacing `"YOUR_API_KEY"` with your Android API key:
        ```xml
        <meta-data android:name="com.google.android.geo.API_KEY"
                   android:value="YOUR_API_KEY"/>
        ```

3.  **Configure iOS:**
    *   Open the `ios/Runner/AppDelegate.swift` file.
    *   Import the `GoogleMaps` module.
    *   In the `application(_:didFinishLaunchingWithOptions:)` method, add the following line, replacing `"YOUR_API_KEY"` with your iOS API key:
        ```swift
        GMSServices.provideAPIKey("YOUR_API_KEY")
        ```
    *   Add the following to your `Info.plist` file to allow the app to access the user's location:
        ```xml
        <key>NSLocationWhenInUseUsageDescription</key>
        <string>This app needs access to your location to provide navigation.</string>
        ```

## 3. API Usage

### 3.1. Directions API

*   **Endpoint:** `https://maps.googleapis.com/maps/api/directions/json`
*   **Usage:** To get a route between two points.
*   **Parameters:**
    *   `origin`: The starting point (latitude/longitude or address).
    *   `destination`: The ending point (latitude/longitude or address).
    *   `key`: Your API key.
    *   `alternatives`: `true` to get multiple routes.
    *   `traffic_model`: `best_guess` to get the most accurate ETA based on traffic.
*   **Response:** A JSON object containing a list of routes. Each route includes legs, steps, and a polyline.

### 3.2. Geocoding API

*   **Endpoint:** `https://maps.googleapis.com/maps/api/geocode/json`
*   **Usage:** To convert an address into coordinates (geocoding) or coordinates into an address (reverse geocoding).
*   **Parameters:**
    *   `address`: The address to geocode.
    *   `latlng`: The coordinates to reverse geocode.
    *   `key`: Your API key.
*   **Response:** A JSON object containing a list of results with a `geometry` object that includes the location.

### 3.3. Places API

*   **Endpoint:** `https://maps.googleapis.com/maps/api/place/autocomplete/json`
*   **Usage:** To provide search suggestions as the user types a destination.
*   **Parameters:**
    *   `input`: The user's search query.
    *   `key`: Your API key.
*   **Response:** A JSON object containing a list of place predictions.

## 4. Data Parsing

*   The responses from the Google Maps APIs are in JSON format.
*   You will need to create Dart data models to represent the JSON data.
*   Use the `dart:convert` library to parse the JSON strings into Dart objects.
*   For example, you would have a `Route` model with properties like `distance`, `duration`, and a list of `Leg` objects.
