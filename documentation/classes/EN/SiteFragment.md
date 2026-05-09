# SiteFragment Documentation

## 1. General Information
**Class Name:** `SiteFragment`  
**Type:** Fragment  
**Purpose:** Displays a website (StackOverflow) directly inside the app using a Web browser component.  
**Interaction:** It acts as a mini-browser within the application.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `wvStack` | `WebView` | The component that renders the website. | `onCreateView()`. |

## 3. Classroom Methods
- **`onCreateView()`**: 
  1. Finds the `WebView` in the layout.
  2. Enables JavaScript (needed for most modern websites).
  3. Sets a `WebViewClient` (so the site opens *inside* the app, not in Chrome).
  4. Loads the URL `https://stackoverflow.com/`.

## 4. Lifecycle
- **`onCreateView()`**: Initializes the browser and starts loading the site.

## 5. Interface Interaction (UI)
- **Elements:** `WebView`.
- **Events:** Page loading.

## 6. Interaction with other components
Connects to the internet to fetch web content.

## 7. General logic of the class
It turns the screen into a web browser window pointed at a specific address.

## 8. Simplified explanation
**Analogy:** Imagine a **Window** in your house. Usually, you see your backyard. But this magic window can be set to show a **Street in London** (a website). `SiteFragment` is the person who sets the window to show that street.
