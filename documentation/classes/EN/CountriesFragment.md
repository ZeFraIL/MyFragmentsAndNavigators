# CountriesFragment Documentation

## 1. General Information
**Class Name:** `CountriesFragment`  
**Type:** Fragment  
**Purpose:** This fragment displays a list of countries stored in a text file within the app's resources.  
**Interaction:** It reads from a "raw" file and populates a `ListView`.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `lvCountries` | `ListView` | The on-screen list. | `onCreateView()`. |
| `countries` | `ArrayList<String>` | Stores the list of country names in memory. | Loaded from file. |
| `br` | `BufferedReader` | Tool used to read the file line by line. | `onCreateView()`. |

## 3. Classroom Methods
- **`onCreateView()`**: Standard fragment method to create the UI.
  1. Opens the file `R.raw.countries`.
  2. Reads every line and adds the country name to the `countries` list.
  3. Sets an adapter to show the names in the `ListView`.
  4. Adds a listener so that clicking a country shows a small "Toast" message.

## 4. Lifecycle
- **`onCreateView()`**: Used to initialize the list and read the data.

## 5. Interface Interaction (UI)
- **Elements:** `ListView`.
- **Events:** `onItemClick`.

## 6. Interaction with other components
Reads data from the `res/raw` folder.

## 7. General logic of the class
1. Fragment loads.
2. It opens a built-in text file.
3. It reads the names and puts them in a visible list.

## 8. Simplified explanation
**Analogy:** Imagine a **Notebook** with a list of names. The `CountriesFragment` is someone who opens the notebook, reads the names out loud, and writes them on a **Blackboard** (the screen) for everyone to see.
