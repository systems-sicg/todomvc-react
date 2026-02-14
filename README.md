# TodoMVC React Application

A complete TodoMVC implementation in React, perfect for testing Claude Code capabilities.

## Setup

```bash
npm install
npm start
```

The app will run on http://localhost:3000

## Features

- ✅ Add new todos
- ✅ Mark todos as complete/incomplete
- ✅ Edit todos (double-click)
- ✅ Delete todos
- ✅ Filter by All/Active/Completed
- ✅ Clear completed todos
- ✅ Toggle all todos
- ✅ Item counter

## Testing Claude Code

Here are some tasks you can try with Claude Code:

### Beginner Tasks
1. **Bug Fix**: "There's a bug - when I press Enter while editing, it doesn't save. Fix it."
2. **Style Change**: "Change the primary color from red to blue"
3. **Add Feature**: "Add a button to delete all todos at once"

### Intermediate Tasks
4. **Persistence**: "Add localStorage so todos persist after page refresh"
5. **Validation**: "Don't allow empty todos or duplicate todo text"
6. **Search**: "Add a search box to filter todos by text"
7. **Timestamps**: "Show when each todo was created"

### Advanced Tasks
8. **TypeScript**: "Convert this entire project to TypeScript"
9. **Tests**: "Add Jest tests for all major functionality"
10. **Drag & Drop**: "Add drag-and-drop to reorder todos"
11. **Categories**: "Add a category/tag system for organizing todos"
12. **Due Dates**: "Add due dates with date picker and visual indicators"

### Refactoring Tasks
13. **Component Split**: "Break App.js into smaller components (Header, TodoList, TodoItem, Footer)"
14. **Custom Hooks**: "Extract state management into custom hooks"
15. **Performance**: "Optimize re-renders with React.memo and useCallback"

### Code Quality
16. **Documentation**: "Add JSDoc comments to all functions"
17. **Accessibility**: "Improve accessibility with proper ARIA labels"
18. **Error Handling**: "Add proper error boundaries"

## Current Known Issues

- Editing requires blur to save (Enter key doesn't work) - try fixing this!
- No persistence across sessions
- No input validation
- No animations

## Project Structure

```
todomvc-react/
├── public/
│   └── index.html
├── src/
│   ├── App.js          # Main component with all logic
│   ├── App.css         # TodoMVC styles
│   ├── index.js        # Entry point
│   └── index.css       # Global styles
├── package.json
└── README.md
```

## How to Use with Claude Code

1. Install Claude Code: `npm install -g @anthropic-ai/claude-code`
2. Navigate to this directory: `cd todomvc-react`
3. Run Claude Code: `claude-code`
4. Give it a task from the list above!

Example prompts:
- "Add localStorage persistence"
- "Fix the Enter key bug when editing"
- "Convert to TypeScript"
- "Add tests with Jest"
- "Break this into smaller components"

## Tips for Best Results

- Be specific about what you want
- Reference specific files or functions
- Ask for explanations if you want to learn
- Request tests to verify functionality
- Ask for incremental changes rather than complete rewrites
