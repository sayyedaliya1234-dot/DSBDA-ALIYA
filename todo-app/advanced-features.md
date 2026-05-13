# Advanced Features Guide

## 📌 For Developers

This guide explains how to use and extend the To-Do application.

## 🔧 JavaScript API

The application exposes a global `app` object with the following methods:

### Core Methods

#### `app.addTodo()`
Adds a new task from the input field.
```javascript
app.addTodo();
```

#### `app.toggleTodo(id)`
Marks a task as complete/incomplete.
```javascript
app.toggleTodo(1234567890);
```

#### `app.deleteTodo(id)`
Deletes a specific task.
```javascript
app.deleteTodo(1234567890);
```

#### `app.clearCompleted()`
Removes all completed tasks.
```javascript
app.clearCompleted();
```

#### `app.clearAll()`
Removes all tasks.
```javascript
app.clearAll();
```

### Data Management

#### `app.saveToStorage()`
Manually saves tasks to local storage.
```javascript
app.saveToStorage();
```

#### `app.loadFromStorage()`
Loads tasks from local storage.
```javascript
app.loadFromStorage();
```

#### `app.exportData()`
Exports all tasks as a JSON file.
```javascript
app.exportData();
```

#### `app.importData(jsonString)`
Imports tasks from JSON.
```javascript
const jsonData = '[{"id":123, "text":"Task", "completed":false}]';
app.importData(jsonData);
```

### Query Methods

#### `app.getFilteredTodos()`
Returns filtered tasks based on current filter.
```javascript
const filtered = app.getFilteredTodos();
```

#### `app.todos`
Access all tasks directly.
```javascript
console.log(app.todos);
```

## 💡 Extension Ideas

### 1. Add Due Dates
```javascript
const todo = {
    id: Date.now(),
    text: 'Buy groceries',
    completed: false,
    createdAt: new Date().toLocaleString(),
    dueDate: '2026-05-20',  // NEW
    priority: 'high'         // NEW
};
```

### 2. Add Categories/Tags
```javascript
const todo = {
    id: Date.now(),
    text: 'Buy groceries',
    completed: false,
    createdAt: new Date().toLocaleString(),
    category: 'shopping',    // NEW
    tags: ['urgent', 'work'] // NEW
};
```

### 3. Add Cloud Sync
```javascript
async function syncToServer() {
    const response = await fetch('/api/todos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(app.todos)
    });
    return response.json();
}
```

### 4. Add Notifications
```javascript
function notifyTask(task) {
    if ('Notification' in window) {
        new Notification('Task Added', {
            body: task.text,
            icon: '📝'
        });
    }
}
```

### 5. Add Search/Filter
```javascript
function searchTodos(query) {
    return app.todos.filter(todo => 
        todo.text.toLowerCase().includes(query.toLowerCase())
    );
}
```

### 6. Add Sorting
```javascript
function sortTodos(type) {
    if (type === 'date') {
        return app.todos.sort((a, b) => 
            new Date(b.createdAt) - new Date(a.createdAt)
        );
    }
}
```

### 7. Add Backend Integration
```javascript
async function saveTodoToServer(todo) {
    const response = await fetch('/api/todos', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(todo)
    });
    return response.json();
}
```

## 🎨 CSS Customization

### Change Theme Colors
```css
:root {
    --primary-color: #667eea;
    --secondary-color: #764ba2;
    --danger-color: #ff6b6b;
    --success-color: #51cf66;
}
```

### Add Dark Mode
```css
@media (prefers-color-scheme: dark) {
    body {
        background: #1a1a1a;
        color: #ffffff;
    }
    .container {
        background: #2d2d2d;
    }
}
```

## 🔐 Security Considerations

1. **Input Validation** - Always escape user input
2. **XSS Prevention** - Use textContent instead of innerHTML when possible
3. **Local Storage Security** - Don't store sensitive data
4. **CSRF Protection** - Use tokens for server requests

## 📊 Performance Tips

1. Limit stored tasks (~1000 max recommended)
2. Clear old completed tasks regularly
3. Use event delegation for dynamic elements
4. Debounce frequent operations

## 🧪 Testing

### Test in Console
```javascript
// Add sample data
app.todos = [
    { id: 1, text: 'Test 1', completed: false, createdAt: new Date().toLocaleString() },
    { id: 2, text: 'Test 2', completed: true, createdAt: new Date().toLocaleString() }
];
app.render();

// Check storage
console.log(JSON.parse(localStorage.getItem('todos')));

// Get stats
console.log('Total:', app.todos.length);
console.log('Completed:', app.todos.filter(t => t.completed).length);
```

## 🚀 Deployment

### GitHub Pages
1. Push to GitHub repository
2. Enable GitHub Pages in settings
3. Access at `https://username.github.io/repo-name`

### Netlify
1. Connect GitHub repo
2. Build command: (leave empty)
3. Publish directory: root

### Firebase Hosting
```bash
npm install -g firebase-tools
firebase init hosting
firebase deploy
```

## 📚 Resources

- MDN Local Storage: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
- Web API: https://developer.mozilla.org/en-US/docs/Web/API
- HTML5 Features: https://html5.org/

---

**Happy coding! 🎉**