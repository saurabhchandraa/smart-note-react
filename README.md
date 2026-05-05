# SmartNote React

SmartNote React is the TypeScript frontend for SmartNote, a full-stack note taking and vocabulary building application. It supports user registration, JWT-backed login, personal notes, vocabulary capture, Merriam-Webster powered word lookup, and PDF export for saved vocabulary.

Live app: https://smart-note-react.netlify.app/

Backend repository: https://github.com/saurabhchandraa/smart-note-backend

## Project Snapshot

SmartNote was built as a full-stack learning project to connect a React client with a secured Spring Boot backend and a MySQL database. The frontend is deployed on Netlify and communicates with the backend through AWS API Gateway.

## Features

- User registration and login flow
- JWT-based authenticated API calls
- Personal vocabulary builder
- Automatic dictionary/thesaurus lookup while adding words
- Editable meaning field before saving a word
- Saved vocabulary list with delete support
- PDF export for vocabulary entries
- Personal notepad with inline editing
- Responsive UI built with React Bootstrap and Material UI

## Screenshots

### Login

![Login page](https://raw.githubusercontent.com/saurabhchandraa/assets/main/smart-note1.png)

### Home

![Home page](https://raw.githubusercontent.com/saurabhchandraa/assets/main/smart-note2.png)

### Vocabulary Builder and Notepad

![Vocabulary builder and notepad](https://raw.githubusercontent.com/saurabhchandraa/assets/main/smart-note3.png)

### PDF Export

![Downloaded PDF](https://raw.githubusercontent.com/saurabhchandraa/assets/main/smart-note4.png)

## Tech Stack

- React 17
- TypeScript
- React Router
- Axios
- React Bootstrap
- Material UI
- jsPDF and jsPDF AutoTable
- Netlify
- AWS API Gateway

## Architecture

```text
React + TypeScript frontend
        |
        | HTTPS / JSON
        v
AWS API Gateway
        |
        v
Spring Boot REST API
        |
        v
MySQL / AWS RDS
```

## Key Frontend Modules

| Area | Files | Responsibility |
| --- | --- | --- |
| Routing | `src/App.tsx` | Routes home, login, signup, and profile views |
| Authentication | `src/services/AuthService.tsx` | Handles signup, login, and local user session storage |
| API client | `src/services/AppService.tsx` | Calls vocabulary and notepad endpoints with auth headers |
| Vocabulary builder | `src/components/VocabularyBuilder/` | Adds, displays, deletes, and exports vocabulary entries |
| Notepad | `src/components/Notepad/StickyNote.tsx` | Loads and updates the user's personal note |
| Navigation | `src/components/NavBar/` | Header and footer layout |

## Getting Started

### Prerequisites

- Node.js
- npm
- Running SmartNote backend, or access to the deployed API

### Installation

```bash
git clone https://github.com/saurabhchandraa/smart-note-react.git
cd smart-note-react
npm install
```

### Run Locally

```bash
npm start
```

The app runs at:

```text
http://localhost:3000
```

### Build

```bash
npm run build
```

### Test

```bash
npm test
```

## Deployment

The app is configured for Netlify. The `netlify.toml` file includes:

- API proxying for backend requests
- SPA fallback routing to `index.html`
- CORS headers for browser access

## What This Project Demonstrates

- Building a typed React application with reusable components
- Integrating a frontend with secured backend APIs
- Managing authenticated client-side API requests
- Using browser storage for session state
- Connecting third-party dictionary data to a user workflow
- Generating downloadable PDFs from application data
- Deploying a frontend separately from a backend service

## Modernization Ideas

This project was originally built as a learning/full-stack portfolio project. If revisiting it today, the next improvements would be:

- Move API base URLs and dictionary API keys into environment variables
- Upgrade React, React Router, TypeScript, and MUI versions
- Add form validation and stronger loading/error states
- Add unit and integration tests for authentication and vocabulary workflows
- Replace local storage session handling with a more secure auth strategy
- Add CI for build and test checks

## Related Repositories

- Backend: https://github.com/saurabhchandraa/smart-note-backend
- Asset repository: https://github.com/saurabhchandraa/assets

---

Documentation footnote: this README was created by Codex.
