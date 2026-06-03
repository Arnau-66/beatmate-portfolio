<p align="center">
  <img src="assets/brand/beatmate-logo-background.png" alt="BeatMate logo" width="420">
</p>

# BeatMate Portfolio

BeatMate is a festival timetable planning app designed to help users discover festivals, create personal schedules, and follow live performances during multi-day events.

This repository is a public showcase for the private full-stack project. It does not include the source code, environment variables, credentials, or private backend configuration.

## Live Demo

- App: https://beatmate-nine.vercel.app/
- Source code: private

## What BeatMate Does

BeatMate focuses on a simple problem: festival lineups are dense, multi-day schedules are hard to follow, and users need a clear way to decide what to see next.

The app provides separate experiences for users and administrators.

### User Experience

- Browse available festivals.
- Create personal timetables from festival lineups.
- Edit or delete saved timetables.
- Track live performances during active festivals.
- See past, current, upcoming, and overlapping sets.
- View saved festivals in a custom calendar.
- Open festival information from the timetable viewer.

### Admin Experience

- Create, edit, and delete festivals.
- Import festival data from JSON files.
- Review imported data before saving it.
- Monitor currently active festivals.
- Visualize festival locations on an interactive map.
- Review global app statistics and usage insights.
- Manage multi-day festival sessions grouped by day and stage.

## Tech Stack

- Frontend: Angular
- Backend: Node.js and Express
- Database: MongoDB
- Frontend hosting: Vercel
- Backend hosting: Render
- Database hosting: MongoDB Atlas

## Project Goals

BeatMate was built as a learning and portfolio project with a product-oriented mindset. The goal is to practice real full-stack workflows while building something that could grow into a useful product.

The project focuses on:

- Clean project structure.
- Reusable components.
- Responsive layouts.
- API integration.
- Authentication and role-based areas.
- Admin workflows.
- Data validation.
- Practical UX decisions.
- Incremental refactoring.
- Test coverage for important behavior.

## Repository Purpose

This public repository exists to:

- Explain the product idea.
- Document the main features.
- Share the live demo.
- Show screenshots and project progress.
- Present the architecture at a high level.
- Track future improvements.

## Screenshots

### Login

![BeatMate login screen](assets/screenshots/login.png)

### User Home

Festival discovery, live events, search filters, and the selected festival viewer.

![BeatMate user home](assets/screenshots/user-home.png)

### User Timetables

Saved timetables, editable plans, and a timeline viewer for selected festival sets.

![BeatMate user timetables](assets/screenshots/user-timetables.png)

### Live Timetable Tracking

Live set detection, current progress, upcoming sets, and overlap warnings.

![BeatMate live timetable viewer](assets/screenshots/user-live-timetable-viewer.png)

### User Calendar

Personal festival calendar with user statistics and selected festival details.

![BeatMate user calendar](assets/screenshots/user-calendar.png)

### Admin Dashboard

Festival CRUD, global statistics, usage activity, and map-based festival monitoring.

![BeatMate admin dashboard](assets/screenshots/admin-dashboard.png)

### Admin Calendar And Map

Admin calendar view with festival status, map markers, and selected festival details.

![BeatMate admin calendar and map](assets/screenshots/admin-calendar-map-live.png)

### Admin Import Flow

JSON upload, imported data review, editable festival fields, and import confirmation.

![BeatMate admin import upload](assets/screenshots/admin-import-flow-1.png)

![BeatMate admin import review](assets/screenshots/admin-import-flow-2.png)

![BeatMate admin import success](assets/screenshots/admin-import-flow-3.png)

### Admin Live Monitor

Currently active festivals and global statistics for the admin area.

![BeatMate admin live festival stats](assets/screenshots/admin-live-festival-stats.png)

## Documentation

- [Architecture](docs/architecture.md)
- [Roadmap](docs/roadmap.md)

## Status

BeatMate is currently in active development. The deployed version is intended as a demo and feedback target, not as a production service.

## Privacy And Security

The application source code is private. This repository does not expose:

- Environment variables
- Database credentials
- JWT secrets
- Admin credentials
- Backend source code
- Private deployment configuration

## Author

Built by Arnau as a full-stack web development portfolio project.
