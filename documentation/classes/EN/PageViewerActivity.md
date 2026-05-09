# PageViewerActivity Documentation

## 1. General Information
**Class Name:** `PageViewerActivity`  
**Type:** Activity  
**Purpose:** This activity demonstrates the "swiping" interface where users can slide their finger horizontally to change screens.  
**Interaction:** It uses a `ViewPager2` and the `ViewPagerAdapter` to manage the collection of fragments.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `viewPager2` | `ViewPager2` | The UI component that handles swiping. | `onCreate()` to set the adapter. |
| `adapter` | `ViewPagerAdapter` | The object that provides the fragments to the ViewPager. | `onCreate()`. |

## 3. Classroom Methods
- **`onCreate()`**: Standard initialization. It finds the `ViewPager2` and connects it to the `ViewPagerAdapter`.

## 4. Lifecycle
- **`onCreate()`**: Builds the UI for the activity.

## 5. Interface Interaction (UI)
- **Elements:** `ViewPager2`.
- **Events:** Handles "Swipe" gestures (left/right).

## 6. Interaction with other components
Uses `ViewPagerAdapter` to load fragments.

## 7. General logic of the class
It acts as a container for the `ViewPager2`. Once it's set up, the ViewPager and the Adapter handle the rest of the work.

## 8. Simplified explanation
**Analogy:** Imagine a **Projector Screen**. The `PageViewerActivity` is the **Projector**, and the `ViewPagerAdapter` is the **Slide Carousel**. The projector shows one slide at a time, and you can swipe to see the next one.
