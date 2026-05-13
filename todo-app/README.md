# 📝 To-Do List Application

A modern, feature-rich to-do list application built with **HTML**, **CSS**, and **JavaScript**. All data is saved locally in your browser using **Local Storage**, so your tasks persist even after closing the browser.

## ✨ Features

### Core Functionality
- ✅ **Add Tasks** - Create new tasks easily
- ✅ **Mark Complete** - Check off completed tasks
- ✅ **Delete Tasks** - Remove individual tasks
- ✅ **Clear Completed** - Remove all completed tasks at once
- ✅ **Clear All** - Delete all tasks (with confirmation)

### Filtering
- 📋 **All Tasks** - View all tasks
- 🔄 **Active Tasks** - View only incomplete tasks
- ✓ **Completed Tasks** - View only finished tasks

### Statistics Dashboard
- 📊 **Total Tasks** - Count of all tasks
- ✓ **Completed Tasks** - Count of finished tasks
- ⏳ **Remaining Tasks** - Count of pending tasks

### Additional Features
- 💾 **Local Storage** - Tasks automatically saved to browser storage
- 🎨 **Modern UI** - Beautiful gradient design with smooth animations
- 📱 **Responsive Design** - Works perfectly on mobile and desktop
- ⏰ **Timestamps** - Shows when each task was created
- 🔐 **Data Persistence** - Tasks survive browser refresh/restart
- ⌨️ **Keyboard Support** - Press Enter to add tasks
- 🎯 **Smooth Animations** - Elegant transitions and effects

## 📂 Project Structure

```
todo-app/
├── index.html       # HTML structure
├── style.css        # Styling and layout
├── script.js        # JavaScript functionality
└── README.md        # This file
```

## 🚀 How to Use

### Method 1: Local File
1. Extract the files to a folder
2. Open `index.html` in your web browser
3. Start adding tasks!

### Method 2: Web Server (Recommended)
```bash
# Using Python 3
python -m http.server 8000

# Or using Node.js
npx http-server
```
Then visit `http://localhost:8000` in your browser.

## 🎯 Usage Guide

### Adding a Task
1. Type your task in the input field
2. Click **Add** button or press **Enter**
3. Task appears at the top of the list

### Marking Tasks Complete
- Click the checkbox next to any task to mark it as complete
- Completed tasks appear with a strikethrough

### Filtering Tasks
- Click **All** to see all tasks
- Click **Active** to see only incomplete tasks
- Click **Completed** to see only finished tasks

### Deleting Tasks
- Click **Delete** button on any task
- Confirm the deletion when prompted

### Clearing Multiple Tasks
- **Clear Completed** - Removes all completed tasks
- **Clear All** - Removes all tasks (with confirmation)

## 💾 Local Storage

All tasks are automatically saved to your browser's local storage. This means:
- ✅ Tasks persist when you close the browser
- ✅ Tasks persist when you restart your computer
- ✅ Tasks are stored locally (no server required)
- ✅ Each browser/device has separate storage

### View Storage in Browser
1. Open Developer Tools (F12 or Right-click → Inspect)
2. Go to **Application** tab
3. Look in **Local Storage** → Select your site
4. Find the key `todos`

### Export/Import Data

The app stores data in JSON format:
```json
[
  {
    "id": 1234567890,
    "text": "Buy groceries",
    "completed": false,
    "createdAt": "5/13/2026, 10:30:45 AM",
    "priority": "normal"
  }
]
```

## 🎨 Customization

### Change Color Scheme
Edit `style.css` and modify the gradient colors:
```css
body {
    background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
}
```

### Change Accent Color
Find the `#667eea` color in `style.css` and replace with your preferred color.

## 🌐 Browser Support

- ✅ Chrome/Chromium (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers

## 📊 Data Structure

Each task object contains:
```javascript
{
  id: number,           // Unique identifier (timestamp)
  text: string,         // Task description
  completed: boolean,   // Completion status
  createdAt: string,    // Creation timestamp
  priority: string      // Priority level
}
```

## 🔍 Tips & Tricks

1. **Quick Add** - Press Enter to add tasks without clicking the button
2. **Undo Delete** - Use browser back button if deleted accidentally
3. **Backup Data** - Export your tasks as JSON regularly
4. **Mobile First** - App is optimized for touch devices
5. **Dark Mode** - Check browser settings for system dark mode support

## ⚠️ Important Notes

- Local storage has a limit (~5-10MB per domain)
- Clearing browser data will delete your tasks
- Each browser/device stores data separately
- Tasks are stored in plaintext (no encryption)

## 🐛 Troubleshooting

### Tasks Not Saving?
1. Check if local storage is enabled
2. Ensure browser allows local storage
3. Check browser's privacy settings
4. Try a different browser

### Tasks Disappeared?
1. Check if you cleared browser cache
2. Verify local storage in DevTools
3. Try importing from backup if available

### Performance Issues?
1. Delete old completed tasks
2. Clear browser cache and cookies
3. Try a different browser

## 📝 License

Free to use and modify for personal or educational purposes.

## 🙋 Support

For issues or suggestions:
1. Check the browser console (F12) for errors
2. Verify local storage is enabled
3. Try resetting the browser cache
4. Test in a different browser

---

**Happy task managing! 🎉**

Made with ❤️ for productivity enthusiasts