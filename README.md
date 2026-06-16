# OAuth Node Demo

## Description

OAuth Node Demo is a web application developed with Node.js and Express that demonstrates authentication using Google Identity Services, OAuth 2.0, OpenID Connect (OIDC), JSON Web Tokens (JWT), and server-side sessions.

The application allows users to authenticate with their Google accounts, validates the received Google ID Token, creates a secure session on the server, and restricts access to protected resources. The project also includes centralized error handling and activity logging using Winston.

---

## Features

- Google Sign-In integration
- OAuth 2.0 authentication flow
- OpenID Connect (OIDC) implementation
- JWT ID Token validation
- Protected routes using Express Session
- Session management
- Error handling middleware
- Activity logging with Winston
- Protected dashboard for authenticated users

---

## Technologies Used

- Node.js
- Express.js
- Google Identity Services
- OAuth 2.0
- OpenID Connect (OIDC)
- JSON Web Tokens (JWT)
- Express Session
- Winston
- Dotenv
- Nodemon

---

## Project Structure

```text
oauth-node-demo/
│
├── config/
│   └── logger.js
│
├── logs/
│   └── app.log
│
├── middlewares/
│   ├── auth.middleware.js
│   └── error.middleware.js
│
├── public/
│   ├── css/
│   │   └── style.css
│   └── js/
│       └── login.js
│
├── routes/
│   ├── auth.routes.js
│   └── view.routes.js
│
├── services/
│   └── auth.service.js
│
├── views/
│   ├── login.html
│   └── dashboard.html
│
├── .env.example
├── .gitignore
├── package.json
├── package-lock.json
└── server.js
```

---

## Installation

### 1. Clone the repository

```bash
git clone https://github.com/your-username/oauth-node-demo.git
```

### 2. Enter the project directory

```bash
cd oauth-node-demo
```

### 3. Install dependencies

```bash
npm install
```

---

## Environment Variables

Create a `.env` file in the root directory based on `.env.example`.

Example:

```env
PORT=3000

GOOGLE_CLIENT_ID=YOUR_GOOGLE_CLIENT_ID

SESSION_SECRET=YOUR_SESSION_SECRET
```

> **Important:** Never upload real credentials, tokens, session secrets, passwords, or private keys to a public repository.

---

## Google Cloud Configuration

1. Open Google Cloud Console.
2. Create a new project.
3. Configure the OAuth Consent Screen.
4. Select **External** as the user type.
5. Create OAuth 2.0 credentials.
6. Choose **Web Application**.
7. Add the following origin:

```text
http://localhost:3000
```

8. Copy the generated Client ID into your `.env` file.

---

## Running the Application

### Development Mode

```bash
npm run dev
```

### Production Mode

```bash
npm start
```

---

## Access the Application

Open your browser and navigate to:

```text
http://localhost:3000
```

---

## Dependencies

| Package | Purpose |
|----------|----------|
| express | Web framework |
| express-session | Session management |
| dotenv | Environment variable management |
| google-auth-library | Google ID Token validation |
| winston | Logging system |
| nodemon | Development server restart |

---

## Authentication Flow

1. User accesses the login page.
2. User clicks the Google Sign-In button.
3. Google authenticates the user.
4. Google returns an ID Token (JWT).
5. The frontend sends the token to the Express backend.
6. The backend validates the token using Google Auth Library.
7. User information is extracted from the token.
8. A server-side session is created.
9. Access to protected routes is granted.
10. Logout destroys the session.

---

## Logging

The application uses Winston to record system events.

Log file location:

```text
logs/app.log
```

Logged events include:

- Server startup
- Login attempts
- Successful logins
- Dashboard access
- Logout events
- Error events

---

## Error Handling

The project implements a centralized error-handling middleware that:

- Captures exceptions
- Logs errors
- Returns controlled responses
- Prevents unexpected server crashes

---

## Security Considerations

- Do not upload `.env` files.
- Do not expose credentials or tokens.
- Use HTTPS in production environments.
- Configure secure session cookies.
- Restrict authorized origins in Google Cloud Console.

---

## Author

**Pamela Tapia**

Distributed Applications

University of the Armed Forces – ESPE

---

## License

This project was developed for academic and educational purposes.