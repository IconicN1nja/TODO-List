# 📝 Minimalist Dark-Themed TODO List

A clean, responsive, and lightweight To-Do List web application built with **HTML5**, **CSS3**, and **Vanilla JavaScript**. It allows users to create, manage, and persist their daily tasks with local storage support in a sleek modern dark interface.

---

## ✨ Features

- ➕ **Add Tasks**: Easily add new tasks with simple input and click or enter.
- ✅ **Toggle Completion**: Click on any task to mark it as completed (with visual strike-through & opacity effect).
- 🗑️ **Delete Tasks**: Remove individual tasks with a single click.
- 💾 **Local Storage Persistence**: Automatically saves tasks in the browser's `localStorage` so your list stays intact across page reloads.
- 🎨 **Modern Dark Aesthetic**: Styled with a dark palette, glowing sky-blue accents, smooth hover transitions, and a custom scrollbar.
- 📱 **Responsive Design**: Clean flexbox card layout that adapts seamlessly to desktop and mobile screens.

---

## 🛠️ Tech Stack

| Technology | Description |
| :--- | :--- |
| **HTML5** | Semantic structure and markup |
| **CSS3** | Modern dark theme, flexbox layout, custom scrollbar, animations |
| **JavaScript (ES6+)** | Vanilla JS for DOM manipulation and `localStorage` state management |

---

## 📂 Project Structure

```text
TO-DO/
├── index.html     # Main HTML structure and UI layout
├── style.css      # Dark theme styling, animations, and responsive rules
├── script.js      # App logic, task rendering, and LocalStorage integration
└── README.md      # Project documentation
```

---

## 🚀 Getting Started

No build tools or external package managers are required. You can run the project directly in any modern web browser.

### Prerequisites

A modern web browser such as Google Chrome, Mozilla Firefox, Microsoft Edge, or Safari.

### Quick Start

1. **Clone the repository**:
   ```bash
   git clone https://github.com/IconicN1nja/TODO-List.git
   ```

2. **Navigate to the project directory**:
   ```bash
   cd TODO-List
   ```

3. **Open the project**:
   - Double-click [`index.html`](file:///home/adarsh/Code/WebDev/JS/Projects/TO-DO/index.html) to open it in your browser, or
   - Use an extension like **Live Server** in VS Code / Antigravity for hot reload.

---

## 📖 How It Works

1. **Adding a Task**: Type your task into the input box and click **"Add Task"**.
2. **Marking Complete**: Click anywhere on a task item to toggle its completed state.
3. **Deleting a Task**: Click the **"delete"** button on the right side of any task item to remove it from your list.
4. **Automatic Saving**: Every addition, completion toggle, or deletion triggers `saveTasks()`, updating your list in the browser's `localStorage`.

---

## 🔮 Future Improvements & Ideas

- [ ] Task filtering (All / Active / Completed)
- [ ] Edit existing task text inline
- [ ] Task priority levels & tags
- [ ] Due dates and reminder notifications
- [ ] Clear all / bulk delete completed tasks

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).
