# 📱 Android App Documentation (LEVEL 10/10)

________________________________________
## 🧾 General Information
**Project Name:**  
WebViewFromList

**Author(s):**  
Zeev Fraiman

**Date:**  
May 2024

**Language:**  
Java

**Development Environment:**  
Android Studio

**Android Version (minSdk / targetSdk):**  
21 / 32
________________________________________
## 🎯 Project Goal
•	**What problem does the app solve?**  
Provides quick access to a set of news and information resources through an embedded browser without the need to switch to external applications.

•	**Why is this task important?**  
Convenience of aggregating links in one place and opening them instantly.

•	**Target Audience:**  
Users who need quick access to a list of pre-installed sites (Ynet, BBC, Novaya Gazeta, etc.).
________________________________________
## 📌 App Requirements
**Functional Requirements**
•	Load a list of names and links from a local file.
•	Display the list in a `ListView`.
•	Open the selected site in a `WebView` when a list item is clicked.
•	Support for JavaScript and Cookies in the browser.

**Non-Functional Requirements**
•	**Performance:** Fast list initialization.
•	**Usability:** Simple vertical interface.
•	**Reliability:** Correct handling of link transitions within the app.
________________________________________
## 🧠 General Architecture
•	**Chosen Approach:**  
–	MVC (Model-View-Controller)

•	**Why this one was chosen:**  
The project has simple logic where `MainActivity` acts as both the controller and the intermediary between data (Model) and interface (View). For this scale, it is the most efficient approach.

•	**Main System Components:**  
– `MainActivity`: Lifecycle and logic management.  
– `sites.txt`: Local data storage (Model).  
– `ListView` and `WebView`: UI components (View).
________________________________________
## 🧩 UML Diagram
**Structure Description:**  
`[MainActivity]` –> `[R.raw.sites]` (Read data)  
`[MainActivity]` –> `[ListView]` (Display list)  
`[MainActivity]` –> `[WebView]` (Load URL)  
`[MainActivity]` –> `[myWebViewClient]` (Handle navigation)
________________________________________
**Explanation:** 
- The package structure is minimal (`zeev.fraiman.webviewfromlist`) as the project consists of a single screen.
- In case of expansion, the logic will be moved to separate `data`, `ui`, and `adapter` packages.
________________________________________
## 🧩 Detailed Class Description
📌 **Class: MainActivity**  
**Role:**  
Central hub of the application.

**Responsibility:**  
Initializing components, loading data from resources, handling clicks.

**Main Methods:** 
- `onCreate()` — Entry point, UI setup.
- `initElements()` — View binding and WebView configuration.
- `buildLists()` — Parsing the `sites.txt` file.
- `onItemClick()` — Reaction to site selection.

**Interaction with other classes:**  
Uses the inner class `myWebViewClient` to manage browser behavior.
________________________________________
📌 **Class: myWebViewClient**  
**Role:**  
WebView event handler.

**Why it is used:**  
To ensure links open within the app rather than in the system browser.
________________________________________
## 🔄 Application Workflow Diagram
**Scenario:**  
1. App launch.  
2. `MainActivity` reads `sites.txt`.  
3. `ListView` is populated with site names.  
4. User clicks on "BBC".  
5. `WebView` receives the `loadUrl` command and displays the page.
________________________________________
## 🎨 UI/UX Analysis
•	**Why the interface is designed this way:**  
Vertical splitting allows seeing the list and content simultaneously (or sequentially).

•	**What principles are used:**  
– **Simplicity:** Minimalist design without unnecessary buttons.  
– **Logic:** List on top, content at the bottom.  
– **Accessibility:** Large list for easy tapping.

•	**What can be improved:**  
Add a loading indicator (ProgressBar) and "Back/Forward" buttons for the WebView.
________________________________________
## ⚙️ Threading
**Description:** 
- Main logic is executed on the **UI Thread**.
- Internal `WebView` mechanisms use their own threads for network requests.

•	**Why this method was chosen:**  
For small volumes of text data (reading a 10-line file), the delay is imperceptible.

•	**How issues are prevented:**  
– **ANR:** Minimizing heavy calculations.  
– **Memory leaks:** Using Activity context only within its scope.
________________________________________
## 💾 Data Handling
•	**Where data is stored:**  
In the `res/raw/sites.txt` folder.

•	**Why this method was chosen:**  
It is a reliable way to store a static list of links that should not be changed by the user.

•	**How it is ensured:**  
– **Safety:** The file is embedded in the APK.  
– **Correctness:** Sequential reading (name line, link line).
________________________________________
## 🌐 Networking
•	**How requests are performed:**  
Through the standard Chromium engine in `WebView`.

•	**Error handling:**  
Standard `WebViewClient` tools are used.

•	**What happens if there is no internet:**  
WebView displays the standard browser error page.
________________________________________
## 🔐 Security (Basic Level)
•	**Are there sensitive data:**  
No.

•	**How they are protected:**  
The app uses HTTPS (where possible) via WebView. `mixedContentMode` is configured for compatibility.
________________________________________
## 🧪 Testing
•	**What tests are available:**  
– **Unit Tests:** `ExampleUnitTest` (placeholder).  
– **UI Tests:** `ExampleInstrumentedTest` (context check).
•	**What exactly is checked:**  
Basic package functionality.
________________________________________
## 🐞 Error Handling
•	**What errors are anticipated:**  
`IOException` when reading the resource file.

•	**How the app reacts:**  
Prints stack trace to logs.
________________________________________
## ⚡ Performance
•	**Are there optimizations:**  
Use of `BufferedReader` for efficient reading.

•	**Where potential bottlenecks are:**  
Loading heavy websites in WebView on weak devices.
________________________________________
## 🚀 Expansion Opportunities
•	**How the project can be developed:**  
Add the ability for the user to add their own links (via SQLite or SharedPreferences).

•	**What functions are easy to add:**  
Dark theme, list search.
________________________________________
## 📊 Project Self-Assessment
| Criterion | Rating (1–10) |
| :--- | :--- |
| Architecture | 8 |
| Code | 9 |
| UI/UX | 7 |
| Reliability | 10 |
| **Overall Level** | **8.5** |
________________________________________
## 🏁 Conclusion
•	**What worked best:**  
WebView integration with JS and cookie support.

•	**What was difficult:**  
Configuring User-Agent for correct display of some sites.

•	**What skills did you acquire:**  
Working with Raw resources, deep WebSettings configuration.
________________________________________
## 📎 Appendices
•	Screenshots: (Insert here)  
•	Diagrams: (Insert here)  
•	Repository links: [GitHub](https://github.com/...)
