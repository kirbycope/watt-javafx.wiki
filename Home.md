## Background
WATT (Web Application Testing Tool) is a desktop application whose first goal is to mimic the functionality of and create files compatible with Selenium IDE.

### Additional Features
* Execute/Skip Step
* Continue on Failure
* Duplicate Step

## Download
[Alpha Release](/kirbycope/watt-javafx/raw/master/release/WATT.jar) - Download the file and double-click to run (requires Java).

## Interface
When the app is first launched it will be in its "default" state. This minimalistic design allows you to open the App, open a Test Case, edit, and run that Test Case with no overhead.

### Main Window
![Newly Opened App State Scrrenshot](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-main-window.png)

**App Toolbar**

![App Toolbar](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-app-toolbar.png)
* 🗋 - New Test Case
* 🖫 - Save Test Case
* 🗀 - Open Test Case
* 📌 - Toggle "Always on Top"
* 🌐 - Open Browser Window

**Test Step Header**

![Test Step Header](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-test-step-header.png)
* ⏵ - Play Test Case
* ⏹ - Stop Test Case
* ⏺ - Record Actions
* 🖊 - Highlight Elements
* ❌ - Clear Test Results

**Test Step Settings**

![Test Step Settings](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-test-step-settings.png)
* ☑/☐ - Execute/Skip All Test Steps
* Base URL - The Base URL for All Test Steps
* ➕/➖ - Expand/Collapse All Test Steps
* ❌ - Delete All Test Steps

**Test Step**

![Test Step](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-test-step.png)
* ☑/☐ - Execute/Skip This Test Step
* Description - A description of the test case (optional)
* ➕/➖ - Expand/Collapse This Test Step
* ❌ - Delete This Test Step
* Command - The Selenium command to execute (see the Selenium [Command Reference](http://release.seleniumhq.org/selenium-core/1.0.1/reference.html))
* Target - The target for the command
* Value - The value for the command or target
* ☐/☑ - Don't/Do Continue on Failure
* Duplicate Step - Adds a copy of the Test Step

### Browser Window
Clicking the 🌐 (browser) button will open the Browser Window. This view will allow you to see test runs execute or aide in recording new steps. The ⏺ (record) button will add a Test Step for any action performed while recording. The 🖊 (highlight) button will highlight the currently hovered element in the browser window while active.

![WATT Extended View](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-browser-window.png)

**Browser Controls**

![Browser Controls](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-browser-controls.png)
* ← - Go back in Browser history
* → - Go forward in Browser history
* ↻ - Reload current page
* URL - The URL of the current page (Enter a new value and then press Enter to change)
* ☰ - Menu

## Run a Test
A sample test case is provided, [here](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/tests/test-case-001.html). Save the test case to your machine and then open (🗀) it. Press play (⏵). Optionally, you can open the browser window (🌐) and watch the test run in real time (the browser must be open first otherwise the test will continue to run in the "headless" browser).

## Test Result
A Test Step that is highlighted in green has passed. A step in yellow was skipped. And a step in red failed. In addition to the results being displayed in the UI, a log is saved to your root drive in a folder called "WATT". In Windows this would likely be _C:\Watt\unixTimeStamp.txt_.

![Test Results](https://raw.githubusercontent.com/kirbycope/watt-javafx/master/release/wiki/images/watt-test-results.png)