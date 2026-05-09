# Other Fragments Documentation

## 1. General Information
**Classes Covered:** `HomeFragment`, `DugmaFragment`, `ImageFragment`, `ProfileFragment`, `SettingsFragment`, `YouTubeFragment`, `MyFragment1`, `MyFragment2`, `MyFragment3`.  
**Type:** Fragment  
**Purpose:** These fragments represent the various individual screens of the application. Some show static images or text, while others like `YouTubeFragment` show web content.  
**Interaction:** They are swapped in and out of the screen by `MainActivity`, `BottomNavigationActivity`, or `PageViewerActivity`.

## 2. Variables (Class Fields)
Most of these fragments do not have variables, except for `YouTubeFragment` which has a `WebView`.

## 3. Classroom Methods
- **`onCreateView()`**: This is the primary method for all these fragments.
  - It "inflates" (creates) the UI from an XML file (e.g., `fragment_home.xml`).
  - For `YouTubeFragment`, it also sets up a `WebView` to load YouTube.

## 4. Lifecycle
- **`onCreateView()`**: Called when the fragment is ready to display its UI.

## 5. Interface Interaction (UI)
- **Elements:** Images (`ImageView`), Text (`TextView`), or Web Views (`WebView`).

## 6. Interaction with other components
They are managed by a `FragmentManager` inside an Activity.

## 7. General logic of the class
These classes are simple "view holders". Their main job is to show a specific layout to the user when they navigate to that section of the app.

## 8. Simplified explanation
**Analogy:** If the Activity is a **Book**, these fragments are the **Individual Pages**. Each page has different content (some have pictures, some have text, one even has a video link), but they all fit inside the same book.
