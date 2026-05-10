# Game Room

## Overview

Game Room is a simple web application that demonstrates the user registration, sign-in, session validation, and sign-out flow commonly found in web apps and online games.

Although the app does not include an actual game, it simulates the authentication workflow of a typical game lobby or account-based system. The main implementation work is on the server side, while the browser-side code is mostly provided.

## Features

- Register a new user account
- Sign in with an existing account
- Store user data in a JSON file
- Keep a signed-in user in session storage
- Validate the session when the page loads
- Sign out from the application

## Getting Started

### 1. Install dependencies

```bash
npm install
```

### 2. Start the server

```bash
node game_server.js
```

When the server starts successfully, it should display a message similar to:

```bash
The game server has started...
```

### 3. Open the application

Visit the following URL in your browser:

```text
http://localhost:8000
```

## How It Works

When you open the application, you will first see the start page with options to register or sign in.

### Registration

If you do not have an account, create one on the registration page by entering your username, avatar, name, and password.

The browser sends the registration data to the server using a `POST /register` request. The server then:

- reads the existing users from `data/users.json`
- checks whether the input is valid
- hashes the password
- adds the new user to the JSON file
- returns a success response

### Sign-In

After registration, you can sign in with your username and password.

The browser sends a `POST /signin` request. The server then:

- reads the user database
- checks whether the username exists
- verifies the password hash
- stores the signed-in user in session data
- returns the user information to the browser

### Session Validation

When the page loads, the browser sends a `GET /validate` request.

If the session already contains a signed-in user, the application skips the start page and goes directly to the content page.

### Sign-Out

You can sign out from the content page. This clears the session user and returns you to the start page.

## Project Structure

```text
game_server.js           # Main Node.js server
data/users.json          # User database stored as JSON
public/index.html        # Browser entry point
public/style.css         # Application styles
public/scripts/avatar.js # Avatar dropdown helper
public/scripts/game_room.js
                         # Client-side registration and sign-in logic
package.json             # Project dependencies
```

## Server Endpoints

| Endpoint      | Method | Purpose                                   | Success Response                                                      |
| ------------- | ------ | ----------------------------------------- | --------------------------------------------------------------------- |
| `/register` | POST   | Register a new user                       | `{ "success": true }`                                               |
| `/signin`   | POST   | Sign in with username and password        | `{ "user": { "username": "...", "avatar": "...", "name": "..." } }` |
| `/validate` | GET    | Check whether a user is already signed in | `{ "user": { "username": "...", "avatar": "...", "name": "..." } }` |

If a request fails, the server returns an object in the form:

```json
{ "error": "..." }
```

## Notes

- The browser-side files are provided in the starting code.
- Most of the lab work is completed in `game_server.js`.
- User passwords are stored as hashes rather than plain text.
- Session data is used to keep track of the signed-in user.
