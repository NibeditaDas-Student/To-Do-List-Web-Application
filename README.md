# ✅ To-Do List Web Application

## 📌 Project Overview

The **To-Do List Web Application** is a simple and interactive task management application built using **HTML, CSS, and JavaScript**. It allows users to add, complete, and delete tasks while automatically saving them in the browser using **Local Storage**.

This project demonstrates core front-end development concepts including DOM manipulation, event handling, and persistent data storage.

---

## 🚀 Features

* ➕ Add new tasks
* ❌ Delete tasks
* ✔️ Mark tasks as completed
* 💾 Automatic saving using Local Storage
* 🔄 Tasks persist even after page refresh
* 🎨 Clean and modern UI design

---

## 🛠️ Technologies Used

* **HTML5** – Application structure 
* **CSS3** – Styling and layout design 
* **JavaScript (Vanilla JS)** – Application logic and Local Storage handling 

---

## 📂 Project Structure

```id="zxp91m"
ToDoList/
│
├── index.html
├── css/
│   └── style.css
├── js/
│   └── jquery.js   (Contains JavaScript logic)
└── README.md
```

---

## ⚙️ How It Works

### 1️⃣ Adding a Task

* User enters text in the input field.
* Clicking **Add** creates a new `<li>` element dynamically.
* The task is saved to **Local Storage**.

### 2️⃣ Deleting a Task

* Clicking the ✖ icon removes the task from the list.
* Updated list is saved automatically.

### 3️⃣ Marking Task as Completed

* Clicking the task text toggles the `completed` class.
* Completed tasks appear with:

  * Line-through text
  * Reduced opacity

### 4️⃣ Persistent Storage

* Tasks are stored using:

  ```javascript
  localStorage.setItem("tasks", taskList.innerHTML);
  ```
* On page load:

  ```javascript
  document.addEventListener("DOMContentLoaded", loadTasks);
  ```
* Tasks are restored automatically.

---

## ▶️ How to Run the Project

1. Download or clone the project folder.
2. Ensure the folder structure remains intact.
3. Open `index.html` in any modern browser (Chrome, Edge, Firefox).
4. Start adding your tasks.

No installation required.

---

## 🎨 User Interface Highlights

* Centered layout using Flexbox
* Dark-themed background
* Responsive input section
* Interactive hover effects
* Visual distinction for completed tasks

---

## 👩‍💻 Author

**Nibedita Das**

---

## 📄 License

This project is created for educational and learning purposes.
You are free to modify and enhance it for academic use.

---
