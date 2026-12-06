# 📝 Todo List Application

A simple, elegant, and interactive todo list web application built with HTML, CSS, and JavaScript.

## Features

- ✅ **Add Tasks** - Easily add new tasks
- ✅ **Mark Complete** - Mark tasks as completed
- 🗑️ **Delete Tasks** - Remove unwanted tasks
- 📊 **Live Statistics** - Track total, completed, and remaining tasks
- 💾 **Local Storage** - Automatically save tasks in browser storage
- 📱 **Responsive Design** - Works on desktop and mobile devices
- 🎨 **Modern UI** - Beautiful design with smooth animations
- 🧹 **Clear Completed** - Remove all completed tasks at once
- 📥 **Import Tasks** - Import tasks from JSON files
- 📤 **Export Tasks** - Export tasks as JSON files
- 🌙 **Dark/Light Mode** - Switch between dark and light themes

## Getting Started

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge, etc.)
- No server or installation required!

### How to Use

1. **Open the Application**
   - Simply open `index.html` in your web browser

2. **Add a Task**
   - Type your task in the input field
   - Press Enter or click the "Add" button
   - Your new task appears in the list

3. **Mark as Complete**
   - Click the checkbox next to any task to mark it as complete
   - Completed tasks will appear with a strikethrough and reduced opacity

4. **Delete a Task**
   - Click the "Delete" button next to a task to remove it
   - A confirmation dialog will appear before deletion

## File Structure

```
todo-list/
├── index.html       # Main application file
├── style.css        # All CSS styles and animations
└── README.md        # This file
```

## Sample Data

The application comes with 5 sample tasks to get you started:
- Learn Git basics
- Complete section 8 video
- Practice Git commands (pre-marked as complete)
- Review data analytics course
- Prepare project presentation

Feel free to delete these and add your own tasks!

## Technical Details

### Storage
- Tasks are stored in the browser's `localStorage`
- Each time you add, complete, or delete a task, the changes are automatically saved
- Your data persists even after closing the browser

### Technologies Used
- **HTML5** - Semantic markup
- **CSS3** - Styling with gradients, animations, and responsive design
- **Vanilla JavaScript** - No frameworks required

## Features Breakdown

| Feature | Description |
|---------|-------------|
| Add Task | Input field with validation and Enter key support |
| Checkbox | Toggle task completion status |
| Delete Button | Remove tasks with confirmation |
| Statistics Panel | Real-time count of total, completed, and remaining tasks |
| Empty State | Display when no tasks exist |
| XSS Protection | HTML escaping to prevent script injection |

## Browser Compatibility

- ✅ Chrome 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## Tips & Tricks

- **Quick Add**: Press Enter after typing to quickly add a task
- **Persistent Data**: Your todos are saved automatically to your browser
- **Clear Data**: Open browser DevTools (F12) → Application → Local Storage → Remove 'todos' entry to reset
- **Export Data**: Your data is stored as JSON in browser storage - you can backup or migrate it anytime

## Future Enhancements.
Potential improvements for this application:

- Priority levels (high, medium, low)
- Due dates and reminders
- Task categories/tags
- Drag-and-drop reordering
- Cloud sync functionality
- Export to CSV

## License

This project is open source and available for personal use.

## Support

If you encounter any issues:
1. Clear your browser cache and reload
2. Check browser console for errors (F12 → Console)
3. Ensure JavaScript is enabled in your browser

---

**Enjoy organizing your tasks! 🎯**
