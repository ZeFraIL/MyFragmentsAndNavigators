# Airport Class Documentation

## 1. General Information
**Class Name:** `Airport`  
**Type:** Normal Class (Model/POJO)  
**Purpose:** This class acts as a "blueprint" or a container for airport information. It stores specific data about an airport so that the program can handle it as a single object.  
**Interaction:** It is used by `JsonActivity` to store downloaded data and by the `ListView` adapter to display information.

## 2. Variables (Class Fields)
| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `name` | `String` | Stores the name of the airport. | Constructor and `toString()`. |
| `timezone` | `String` | Stores the airport's timezone. | Constructor. |
| `lat` | `String` | Stores the latitude (north/south coordinate). | `getLat()`. |
| `lon` | `String` | Stores the longitude (east/west coordinate). | `getLon()`. |

## 3. Classroom Methods
### Method name: `Airport` (Constructor)
- **Type:** `public`
- **Return value:** N/A (Constructors don't have return types)
- **Parameters:**
  - `name`, `timezone`, `lat`, `lon` (`String`): The initial values for the airport.
- **What does the method do:** It "builds" the object by assigning the provided values to the class variables.
- **When called:** When we use `new Airport(...)`.

### Method name: `toString`
- **Type:** `public`
- **Return value:** `String` (A text representation of the object)
- **What does the method do:** It returns the airport's name.
- **When called:** Automatically by the `ArrayAdapter` to decide what text to show in the list.

## 4. Lifecycle
N/A (This is a normal Java class, not an Activity or Fragment).

## 5. Interface Interaction (UI)
None directly, but its `toString()` method determines what the user sees in the list.

## 6. Interaction with other components
Used as a data package passed around the app.

## 7. General logic of the class
It's a very simple "Data Holder". It doesn't perform actions; it just keeps values organized.

## 8. Simplified explanation
**Analogy:** Imagine a **Business Card**. It has a name, address, and phone number. The `Airport` class is the card itself. It doesn't do anything on its own, but it keeps all the info about a person (or airport) in one place so you can easily carry it around or show it to someone.
