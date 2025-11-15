# Data Flow Diagram

This document contains a data flow diagram that illustrates the movement of data within the navigation app.

```mermaid
sequenceDiagram
    participant User
    participant UI (Presentation Layer)
    participant BLoC (Business Logic Layer)
    participant Repository (Data Layer)
    participant RemoteDataSource (API)
    participant GoogleMapsAPI

    User->>UI (Presentation Layer): Enters destination
    UI (Presentation Layer)->>BLoC (Business Logic Layer): Sends GetDirections event
    BLoC (Business Logic Layer)->>Repository (Data Layer): Calls getDirections()
    Repository (Data Layer)->>RemoteDataSource (API): Calls fetchDirections()
    RemoteDataSource (API)->>GoogleMapsAPI: Makes API request
    GoogleMapsAPI-->>RemoteDataSource (API): Returns JSON response
    RemoteDataSource (API)-->>Repository (Data Layer): Returns parsed Route object
    Repository (Data Layer)-->>BLoC (Business Logic Layer): Returns Route object
    BLoC (Business Logic Layer)->>UI (Presentation Layer): Emits new state with route data
    UI (Presentation Layer)-->>User: Displays route on the map
```
