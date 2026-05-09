# MapsFragment Documentation

## 1. General Information
**Class Name:** `MapsFragment`  
**Type:** Fragment  
**Purpose:** This fragment is responsible for displaying a Google Map and placing a marker on a specific location (airport) based on coordinates received from another part of the app.  
**Interaction:** It receives data (Latitude, Longitude, Name) from `JsonActivity` via a `Bundle`.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `lat`, `lon` | `double` | Stores the numerical coordinates for the map. | `onMapReady()`. |
| `name`, `city` | `String` | Stores text information to show on the marker. | `onMapReady()`. |

## 3. Classroom Methods
### Method name: `onMapReady`
- **Type:** `public`
- **Return value:** `void`
- **Parameters:**
  - `googleMap` (`GoogleMap`): The actual map object provided by the Google Play Services.
- **What does the method do:**
  1. Receives the `googleMap` object.
  2. Creates a `LatLng` object (a point on the map) using the `lat` and `lon` variables.
  3. Adds a "Marker" (the pin) to that point with a title.
  4. Animates the camera to "fly" to that location with a zoom level of 10.
- **When called:** Automatically when the map is finished loading and ready to be used.

## 4. Lifecycle
- **`onCreateView()`**: Inflates the layout containing the `SupportMapFragment`.
- **`onViewCreated()`**: This is where we look for the map fragment in the layout and tell it to start loading (`getMapAsync`).

## 5. Interface Interaction (UI)
- **Elements:** `SupportMapFragment` (a special view for maps).
- **Events:** Responds to map readiness.

## 6. Interaction with other components
- **Data Transfer:** It uses `getArguments()` to retrieve the `Bundle` sent by `JsonActivity`. This is the standard way to send data to a Fragment.

## 7. General logic of the class
1. The fragment is created.
2. It looks at the "Package" (Bundle) it received to find the latitude and longitude.
3. It waits for Google Maps to load.
4. Once ready, it puts a pin on the specific location and zooms in.

## 8. Simplified explanation
**Analogy:** Imagine `MapsFragment` is a **Tourist Guide**.
1. Someone gives the guide a piece of paper with **GPS coordinates** (The Bundle).
2. The guide takes a large **Atlas** (Google Map).
3. The guide finds the exact spot, puts a **Pin** on it, and shows it to you.
