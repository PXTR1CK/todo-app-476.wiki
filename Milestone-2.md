## Date
February 27, 2026

## Work Completed
- Designed relational schema for Users and Tasks tables
- Defined primary keys and foreign key relationship (Users 1 → Many Tasks)
- Added constraints (NOT NULL, UNIQUE, ENUM values)
- Created database in MySQL Workbench
- Inserted sample test data

## Technical Decisions
- Used InnoDB engine to support foreign keys and referential integrity
- Used ENUM for status and priority to restrict allowed values
- Added ON DELETE CASCADE to maintain data consistency

## Task Assignments
- Patrick: Database schema + ER diagram + MySQL setup
- Jeremy: Backend skeleton setup
- Ryan: Frontend refinement and integration planning

## Blockers
- Initial MySQL connection issues due to environment variable loading.
- Resolved by correcting .env file location and path handling in server.

## Status
Database successfully created and tested.
Backend connection to MySQL verified.

## System Architecture

The TaskFlow application follows a standard three-tier architecture:

1. Front-End (Next.js)
   - Handles UI rendering and user interactions.
   - Sends HTTP requests to backend API endpoints.

2. Back-End (Node.js + Express)
   - Handles routing and server-side logic.
   - Connects to MySQL database.
   - Provides REST API endpoints.

3. Database (MySQL)
   - Stores Users and Tasks.
   - Enforces referential integrity through foreign keys.
   - Uses constraints to ensure data validity.

## Data Flow
User → Frontend → Backend API → MySQL → Backend → Frontend → User