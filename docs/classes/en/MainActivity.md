# Detailed Description of MainActivity Class

________________________________________
## 1. General Information
*   **Class Name:** `MainActivity`
*   **Type:** `Activity`. In Android, this represents a single screen of the application that the user interacts with.
*   **Purpose:** It is the main (and only) screen of the app. The class is responsible for loading a list of news websites from a text file, displaying this list to the user, and opening the selected website in an embedded browser.
*   **Interaction:** Interacts with system resources (`sites.txt` file), visual components (`ListView`, `WebView`), and manages the inner class `myWebViewClient` to control web navigation.

________________________________________
## 2. Variables (Class Fields)

| Name | Type | Purpose | Where is it used |
| :--- | :--- | :--- | :--- |
| `context` | `Context` | Holds information about the application environment. | In `initElements` and when creating the adapter. |
| `lv` | `ListView` | Visual list for displaying website names. | In `initElements` and `buildLists`. |
| `wv` | `WebView` | "Mini-browser" component for displaying web pages. | In `initElements` and when a list item is clicked. |
| `names` | `ArrayList<String>` | Dynamic array (list) for storing website names. | In `buildLists` and `onCreate`. |
| `links` | `ArrayList<String>` | Dynamic array for storing URL addresses (links). | In `buildLists` and `onItemClick`. |
| `adapter` | `ArrayAdapter<String>` | A "translator" that takes data from `names` and turns it into list rows. | In `buildLists`. |

________________________________________
## 3. Class Methods

### Method: onCreate
*   **Method Type:** `protected`
*   **Return Value:** `void` (returns nothing).
*   **Parameters:** `Bundle savedInstanceState` (app state for recovery after a reboot).
*   **What it does:** This is the entry point. It sets the screen layout (`setContentView`), calls methods to initialize elements and create lists, and sets up the response to clicking a list item.
*   **When called:** When the Activity is first started by the system.

### Method: initElements
*   **Method Type:** `private` (used only within this class).
*   **Return Value:** `void`.
*   **Parameters:** None.
*   **What it does:** 
    1. Binds the `lv` and `wv` variables to XML layout elements via `findViewById`.
    2. Configures the `WebView`: enables JavaScript (so websites work correctly) and sets a `UserAgent` (so websites think we are using a regular computer).
    3. Enables Cookie support to save sessions on websites.
*   **When called:** In the `onCreate` method immediately after setting the layout.

### Method: buildLists
*   **Method Type:** `private`
*   **Return Value:** `void`.
*   **Parameters:** None.
*   **What it does:** 
    1. Opens the `sites.txt` file from the `raw` resources folder.
    2. Uses a `BufferedReader` to read the file line by line.
    3. Adds every odd line to the `names` list and every even line to the `links` list.
    4. Creates the `adapter` and binds it to the `ListView` so the user can see the list.
*   **When called:** In the `onCreate` method after initialization.

### Method: onItemClick (inside the listener)
*   **Method Type:** `public`
*   **Return Value:** `void`.
*   **What it does:** Gets the index (position) of the clicked item, retrieves the corresponding link from the `links` array, and tells the `WebView` to load that page (`wv.loadUrl`).
*   **When called:** When the user clicks on any row in the list.

________________________________________
## 4. Lifecycle (Activity)
*   **onCreate():** Called upon creation. Here we prepare all the "equipment" for operation.
*   In this code, other methods (onStart, onResume, etc.) are not overridden, so they perform the default work provided by Android.

________________________________________
## 5. Interface Interaction (UI)
*   **ListView (`lv`):** Used to select a website. Linked via `findViewById(R.id.lv)`.
*   **WebView (`wv`):** Used to show websites. Linked via `findViewById(R.id.wv)`.
*   **Events:** Handles the `onItemClick` event — selecting an item from the list.

________________________________________
## 6. Interaction with Other Components
*   The class works with **Resources (`R.raw.sites`)**: it reads a text file embedded in the application.
*   **Intents:** Not used in this code to transition to other screens, as everything happens on one screen.

________________________________________
## 7. General Logic of the Class
1. The system starts `MainActivity`.
2. The code finds the list and browser on the screen.
3. The code reads the "notebook" (`sites.txt`) and fills the list with names.
4. The user taps a name (e.g., "BBC").
5. The browser at the bottom opens the BBC website.

________________________________________
## 8. Simplified Explanation
Imagine that `MainActivity` is a **TV with a remote control**.
*   `ListView` is the **channel list** on the screen.
*   `sites.txt` is the **TV guide** that the TV read when it was turned on.
*   `WebView` is the **screen itself**, where the show is broadcast.
*   When you press a button on the remote (click on the list), the TV switches to the desired "wave" (URL address) and shows the picture.

________________________________________
### ⚠️ Improvement Tips (for Project Defense)
1.  **Threading:** Currently, the file is read on the main thread. If the file is very large, the app might "freeze" for a second. It's better to read files in the background.
2.  **Naming Conventions:** The inner class `myWebViewClient` starts with a lowercase letter. According to Java rules, classes should start with an uppercase letter (`MyWebViewClient`).
3.  **Error Handling:** If the file has an odd number of lines, the program might crash. A check should be added.
