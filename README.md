# Student Task Manager

A simple web-based task manager built with HTML, Tailwind CSS and JavaScript.
Built as a group project for group 1.

---

## Group Members

- Member 1 – Vitalis
- Member 2 – Crispin
- Member 3 – Ayub
- Member 3 – Brian

---

## What The App Does

- Add tasks to a list
- Mark tasks as complete or pending
- Delete tasks you no longer need
- Displays live statistics (Total, Done, Pending)

---

## How To Run It

1. Download or clone the project files
2. Open `index.html` in any web browser
3. No installation needed — it runs straight in the browser

---

## Project Structure

```
project-folder/

- index.html        - All the code lives here (HTML + CSS + JS)
- README.md         - Has Summary of the project
```

---

## JavaScript Concepts Used

### Variables
Used to store task data, input values and task counts.
```js
let tasks = [];
let name = input.value.trim();
```

### Functions
Each action has its own reusable function.
```js
function addTask() { ... }
function toggleDone(id) { ... }
function deleteTask(e, id) { ... }
function render() { ... }
```

### Conditional Statements
Used to validate input, check task status and update the display.
```js
if (!name) {
    // show error if input is empty
}
```

### DOM Manipulation
Tasks are dynamically created and added to the page using JavaScript.
```js
let div = document.createElement('div');
list.appendChild(div);
```

### Events
The app responds to button clicks, checkbox ticks and keyboard input.
```js
document.getElementById('taskInput').addEventListener('keydown', function(e) {
    if (e.key === 'Enter') addTask();
});
```

### Event Propagation
The delete button uses `stopPropagation()` to prevent the click from
bubbling up to the parent row and accidentally toggling the task.
```js
function deleteTask(e, id) {
    e.stopPropagation(); // stops click reaching the parent div
    ...
}
```

---

## How Event Propagation Works In This App

When a user clicks the **X delete button**, that button sits inside a task row `div`.
Without `stopPropagation()`, the click would travel up to the parent `div` and also
trigger `toggleDone()` — marking the task as done while trying to delete it.

```
User clicks X
    → click fires on the delete button
    → WITHOUT stopPropagation: click bubbles up → toggleDone also runs (bug)
    → WITH stopPropagation: click stops at the button → only deleteTask runs (correct)
```

The same fix is applied to the checkbox so ticking it does not also trigger the row click.

---

## Technologies Used

| Technology   | Purpose                  |
|--------------|--------------------------|
| HTML5        | Page structure           |
| Tailwind CSS | Styling via utility classes |
| JavaScript   | App logic and interactivity |

---

## Assessment Criteria Covered

- Add tasks with input validation
- View all tasks on screen
- Mark tasks as complete
- Delete tasks
- Live task statistics
- Variables and data types
- Functions
- Conditional statements
- DOM manipulation
- Events
- Event propagation and stopPropagation

---

## License

This project was built for educational purposes at Zindua School.