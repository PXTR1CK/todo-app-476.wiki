# Milestone 3 Reflection

## Date
April 06, 2026

## Work Completed
- Integrated frontend, backend, and MySQL database
- Implemented full CRUD functionality for tasks
- Connected frontend UI to backend API endpoints
- Added user authentication (register, login, logout)
- Ensured tasks are user-specific
- Implemented server-side validation for inputs
- Added task completion feature directly from task list
- Tested full workflow end-to-end

## Major Technical Decisions
- Used Next.js for frontend due to component-based structure and routing
- Used Node.js with Express for backend API development
- Used MySQL for relational database storage
- Implemented user-specific task ownership using user_id filtering

## Challenges Encountered
- Initial Tailwind configuration conflicts caused UI issues
- Backend environment variables were not loading correctly
- MySQL connection issues due to incorrect credentials
- "Unexpected token '<'" error caused by backend crashes
- Ensuring tasks were properly filtered by user_id

## Solutions
- Cleaned Tailwind setup and standardized configuration
- Fixed .env loading using explicit path handling
- Installed required dependencies (bcrypt)
- Debugged backend routes and ensured correct JSON responses
- Added user_id header handling to backend controllers

## Contribution Summary
- Patrick: Frontend implementation, database schema, backend integration
- Jeremy: Backend structure, API routes, database queries
- Ryan: Project coordination, documentation, testing, demo preparation

## Final Status
The system is fully functional and supports complete end-to-end workflow. All core requirements have been implemented and tested.

# Architecture Overview

## System Design

The TaskFlow application follows a three-tier architecture:

### 1. Frontend
- Built using Next.js
- Handles UI rendering and user interactions
- Sends HTTP requests to backend API

### 2. Backend
- Built using Node.js and Express
- Handles routing, validation, and business logic
- Communicates with MySQL database

### 3. Database
- MySQL relational database
- Stores Users and Tasks
- Enforces data integrity through constraints

## Data Flow

User → Frontend → Backend → Database → Backend → Frontend → User

## Key Design Choices

- REST API structure for scalability
- Separation of concerns (UI vs logic vs data)
- Use of foreign keys for relational integrity
- Use of ENUM types to restrict valid values

# Activity Log

## Database Setup
- Designed Users and Tasks tables
- Defined primary keys and foreign keys
- Implemented schema in MySQL Workbench
- Inserted test data

## Backend Setup
- Created Express server structure
- Added routes and controllers
- Connected backend to MySQL
- Tested API endpoints

## Frontend Integration
- Connected frontend pages to backend API
- Replaced mock data with real data
- Implemented fetch requests for tasks

## Full Integration
- Completed full CRUD functionality
- Ensured tasks are user-specific
- Added validation and error handling

## Final Testing & Demo
- Tested all features manually
- Fixed bugs and edge cases
- Prepared testing report and demo video