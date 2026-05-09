# BottomNavigationActivity Documentation

## 1. General Information
**Class Name:** `BottomNavigationActivity`  
**Type:** Activity  
**Purpose:** Manages a screen with a bottom navigation bar. It allows users to quickly switch between three main areas: Home, Settings, and Profile.  
**Interaction:** Hosts different fragments depending on which icon the user taps at the bottom.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `bottomNavigationView` | `BottomNavigationView` | The menu bar at the bottom of the screen. | `onCreate()` to set the selection listener. |

## 3. Classroom Methods
### Method name: `replaceFragment`
- **Type:** `private`
- **Return value:** `void`
- **Parameters:** `fragment` (`Fragment`)
- **Logic:** Starts a transaction, replaces the fragment in `frameLayoutBottom`, and commits.
- **When called:** Whenever the user taps an icon in the bottom bar.

## 4. Lifecycle
- **`onCreate()`**: Sets the layout and initializes the bottom navigation bar.

## 5. Interface Interaction (UI)
- **Elements:** `BottomNavigationView`.
- **Events:** `OnItemSelectedListener`.

## 6. Interaction with other components
Switches between `HomeFragment`, `SettingsFragment`, and `ProfileFragment`.

## 7. General logic of the class
1. App shows the bottom bar.
2. User taps "Settings".
3. The activity replaces the current middle screen with the `SettingsFragment`.

## 8. Simplified explanation
**Analogy:** It's like a **TV Remote** where the buttons are at the bottom. Pressing a different button changes the channel (Fragment) you are watching on the screen.
