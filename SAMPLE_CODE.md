# Sample Code for Routing and Traffic

This document provides sample code for some of the core functionalities of the navigation app. This code is written in Dart and is intended to be used in a Flutter application.

## 1. Fetching Route Data

This code snippet demonstrates how to fetch route data from the Google Maps Directions API using the `http` package.

```dart
import 'package:http/http.dart' as http;
import 'dart:convert';

Future<Map<String, dynamic>> getDirections(String origin, String destination, String apiKey) async {
  final String url =
      'https://maps.googleapis.com/maps/api/directions/json?origin=$origin&destination=$destination&key=$apiKey';

  final response = await http.get(Uri.parse(url));

  if (response.statusCode == 200) {
    return json.decode(response.body);
  } else {
    throw Exception('Failed to load directions');
  }
}
```

## 2. Displaying the Route on the Map

This code snippet shows how to display a route on the map using the `google_maps_flutter` package. It assumes you have a `GoogleMapController` and a `Set` of polylines.

**Note:** This code uses the `flutter_polyline_points` package to decode the encoded polyline string from the Google Maps Directions API. You will need to add this package to your `pubspec.yaml` file.

```yaml
dependencies:
  flutter_polyline_points: ^1.0.0
```

```dart
import 'package:flutter/material.dart';
import 'package:google_maps_flutter/google_maps_flutter.dart';

class MapScreen extends StatefulWidget {
  @override
  _MapScreenState createState() => _MapScreenState();
}

class _MapScreenState extends State<MapScreen> {
  GoogleMapController _mapController;
  Set<Polyline> _polylines = {};

  void _onMapCreated(GoogleMapController controller) {
    _mapController = controller;
  }

  void _drawPolyline(String encodedPolyline) {
    final List<PointLatLng> points = PolylinePoints().decodePolyline(encodedPolyline);
    final List<LatLng> latLngPoints = points.map((point) => LatLng(point.latitude, point.longitude)).toList();

    final Polyline polyline = Polyline(
      polylineId: PolylineId('route'),
      color: Colors.blue,
      points: latLngPoints,
      width: 5,
    );

    setState(() {
      _polylines.add(polyline);
    });
  }

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      body: GoogleMap(
        onMapCreated: _onMapCreated,
        initialCameraPosition: CameraPosition(
          target: LatLng(37.7749, -122.4194), // San Francisco
          zoom: 12,
        ),
        polylines: _polylines,
      ),
    );
  }
}
```

## 3. Turn-by-Turn Navigation (Conceptual)

Implementing full turn-by-turn navigation is complex and would require a more detailed implementation. However, this conceptual code snippet illustrates the basic logic of how you might approach it.

```dart
import 'package:flutter_tts/flutter_tts.dart';
import 'package:geolocator/geolocator.dart';

class NavigationService {
  final FlutterTts _flutterTts = FlutterTts();
  List<dynamic> _steps;
  int _currentStep = 0;

  NavigationService(this._steps);

  void startNavigation() {
    _speakInstruction(_steps[_currentStep]['html_instructions']);

    Geolocator.getPositionStream().listen((Position position) {
      // Check if the user is close to the next maneuver
      // and update the current step accordingly.
      // This would involve calculating the distance between the user's
      // current location and the location of the next step.
    });
  }

  Future<void> _speakInstruction(String instruction) async {
    await _flutterTts.speak(instruction);
  }
}
```

## 4. Displaying Traffic

To display traffic on the map, you can enable the traffic layer on the `GoogleMap` widget.

```dart
GoogleMap(
  onMapCreated: _onMapCreated,
  initialCameraPosition: CameraPosition(
    target: LatLng(37.7749, -122.4194),
    zoom: 12,
  ),
  trafficEnabled: true, // This will display the traffic layer
)
```
