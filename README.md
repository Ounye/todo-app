 To-Do List App

A simple task manager built with HTML, CSS and JavaScript. Add, edit, complete and delete tasks. Your tasks stay saved even after you refresh or close the browser.

 Live Demo

https://todo-app-five-sigma-79.vercel.app/

 Features

- Add new tasks (empty tasks show an error message)
- See your tasks in a list with a count of tasks left and tasks done
- Edit a task (Save, Cancel, Enter to save, Escape to cancel)
- Tick a task as complete (a line is drawn through it)
- Delete a task, or clear all completed tasks
- Filter tasks: All, To do, Done
- Works on phones and computers, with dark mode

 Built With

- HTML
- CSS
- JavaScript (DOM manipulation and event handling)
- localStorage to save tasks in the browser

 How to Use

1. Open the live demo link above.
2. Type a task and click **Add task**.
3. Tick the box when the task is done.
4. Use **Edit** or **Delete** to change or remove a task.

 How the Data is Saved

Each task is saved as an object with an id, text, completed status and created date. The list is stored in `window.localStorage`, so it is still there when you come back.

 Author

Lawrence Onyango (Pierreounye)
