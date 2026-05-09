# JsonActivity Documentation

## 1. General Information
**Class Name:** `JsonActivity`  
**Type:** Activity  
**Purpose:** This class is responsible for fetching information about airports from the internet (a JSON file), showing them in a list, and allowing the user to see an airport's location on a map.  
**Interaction:** It starts a background task to download data and, when an item is clicked, it communicates with `MapsFragment` to display the map.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `lvJson` | `ListView` | Displays the list of airports on the screen. | `onCreate()` and `buildArrayList()`. |
| `pb` | `ProgressBar` | Shows a loading spinner while data is being fetched. | Inside `CountDownTimer`. |
| `arr` | `ArrayList<Airport>` | A list that holds all the `Airport` objects. | Populated in `buildArrayList()`. |
| `all` | `String` | Stores the entire text (JSON) downloaded from the web. | Filled in `goToJsonFile()` thread. |
| `info_url` | `String` | The web address (URL) where the airport data is located. | Passed to `goToJsonFile()`. |

## 3. Classroom Methods
### Method name: `goToJsonFile`
- **Type:** `private`
- **Return value:** `String`
- **Parameters:**
  - `infoUrl` (`String`): The URL to download from.
- **What does the method do:**
  1. Creates a new **Thread** (a separate path of execution) so the app doesn't freeze while downloading.
  2. Opens a connection to the internet using `HttpURLConnection`.
  3. Reads the data line by line and adds it to the `all` variable.
- **When called:** In `onCreate()` when the activity starts.
- **What is important to understand:** You cannot perform network tasks on the "Main Thread" in Android, otherwise the app will crash. That's why a new `Thread` is used.

### Method name: `buildArrayList`
- **Type:** `private`
- **Return value:** `void`
- **Parameters:** None.
- **What does the method do:**
  1. Takes the big string `all` and turns it into a `JSONArray`.
  2. Loops through every airport in the data.
  3. Extracts the name, timezone, and coordinates (latitude/longitude).
  4. Creates a new `Airport` object and adds it to the `arr` list.
  5. Updates the `ListView` so the user can see the names.
- **When called:** Inside the `onFinish()` of the `CountDownTimer`.

## 4. Lifecycle
- **`onCreate()`**: Initializes the activity, starts the download process, and sets up a timer to wait for the download to finish.

## 5. Interface Interaction (UI)
- **Elements:** `ListView`, `ProgressBar`.
- **Connection:** Linked via `findViewById`.
- **Events:** `onItemClick` on the list. When an airport is clicked, it extracts the coordinates and sends them to the map.

## 6. Interaction with other components
- **Internet API:** Connects to `travelpayouts.com` to get data.
- **MapsFragment:** Creates a `Bundle` (a package of data), puts the coordinates in it, and sends it to the `MapsFragment` to show the marker.

## 7. General logic of the class
1. Activity starts -> Shows a "Start downloading" message.
2. A background thread downloads the text from the web.
3. A 5-second timer runs. When it ends, it assumes the download is done.
4. The JSON text is parsed into a list of names.
5. User clicks a name -> Map opens at that location.

## 8. Simplified explanation
**Analogy:** Imagine you are ordering a **Pizza**.
1. Calling the pizza place is like starting the **Thread** (it happens in the background).
2. The **ProgressBar** is the "Waiting" phase.
3. The **CountDownTimer** is like saying "I'll wait 5 minutes, the pizza should be here by then" (though it's better to wait for the actual doorbell!).
4. Once the pizza (data) arrives, you open the box (**Parsing**) and eat (**Display in list**).

---
**⚠️ Bug Alert / Bad Practice:** 
Using a `CountDownTimer` to wait for a download is dangerous. If the internet is slow and takes 6 seconds, the app will try to read empty data at 5 seconds and crash. It is better to use `runOnUiThread` inside the thread to update the UI exactly when the download finishes.
