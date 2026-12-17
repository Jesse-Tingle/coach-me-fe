# Coach Me | Frontend

A collaborative full-stack coaching platform designed to help
coaches manage client relationships, organize coaching sessions,
and monitor individual goals and progress.

This repository contains the React frontend developed as part
of Lambda School Labs (now BloomTech).

[Backend Repository](https://github.com/Jesse-Tingle/coach-me-be) ·
[Original Frontend Repository](https://github.com/BloomTech-Labs/coach-me-fe) ·
[Contributors](https://github.com/BloomTech-Labs/coach-me-fe/graphs/contributors)

---

## Overview

Coach Me provides a centralized interface for coaches and
clients to manage their coaching relationships, communicate,
and track progress toward individual goals.

The frontend was developed using React, Redux, React Router,
and Axios, with a separate RESTful API built using Node.js,
Express, and PostgreSQL.

The project provided experience developing software in a
collaborative environment, working across application layers,
and translating UX feedback into interface improvements.

## My Contributions

As a full-stack developer on the Coach Me team, I contributed
to frontend development, API integration, database modeling,
and backend functionality.

### Frontend Development

- Developed client search form components.
- Implemented client list rendering within the search interface.
- Contributed to client search functionality and API integration.
- Refined dashboard layouts, spacing, and component styling.
- Updated landing page styling based on UX feedback.
- Collaborated with other developers through feature branches
  and Git-based workflows.

### Backend Development

- Implemented REST API endpoints for client goal management.
- Developed query-based client search functionality.
- Created database tables and seed data for client conditions.
- Addressed issues with coach endpoints and development data.

### Selected Frontend Contributions

| Contribution | Source |
|---|---|
| Landing page updates following UX feedback | [View commit](https://github.com/Jesse-Tingle/coach-me-fe/commit/c5e1715fa181a8d8d801fff44c6347c8a5a1e95f) |
| Client search development | [View commit](https://github.com/Jesse-Tingle/coach-me-fe/commit/ec1d639663ea4c61ba8c5071f783ae8cdbbb6160) |
| Search form implementation | [View commit](https://github.com/Jesse-Tingle/coach-me-fe/commit/497619cc21775d838b048b98f7f74651ac8a1f5e) |
| Dashboard styling improvements | [View commit](https://github.com/Jesse-Tingle/coach-me-fe/commit/6b0b4ec3020aed1c1aaf88617f483764444ce10e) |
| Client list rendering | [View commit](https://github.com/Jesse-Tingle/coach-me-fe/commit/2fd48662a84f0f8d6203797c770154d924430510) |

[View my frontend commit history](https://github.com/Jesse-Tingle/coach-me-fe/commits/master/?author=Jesse-Tingle)

---

## Features

### Coach Dashboard

- Client management interface
- Client search functionality
- Dashboard navigation
- Coaching notifications
- Resource center
- Messaging interface

### Client Experience

- Account registration
- Multi-step profile creation
- Client authentication
- Health metrics interface
- Coaching communication

### User Interface

- Reusable React components
- Client-side routing
- Form handling and validation
- Shared application state
- Side drawer navigation
- API integration

---

## Technology Stack

| Category | Technologies |
|---|---|
| Language | JavaScript |
| Frontend | React 16 |
| State Management | Redux, Redux Thunk, React Context |
| Routing | React Router |
| API Integration | Axios |
| Styling | CSS, Sass |
| UI Libraries | Material UI, Ant Design |
| Forms and Validation | Formik, Yup |
| Data Visualization | Chart.js, React Chart.js |
| Communication | Twilio Chat, Socket.IO Client |
| Testing Tools | Jest, Cypress |
| Development Tools | Git, GitHub, npm, Create React App |

---

## Application Architecture

The frontend organizes application functionality into React
components, shared state management, routing, and API utilities.

```mermaid
flowchart TD
    A[User] --> B[React Application]
    B --> C[React Router]
    C --> D[Coach Dashboard]
    C --> E[Client Interface]
    C --> F[Authentication]
    D --> G[Redux Store]
    E --> G
    D --> H[Axios API Client]
    E --> H
    F --> H
    H --> I[Express REST API]
    I --> J[(PostgreSQL)]
```

This diagram illustrates the application's primary components and
their relationships at a high level.

## Project Structure

```text
coach-me-fe/
├── .github/
├── public/
├── src/
│   ├── Routes/
│   │   └── Routes.js
│   ├── components/
│   │   ├── _global/
│   │   ├── dashboard/
│   │   ├── footer/
│   │   ├── login/
│   │   ├── navigation/
│   │   ├── register/
│   │   ├── sidedrawer/
│   │   ├── splash_page/
│   │   └── video_call/
│   ├── redux/
│   ├── sass/
│   ├── utils/
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── store.js
├── .env.example
├── .node-version
├── cypress.json
├── package.json
└── README.md
```

---

## Getting Started

### Prerequisites

- Node.js
- npm
- Git
- A configured Coach Me backend API

This application was originally developed in 2020 and uses
legacy dependencies. Compatibility with current runtime and
dependency versions has not been verified.

Refer to the repository's `.node-version` file for the
originally specified Node.js version.

### 1. Clone the repository

```bash
git clone https://github.com/Jesse-Tingle/coach-me-fe.git
cd coach-me-fe
```

### 2. Install dependencies

```bash
npm install
```

### 3. Configure environment variables

Create a local environment file using the provided example.

```bash
cp .env.example .env
```

The example configuration includes the following variables.

| Variable | Description |
|---|---|
| REACT_APP_BACKEND | Backend API base URL |
| VIDEO_SOCKET_SERVER | Video socket server configuration |

Additional configuration may be required for third-party
services and communication features.

Do not include private credentials or server-side secrets in
frontend environment variables.

### 4. Configure the backend

The frontend communicates with a separate Express REST API.

Follow the installation and database configuration instructions
in the [Coach Me backend repository](https://github.com/Jesse-Tingle/coach-me-be).

### 5. Start the development server

```bash
npm start
```

The default Create React App development address is:

```text
http://localhost:3000
```

---

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the development server |
| `npm run build` | Generate a production build |
| `npm test` | Run the configured React test command with coverage |
| `npm run cypress` | Open the Cypress test runner |
| `npm run coverage` | Run the project's coverage script |

---

## Application Routing

React Router manages navigation between application views.
Custom route components are used for selected protected pages.

### Selected Routes

| Route | Purpose |
|---|---|
| `/coach-register` | Coach registration |
| `/coach-login` | Coach authentication |
| `/client-login` | Client authentication |
| `/dashboard` | Coach dashboard |
| `/search-clients` | Client search |
| `/coach-notifications` | Coach notifications |
| `/coach-resource-center` | Coaching resources |
| `/coach-messages` | Coach messaging |
| `/createAccount` | Client account creation |
| `/metrics` | Health metrics |
| `/chat` | Video communication |
| `/password-reset` | Password reset interface |

### Routing Resources

- [Application Routes](./src/Routes/Routes.js)
- [Private Route Component](./src/utils/PrivateRoute.js)
- [Private Coach Route Component](./src/utils/PrivateCoachRoute.js)

---

## State Management

The application combines Redux and React Context to manage
shared application state and interface behavior.

### Redux

- Centralized application store
- Reducer-based state updates
- Asynchronous actions through Redux Thunk

### React Context

- Shared interface state
- Navigation drawer visibility
- Component-level access to shared UI behavior

### State Management Resources

- [Redux Store](./src/store.js)
- [Redux Directory](./src/redux)
- [Application Entry Component](./src/App.js)
- [Context Utilities](./src/utils/context)

---

## API Integration

The frontend communicates with the Coach Me REST API through
Axios-based HTTP clients.

The application includes utilities for configuring API base URLs
and sending credentialed requests.

### API Resources

- [API Client](./src/utils/api.js)
- [Credentialed Axios Client](./src/utils/axiosWithCred.js)
- [Backend Documentation](https://github.com/Jesse-Tingle/coach-me-be)

---

## Testing

The repository includes testing dependencies and configuration
for React Scripts and Cypress.

### React Test Runner

```bash
npm test
```

### Cypress

```bash
npm run cypress
```

### Production Build

```bash
npm run build
```

Current test coverage, build compatibility, and test results
have not been independently verified.

---

## Engineering Experience

This project provided practical experience with:

- Collaborative frontend development
- Component-based application architecture
- Client-side routing and navigation
- Shared application state management
- REST API consumption
- Search interface development
- Form handling and validation
- Translating UX feedback into interface improvements
- Coordinating frontend and backend functionality
- Git-based collaboration and feature branching

---

## Project Status

Coach Me is a historical collaborative educational project
originally developed through Lambda School Labs.

This fork is maintained as a portfolio reference documenting
my individual contributions and collaborative development
experience.

The application uses legacy dependencies and integrations.
Dependency modernization, configuration updates, testing, and
security review would be required before production use.

Current deployment availability and complete application
functionality have not been verified.

---

## Team and Attribution

Coach Me was developed collaboratively by students participating
in Lambda School Labs, now known as BloomTech.

This repository is a personal fork of the original team's
frontend repository.

### Development Team

- [Brian Taveras](https://github.com/brianetaveras)
- [Joshua Burleson](https://github.com/Joshua-Burleson)
- [Joshua Humprey](https://github.com/Humphreyj)
- [Trey McGarity](https://github.com/TreyMcGarity)
- [Jesse Tingle](https://github.com/Jesse-Tingle)

### Previous Contributors

- [Isaiah Francois](https://github.com/FrancoisCoding)
- [Nick Ballenger](https://github.com/Nick-Ballenger)
- [Pat Palmerston](https://github.com/patpalmerston)
- [Josh Gorton](https://github.com/jjgorton)
- [Darren Richardson](https://github.com/AntonioUniverse)
- [Mason Karsevar](https://github.com/Karsevar)
- [Jenny Li](https://github.com/jli226)

### Additional Resources

- [Original Frontend Repository](https://github.com/BloomTech-Labs/coach-me-fe)
- [Full Contributor History](https://github.com/BloomTech-Labs/coach-me-fe/graphs/contributors)
- [Backend Repository](https://github.com/Jesse-Tingle/coach-me-be)
- [Code of Conduct](./CODE_OF_CONDUCT.md)

## License

This project is distributed under the [MIT License](./LICENSE).
