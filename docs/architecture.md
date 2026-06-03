# Architecture

BeatMate is split into three main parts:

1. Frontend application
2. Backend API
3. MongoDB database

## Frontend

The frontend is an Angular application deployed on Vercel.

It includes:

- Public authentication screens
- User pages
- Admin pages
- Reusable UI components
- Festival search and calendar views
- Timetable creation and editing flows
- Live timetable tracking
- Interactive map views

## Backend

The backend is a Node.js and Express API deployed on Render.

It is responsible for:

- Authentication
- User management
- Festival CRUD operations
- Timetable persistence
- Admin-only endpoints
- Usage analytics
- MongoDB communication

## Database

MongoDB stores:

- Users
- Festivals
- Festival slots
- User timetables
- Aggregated usage data

## Deployment

- Vercel serves the Angular frontend.
- Render runs the backend API.
- MongoDB Atlas hosts the database.

The public app communicates with the backend API, while the backend connects to MongoDB through private environment variables.

## Source Code

The source code repositories are private. This public repository documents the product and links to the live demo without exposing implementation details or secrets.
