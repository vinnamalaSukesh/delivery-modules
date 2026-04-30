# Authentication

This document outlines the authentication mechanisms used in the project.

## Overview

The project uses a JWT-based authentication system with a FastAPI backend. The frontend applications (`admin_web` and `user_web`) communicate with the backend to authenticate users.

The backend is responsible for:

-   Issuing JWT access and refresh tokens.
-   Validating tokens on protected routes.
-   Managing user data.

The frontend applications are responsible for:

-   Providing a login interface.
-   Storing the user's authentication state.
-   Sending the JWTs with API requests.

JWTs are stored in secure, `HttpOnly` cookies, which helps to mitigate XSS attacks.

## Server-Side (FastAPI)

-   **Framework:** FastAPI
-   **Authentication:**
    -   Email/Password for administrators and sellers.
    -   Passwordless OTP (One-Time Password) for customers.
-   **Authorization:** Role-based access control (RBAC). User roles (e.g., `SUPER_ADMIN`, `ADMIN`, `SELLER`, `CUSTOMER`) are stored in the JWT and the database.
-   **Protected Routes:** Endpoints that require authentication use a `getCurrentUserId` dependency that validates the JWT from the request's cookies.

## Client-Side

### Admin Web (`admin_web`)

The `admin_web` application uses a traditional email and password login form for administrators and sellers.

-   **Login Flow:**
    1.  The user enters their email and password.
    2.  The application sends a `POST` request to `/auth/login`.
    3.  If the credentials are valid, the server responds with JWTs in `HttpOnly` cookies.
    4.  The application then fetches the user's profile from `/auth/profile`.
    5.  The user's data and authentication state are stored in a Zustand store (`useAuthStore`).
    6.  The user is redirected to their respective dashboard based on their role.

-   **Seller Registration:**
    -   Sellers can register through the `admin_web` interface.
    -   The application sends a `POST` request to `/auth/seller` with the seller's details.

### User Web (`user_web`)

The `user_web` application uses a passwordless OTP login flow for customers.

-   **Login Flow:**
    1.  The user clicks on a "Login" button, which opens a login sidebar.
    2.  The user enters their phone number.
    3.  The application sends a `POST` request to `/auth/send-otp`.
    4.  The server sends an OTP to the user's phone.
    5.  The user enters the OTP in the sidebar.
    6.  The application sends a `POST` request to `/auth/customer/verify-otp` with the phone number and OTP.
    7.  If the OTP is valid, the server responds with JWTs in `HttpOnly` cookies.
    8.  The application then fetches the user's profile from `/auth/customer/profile`.
    9.  The user's data and authentication state are stored in the same Zustand store (`useAuthStore`) as the `admin_web`.
    10. The login sidebar closes, and the user is now authenticated.

