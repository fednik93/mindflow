# Mindflow

A Flask-based coursework application for personal and shared notes, scheduling and calendar integration.

## Features

- User registration and login with password hashing.
- Notes, categories, search and calendar views.
- Shared notes organised by group codes.
- Experimental Google Calendar integration using OAuth 2.0.

## Technical overview

The application uses Flask, Flask-Login, Jinja templates and SQLite. Google Calendar integration uses the Google API Python client and OAuth libraries.

## Project status

Educational prototype, not production-ready. Before running or deploying it, review authentication and authorisation, use a fresh local database, move development secrets into environment variables, and configure your own Google OAuth credentials. Never commit credentials or personal data. The existing database and repository history require a separate privacy review.
