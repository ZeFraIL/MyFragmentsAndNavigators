# ViewPagerAdapter Documentation

## 1. General Information
**Class Name:** `ViewPagerAdapter`  
**Type:** Adapter  
**Purpose:** This class is a "bridge" between the `ViewPager2` (the component that allows swiping) and the individual screens (Fragments). It tells the app which screen to show when the user swipes left or right.  
**Interaction:** It is used by `PageViewerActivity` to supply fragments.

## 2. Variables (Class Fields)
No class-level variables are used in this implementation besides the standard ones from the parent class.

## 3. Classroom Methods
### Method name: `createFragment`
- **Type:** `public`
- **Return value:** `Fragment`
- **Parameters:** `position` (`int`)
- **What does the method do:** Based on the index (0, 1, or 2), it returns a specific fragment:
  - 0 -> `MyFragment1`
  - 1 -> `MyFragment2`
  - 2 -> `MyFragment3`
- **When called:** Automatically by the `ViewPager2` when the user is about to swipe to a new page.

### Method name: `getItemCount`
- **Type:** `public`
- **Return value:** `int`
- **What does the method do:** Returns the total number of pages (in this case, 3).

## 4. Lifecycle
N/A (This is an Adapter).

## 5. Interface Interaction (UI)
Interacts with the `ViewPager2` widget.

## 6. Interaction with other components
Creates instances of `MyFragment1`, `MyFragment2`, and `MyFragment3`.

## 7. General logic of the class
It acts as a list of screens. When the app asks "What is at page 1?", the adapter answers "MyFragment2".

## 8. Simplified explanation
**Analogy:** Imagine a **Book**. The `ViewPagerAdapter` is like the **Table of Contents**. It tells the reader (the ViewPager) which page belongs to which number, so you can turn the pages in the right order.
