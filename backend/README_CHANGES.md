# Backend Changes & Technical Documentation

This document summarizes the changes and enhancements made to the backend of the Food Ordering Web App.

## Changes Implemented

### 1. Authentication Status Codes (Task 1)
- Modified `userController.js` to return `401 Unauthorized` for the following cases:
  - Login: Incorrect email or password.
  - Registration: If a user with the provided email already exists.
- This ensures better compliance with standard REST API practices and security requirements.

### 2. Registration Validation Enhancements
- Integrated `validator` to ensure email format correctness.
- Added a minimum length requirement of 8 characters for user passwords to improve security.
- Updated response codes to `400 Bad Request` for validation failures.

### 3. Port Configuration
- Updated the application port from `4000` to `3000` in `server.js` to meet specific hosting/environment requirements.

### 4. Environment Variables Setup
- Configured support for environment variables in a `.env` file (not included in the repository for security).
- Added support for `JWT_SECRET` and `STRIPE_SECRET_KEY`.

### 5. Centralized Error Handling
- Improved `try...catch` blocks in controllers to provide consistent error responses with appropriate HTTP status codes (e.g., 500 for server errors).

## Setup Instructions
1. Install dependencies: `npm install`
2. Create a `.env` file in the root of the `backend` folder.
3. Configure the following variables:
   - `JWT_SECRET`
   - `STRIPE_SECRET_KEY`
4. Run the server: `npm start`
