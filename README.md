# MultiService Booking

A full-stack appointment booking platform that combines a Flutter mobile frontend with a Django REST backend. The project supports service discovery, provider browsing, appointment booking, reviews, reminders, and role-based flows for users, providers, and admins.

## Repository Structure

- `frontend/` Flutter mobile application
- `backend/` Django REST API backend

## Features

- User registration and login
- Service category browsing
- Provider filtering by service and location
- Booking creation and booking history
- Review and rating support
- Appointment reminder notifications
- Admin and provider-oriented flows

## Tech Stack

- Flutter
- Dart
- Python
- Django
- Django REST Framework
- SQLite for development

## Getting Started

### Frontend

1. Move into `frontend/`
2. Install packages:
   `flutter pub get`
3. Run the app:
   `flutter run`

### Backend

1. Move into `backend/`
2. Create and activate a virtual environment
3. Install dependencies
4. Apply migrations:
   `python manage.py migrate`
5. Start the server:
   `python manage.py runserver`

## Notes

- The frontend and backend were previously maintained in separate repositories and are now grouped here as one project.
- Backend and frontend still keep their own local README files for component-specific details.

## Resume Summary

A full-stack multi-service booking platform built with Flutter and Django, featuring authentication, provider discovery, booking workflows, reviews, notifications, and frontend-backend API integration.
