# Project Progress – Frontend Implementation (React + TypeScript)
##  Overview

In this phase of the project, a complete UI application was developed using React with TypeScript to interact with the previously implemented Library Backend API.

The frontend follows a modular and scalable structure, implements authentication using JWT, and supports all required READ operations for books, authors, and countries.

##  Project Setup
* Initialized React project using Vite + TypeScript
* Installed required libraries:
* react-router-dom (routing)
* axios (API communication)
* @mui/material (UI components)
* Organized project into a clean folder structure:
* api/types → TypeScript interfaces
* axios → Axios configuration
* repositories → API abstraction layer
* hooks → custom hooks
* ui/components → shared UI components
* ui/pages → application pages
##  Routing Implementation

Implemented routing using React Router with the following routes:

* / → Home page
* /books → List of books
* /books/:id → Book details
* /authors → List of authors
* /authors/:id → Author details
* /countries → List of countries
* /countries/:id → Country details
* /login → Login page
* /register → Register page

A shared Layout component was used to provide consistent UI across all routes.

##  API Communication (Repository Pattern)

All API calls are encapsulated in repository files:

* bookRepository
* authorRepository
* countryRepository
* authRepository

This approach separates business logic from UI components and improves maintainability.

##  Custom Hooks

Implemented custom hooks to manage data fetching and state:

* useBooks
* useAuthors
* useCountries

### Each hook:

* Calls the corresponding repository
* Stores data using useState
* Fetches data using useEffect

This keeps components clean and reusable.

##  UI Implementation

UI was built using Material UI (MUI) components:

* Tables for listing data
* Cards for homepage navigation
* Forms for login and registration
* Layout components (Header, Container)

### Each entity (Books, Authors, Countries) has:

* A list view
* A details view (/:id)

Rows in tables are clickable and navigate to details pages.

 ## Authentication (JWT)
* Login Flow
* User submits username and password
* Backend returns JWT token
* Token is stored in localStorage
* Request Handling

### Axios interceptor automatically attaches:

* Authorization: Bearer <token>
* Protected Routes
* Implemented ProtectedRoute component
* Redirects unauthenticated users to /login
* Logout
* Token is removed from localStorage
* User is redirected to login page
 ## Shared Components
* Header
* Navigation between pages
* Conditional rendering based on authentication
* Layout
* Wraps all pages
* Provides consistent spacing and structure
 ## UI Improvements
* Replaced default Vite styles with custom minimal styling
* Implemented a green color theme
* Added spacing, shadows, and responsive layout
* Improved homepage with card-based navigation
 ## Completed Requirements

* ✔ React application using TypeScript
* ✔ Routing with react-router-dom
* ✔ Integration with backend API using Axios
* ✔ Repository pattern implementation
* ✔ Custom hooks for data handling
* ✔ READ operations for all entities
* ✔ Details pages (/:id) for all entities
* ✔ JWT authentication (login + register)
* ✔ Protected routes
* ✔ Modular and reusable components
