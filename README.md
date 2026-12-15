# kaam

A simple to-do list app ("kaam" = work/task): a Create React App frontend
with an optional Electron shell. Todos are stored in the browser's
`localStorage`, so they persist across reloads.

## Features

- Add todos from the input box (button or Enter key)
- Check/uncheck todos (completed items are struck through)
- "Clear Todo's" removes completed todos; a counter shows how many remain
- Persistence in `localStorage` (`todoApp.todos`)
- Optional Electron window (`electron/main.js`) that loads the dev server
  at `http://localhost:3000`

## Quick start

This is a react-scripts 4-era project; Node 16 is recommended.

```bash
git clone https://github.com/nkitan/kaam
cd kaam
npm install
npm start        # Dev server at http://localhost:3000
```

For the Electron shell (starts the dev server, then opens the Electron
window — see `electron:start` in `package.json`):

```bash
npm run electron:start
```

## Usage

1. Type a task in the input box and press **Add Todo** (or Enter).
2. Click a todo's checkbox to mark it complete/incomplete.
3. Press **Clear Todo's** to drop all completed todos.
4. The "<n> left" counter shows how many todos are still open.

## Project structure

```
public/              # CRA HTML shell, icons, manifest
src/
├── index.js         # React entry point
├── App.js           # Todo state, localStorage sync, add/clear logic
├── Todo.js          # Single todo row (checkbox + label)
├── TodoList.js      # Renders the todo list
├── App.css / Todo.css
electron/
└── main.js          # Electron main process (loads localhost:3000)
scripts/
└── sarik.sh         # Legacy one-off cleanup script (unreferenced)
package.json         # CRA + Electron dependencies and scripts
```

## Development

```bash
npm test         # CRA/Jest test runner (watch mode)
npm run build    # Production build into build/
bash -n scripts/sarik.sh   # Syntax-check only — do not run it casually
```

react-scripts 4 (webpack 4) predates OpenSSL 3: on Node 17+ the build
needs `NODE_OPTIONS=--openssl-legacy-provider npm run build`, or use
Node 16 as recommended above.

(Originally bootstrapped with Create React App.)

## License

MIT — see [LICENSE](LICENSE).
