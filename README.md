# Notes App

A browser-based personal notes workspace built with HTML, CSS, and vanilla JavaScript. It provides a split-pane interface for creating, searching, editing, and deleting notes, with automatic persistence in the browser's `localStorage`.

**Project type:** Frontend web application  
**Domain:** Productivity / note-taking  
**Repository:** [AliShah1029384756/notes-app](https://github.com/AliShah1029384756/notes-app)  
**Live preview:** [Open Notes App](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/notes-app/blob/main/index.html)

---

## 1. Project Overview

Notes App is a lightweight, client-side note-taking application. Its interface separates the note list and search controls from the writing area. Notes are stored in the current browser, so the application does not require an application server or remote database for its implemented functionality.

The repository contains a small, direct implementation rather than a framework-based application.

## 2. Features

The following features are present in the inspected source code:

- **Create notes:** Use the plus button to create a blank note.
- **Edit notes:** Update a note's title and body in the editor.
- **Automatic saving:** Changes are saved after a 600 ms input debounce.
- **Persistent browser storage:** Notes are serialized as JSON under the `notes_app` localStorage key.
- **Search:** Filter notes by matching text in either the title or body.
- **Recent-update ordering:** The note list is sorted by `updatedAt`, newest first.
- **Delete with confirmation:** Deleting the active note requires browser confirmation.
- **Note previews:** The list displays a title, a short body preview, and a formatted update date.
- **Character count:** The editor displays the current body length.
- **Save feedback:** The editor shows a saved date or a “Saved just now” message.
- **Automatic reopening:** On startup, the first stored note is opened when notes exist.

## 3. Technology and Tools

| Area | Technology | Evidence / role |
|---|---|---|
| Structure | HTML5 | `index.html` defines the page and editor controls. |
| Styling | CSS3 | `style.css` and the page's embedded styles define the interface. |
| Application logic | Vanilla JavaScript | `app.js` manages notes, rendering, search, editing and deletion. |
| Persistence | Browser localStorage API | Stores the notes array as JSON using the `notes_app` key. |
| Browser UI | DOM APIs and event listeners | Handles input, click events, rendering and confirmation. |
| Typography | Google Fonts (Syne, Inter) | Fonts are linked from Google Fonts in `index.html`. |
| Hosting/preview | HTML Preview service link | README provides an HTML Preview URL; this is not evidence of a dedicated production deployment. |

**Not present in the inspected repository:** a JavaScript framework, backend service, remote database, authentication system, package manifest, build tool, automated test suite, or CI/CD configuration.

No specific IDE or editor is identified by the repository files.

## 4. How It Works

### Data model

Each note is represented by an object with these fields:

- `id`: timestamp-based identifier.
- `title`: note title.
- `body`: note text.
- `createdAt`: creation timestamp.
- `updatedAt`: most recent save timestamp.

The complete array is read from and written to browser localStorage.

### Main application flow

1. The application loads the saved notes array from localStorage.
2. The note list is rendered and sorted by most recent update.
3. Selecting a note loads its title and body into the editor.
4. Creating a note adds a new blank note and opens it.
5. Typing updates the character count and schedules an automatic save.
6. After the debounce period, the active note is updated and the full array is saved.
7. Search filters the visible list by title or body.
8. Deleting the active note removes it from the array after confirmation.

### Architecture

This is a single-page, browser-only application. The HTML provides the interface, CSS controls presentation, and JavaScript owns application state and local persistence. There is no client-server data flow in the implemented version.

## 5. Repository Structure

```text
notes-app/
├── index.html   # Page structure, app shell and embedded hero styles
├── style.css    # Notes workspace and editor styling
├── app.js       # Note state, rendering, search and persistence
└── README.md    # Project documentation
```

## 6. Run Locally

No installation or build step is required.

1. Download or clone this repository.
2. Open `index.html` in a modern web browser.
3. Create a note using the plus button.
4. Enter a title and body; changes are saved automatically.
5. Search, reopen or delete notes using the sidebar.

The application requires browser JavaScript and localStorage to be enabled. Data is stored per browser and origin.

## 7. Data, Privacy and Limitations

- Notes are stored in the browser's localStorage on the device/profile and origin being used.
- There is no account, sign-in, cloud synchronization, sharing, or server-side backup.
- Clearing browser site data can remove locally stored notes.
- Notes do not automatically transfer between browsers or devices.
- There is no import/export or recovery mechanism in the current implementation.
- The source renders note titles and previews through `innerHTML`. User-entered content is therefore inserted as HTML rather than consistently rendered as plain text; this should be treated as a security and robustness issue before using the app with untrusted content.
- Saving is debounced. Switching notes or deleting a note while a save timer is pending is not explicitly handled, so pending edits may not be committed to the intended note in every interaction sequence.
- The layout uses a fixed-width sidebar and nested full-viewport sizing. Narrow-screen and small-height behavior should be tested on real mobile browsers before claiming responsive readiness.
- Empty titles are allowed and displayed as “Untitled” in the list.

These are observations from source inspection, not claims that the issues have been reproduced in runtime testing.

## 8. Quality and Verification Status

**Review performed:** Static inspection of `index.html`, `style.css`, and `app.js`.

The repository does not include automated tests. No browser-based functional, accessibility, security, or cross-device test run is claimed in this documentation.

Recommended manual verification before presenting the app as production-ready:

- Create multiple notes and confirm persistence after reload.
- Edit a note, immediately switch to another note, and verify the first note's latest changes.
- Search by title and body, including empty and mixed-case queries.
- Delete a note and test the cancel and confirm paths.
- Test long titles, long bodies, special characters and HTML-like text.
- Test narrow mobile widths, landscape orientation and small screens.
- Test behavior when localStorage is unavailable or full.

## 9. Learning Outcomes

This project demonstrates practice with:

- DOM selection, updates and event handling.
- Managing a collection of JavaScript objects.
- Basic CRUD workflows.
- Browser localStorage and JSON serialization.
- Search filtering and sorting.
- Debounced input handling.
- Building a split-pane editor interface.

## 10. Potential Next Improvements

These are recommendations, not implemented features:

1. Render user content safely as text and avoid unsafe HTML interpolation.
2. Make pending-save handling reliable when changing or deleting the active note.
3. Add export/import and a clear backup workflow.
4. Improve mobile layout and touch usability.
5. Add empty-state, storage-error and save-failure handling.
6. Add note pinning, tags or categories only if they fit the intended scope.
7. Add focused manual or automated tests for CRUD, search and persistence.
8. Consider accessibility improvements such as stronger focus indicators, labels and keyboard navigation.

## 11. Ownership and Credits

The GitHub repository is maintained under the account `AliShah1029384756`. The inspected repository does not identify third-party code credits or include a license file. Do not assume that the project is licensed for unrestricted reuse until a license is added or confirmed.

---

*Documentation reflects the repository source inspected at the time of this update. Re-check implementation details when the application changes.*
