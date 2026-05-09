# MainActivity Documentation

## 1. General Information
**Class Name:** `MainActivity`  
**Type:** Activity  
**Purpose:** This class serves as the main entry point and "host" of the application. It manages a side menu (Navigation Drawer) that allows users to switch between different screens (Fragments) like YouTube, Images, and Countries.  
**Interaction:** It acts as a parent for several Fragments. When a user clicks a menu item or a button, `MainActivity` is responsible for removing the current screen and putting a new one in its place.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `btnYT`, `btnSite`... | `Button` | Store references to on-screen buttons. | `onCreate()` to set click listeners. |
| `countriesFragment` | `CountriesFragment` | A reference to the countries list screen. | Used when the list button is clicked. |
| `drawerLayout` | `DrawerLayout` | The container that allows the side menu to slide in. | `onCreate()` and `onBackPressed()`. |
| `navigationView` | `NavigationView` | The actual list of items inside the side menu. | To handle menu item clicks. |
| `toolbar` | `MaterialToolbar` | The top bar with the "hamburger" menu icon. | To open the drawer when clicked. |

## 3. Classroom Methods
### Method name: `onCreate`
- **Type:** `protected`
- **Return value:** `void` (returns nothing)
- **Parameters:**
  - `savedInstanceState` (`Bundle`): Contains saved data if the app was restarted.
- **What does the method do:**
  1. Sets the visual layout (`activity_main.xml`).
  2. Finds all UI elements (buttons, drawer, toolbar) by their IDs.
  3. Sets up "Listeners" (what happens when you click) for the toolbar and menu items.
  4. Defines the logic for the side menu's close button.
- **When called:** Automatically by the Android system when the app starts.
- **What is important to understand:** This is the "brain" of initialization. If you forget to find a view here (`findViewById`), the app will crash later.

### Method name: `replaceFragment`
- **Type:** `private`
- **Return value:** `void`
- **Parameters:**
  - `fragment` (`Fragment`): The new screen to display.
- **What does the method do:**
  1. Gets the `FragmentManager` (the manager for screens).
  2. Starts a `FragmentTransaction` (a sequence of screen changes).
  3. Replaces the content of the `fl` (FrameLayout) with the new fragment.
  4. Saves the change by calling `commit()`.
- **When called:** Manually whenever a menu item is selected.

## 4. Lifecycle
- **`onCreate()`**: Called when the Activity is first created. It's where we build the "skeleton" of the app.
- **`onBackPressed()`**: Called when the user presses the "Back" button on their phone. If the side menu is open, this method closes it instead of exiting the app.

## 5. Interface Interaction (UI)
- **Elements:** `Button`, `DrawerLayout`, `NavigationView`, `MaterialToolbar`.
- **Connection:** Uses `findViewById(R.id.name)` to link XML design to Java code.
- **Events:** Handles clicks on the top bar icon, buttons, and menu items.

## 6. Interaction with other components
- **Intents:** Starts `JsonActivity`, `BottomNavigationActivity`, and `PageViewerActivity` using `Intent`.
- **Fragments:** Uses `FragmentTransaction` to swap fragments without leaving the activity.

## 7. General logic of the class
1. App starts and displays buttons.
2. User clicks the "hamburger" icon -> Side menu opens.
3. User selects "YouTube" -> `replaceFragment` is called, and the YouTube screen appears in the center.

## 8. Simplified explanation
**Analogy:** Imagine `MainActivity` is like a **Picture Frame** on a wall. The buttons and the side menu are like **remote controls**. When you press a button on the remote, the picture inside the frame changes (the Fragment), but the frame itself stays on the wall.

---
**💡 Improvement Tip:** The code uses `findViewById` many times. In modern Android, we use **ViewBinding** to make the code cleaner and prevent errors.
