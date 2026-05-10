# Lab 4 – Frontend CRUD & JWT Authentication
## Overview

In this laboratory exercise, the frontend application from the previous lab was extended with complete CRUD functionality for the entities Book, Author, and Country. The application communicates with the Spring Boot backend through REST APIs using Axios while following the repository pattern for data access and separation of concerns.

The frontend was developed using React, TypeScript, React Router, and Material UI.

## Implemented Functionalities
### JWT Authentication & Authorization

The application now supports:

* User registration
* User login
* JWT token storage and usage
* Route protection
* Role-based UI authorization
### Authentication Flow

After a successful login:

* the backend returns a JWT token
* the token is stored in localStorage
* Axios automatically attaches the token to every protected request through an interceptor
* the token is decoded inside the AuthProvider
* user roles are extracted from the JWT payload
### Protected Routes

A custom ProtectedRoute component was implemented to ensure that:

* unauthenticated users can only access the home page
* authenticated users can access protected pages

Protected routes include:

* /books
* /authors
* /countries
* /categoryStatistics
### Role-Based Authorization

The frontend additionally hides administrative functionalities depending on the logged-in user role.

#### USER role

Can only:

* view books
* view authors
* view countries
* access read-only pages
#### ADMINISTRATOR role

Can additionally:

* create entities
* edit entities
* delete entities

Administrative buttons and dialogs are conditionally rendered only for administrators.

## CRUD Operations
### Books CRUD

Implemented:

* list all books
* add new book
* edit existing book
* delete book
* ### Features
* Material UI tables
* dialog/modal forms for create and update operations
* delete confirmation dialog
* automatic refetch after every CRUD operation
### Components
AddBookDialog
EditBookDialog
DeleteBookDialog
### Custom Hook
useBooks

**The hook encapsulates:**

* fetching books
* create/update/delete operations
* loading state management
* automatic refresh after changes
### Authors CRUD

Implemented:

* list all authors
* add author
* edit author
* delete author
### Components
AddAuthorDialog
EditAuthorDialog
DeleteAuthorDialog
### Custom Hook
useAuthors
### Additional Logic

Author creation and editing support selecting a country through a dropdown populated from backend country data.

The application also correctly handles foreign key constraints when deleting authors that are referenced by books.

## Countries CRUD

Implemented:

* list all countries
* add country
* edit country
* delete country
### Components
* AddCountryDialog
* EditCountryDialog
* DeleteCountryDialog
### Custom Hook
useCountries
## Repository Pattern

All API communication was encapsulated inside repository files:

* bookRepository.ts
* authorRepository.ts
* countryRepository.ts
* userApi.ts

This approach improves:

* modularity
* maintainability
* separation of UI and API logic
* code reusability
## State Management & Refetching

Custom hooks were implemented for every entity:

* useBooks
* useAuthors
* useCountries

These hooks:

* manage loading state
* fetch data from the backend
* execute CRUD operations
* automatically refetch updated data after every modification

This ensures that the UI always remains synchronized with the backend state.

## Axios Configuration

A centralized Axios instance was configured with:

* backend base URL
* JWT interceptor
* automatic Authorization header attachment

Example:

* Authorization: Bearer <token>

* Environment variables were used for backend configuration:

* VITE_BASE_API_URL=http://localhost:8080/api
## UI Improvements

The frontend was extended with:

* reusable dialog components
* role-based conditional rendering
* improved table layouts
* protected navigation
* modular page structure
* loading states

### Material UI was used for:

* tables
* dialogs
* forms
* buttons
* layout components
## Technologies Used
### Frontend
* React
* TypeScript
* React Router
* Material UI
* Axios
### Backend Integration
* Spring Boot REST API
* JWT Authentication
* Spring Security
## Conclusion

The frontend application was successfully extended with:

* complete CRUD support for all required entities
* JWT authentication and authorization
* protected routes
* role-based access control
* reusable dialog-based UI components
* repository pattern architecture
* custom hooks for state and API management

The application now fully satisfies the requirements of Laboratory Exercise 4.