# 📅 Vanilla JS Calendar: A Code Study

This project is a minimalist, browser-based calendar built entirely with plain HTML, CSS, and JavaScript. While fully functional, this repository serves primarily as an educational sandbox. It demonstrates how to build a state-driven, interactive application without relying on heavy frontend frameworks like React, Vue, or Angular.

## 🧠 Core Concepts Explored

By reading and modifying this codebase, developers can learn how to implement:

* **Vanilla DOM Manipulation:** Generating UI elements on the fly using `document.createElement()`, appending them to the DOM tree, and dynamically updating classes and text content.
* **Local Data Persistence:** Utilizing the browser's `localStorage` API to serialize, save, and retrieve JSON data, ensuring user input survives page reloads.
* **Manual State Management:** Managing application state (current year, month, selected date, and event dictionary) using basic JavaScript variables. When state changes, specific functions (`drawCal()`, `drawPanel()`) are explicitly called to re-render the UI.
* **CSS Grid:** Leveraging `display: grid;` to effortlessly and mathematically align the 7-day layout (`grid-template-columns: repeat(7, 1fr)`).
* **JavaScript Date Math:** Handling native `Date` objects to calculate the number of days in a given month and determine which day of the week a month starts on to generate empty spacer cells.

---

## 🏗️ Architecture Breakdown

### 1. The Data Structure
Instead of a complex database schema, the application uses a flat JavaScript dictionary object to store events. The keys are formatted date strings (`YYYY-MM-DD`). This guarantees $O(1)$ time complexity when looking up, adding, or deleting events for a specific day.

```javascript
// Example Application State
evData = {
  "2026-05-27": [
    { id: 1684321234, name: "Study Vanilla JS", time: "14:00" },
    { id: 1684321289, name: "Read documentation", time: "" }
  ]
}
```
## 2. The Render Cycle
Because there is no reactive data-binding (like React's useState), the app relies on a manual render cycle. Every interaction that modifies data (changing the month, adding an event, deleting an event) follows a strict pattern:

Update the underlying variables or evData.

Save to localStorage (if necessary).

Clear the innerHTML of the target containers.

Loop through the updated data to rebuild and append the DOM elements.

## 3. Closures in Event Binding
When generating the calendar grid and event lists, the code binds onclick events directly inside for and forEach loops. Notice the use of Immediately Invoked Function Expressions (IIFEs) or helper functions returning functions. This creates a closure, ensuring that when a user clicks a button, the handler remembers the exact date key or event id associated with that specific element, rather than the final value of the loop variable.

## 🚀 Challenges for the Learner
If you are using this project to improve your JavaScript skills, try forking the code and implementing the following features:

Edit Functionality: Add an "edit" button next to the "delete" (×) button. When clicked, populate the input fields with the existing event data, and update the array item on save instead of pushing a new one.

Data Export/Import: Write a function that stringifies the evData object and downloads it to the user's machine as a .json file. Then, create an input field that parses an uploaded JSON file back into localStorage.

Theme Switcher: Refactor the CSS to use variables (e.g., --bg-color, --text-color). Add a toggle button to switch between the current light theme and a dark mode, saving the user's preference to localStorage.

Drag and Drop: Use the native HTML5 Drag and Drop API to allow users to drag an event pill from one day cell and drop it into another to reschedule it.
