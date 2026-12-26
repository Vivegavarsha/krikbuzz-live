# Krikbuzz Live - System Architecture

## 1. Overview

Krikbuzz Live is a real-time cricket match centre that simulates a T20 match between India and Australia. It provides live scores, ball-by-ball commentary, predictions, leaderboards, chat and optional AI-powered features.

## 2. Technology Stack

- Frontend: HTML, CSS and JavaScript
- Backend: Node.js
- Communication: HTTP APIs and WebSockets
- Database: SQLite
- AI Integration: OpenAI API
- Optional Scaling: Redis Pub/Sub
- Deployment: Render
- Version Control: Git and GitHub

## 3. System Architecture

Browser Client
|
| HTTP APIs and WebSockets
|
Node.js Server
|
|-- Match Simulation Engine
|-- Authentication
|-- Prediction and Leaderboard Logic
|-- Chat and Moderation
|-- Optional AI Services
|
SQLite Database

## 4. Match Simulation

The simulator generates cricket deliveries approximately every 2.5 seconds. Each delivery updates the match state and receives a sequence number. The committed events are broadcast to connected clients through WebSockets.

## 5. Real-Time Communication

WebSockets allow the server to push live match updates without repeated polling. Sequence numbers help clients identify missing events. On reconnection, the server replays missed deliveries before continuing the live stream.

## 6. Database and Persistence

SQLite stores match events, user information, predictions and related application data. Transactions support consistent updates when settling predictions at the end of an over.

The database requires a persistent storage volume to survive hosted service restarts and redeployments reliably.

## 7. Authentication and Security

Passwords are protected using salted scrypt hashing. Authentication uses session tokens, with only token hashes stored in the database. Tokens expire after 24 hours.

Administrative operations are restricted to authorized users. API credentials are managed through server-side environment variables.

## 8. Predictions and Leaderboard

Users predict the number of runs scored in an upcoming over.

Prediction categories:

- 0 to 5 runs
- 6 to 10 runs
- 11 or more runs

Exact predictions receive 10 points, adjacent predictions receive 3 points and other predictions receive 0 points.

## 9. AI Integration

The optional OpenAI integration supports grounded commentary, match summaries, questions and chat moderation.

The model selects from server-authorized facts rather than independently determining match results. Deterministic local rules are used when AI credentials are unavailable or requests fail.

## 10. Offline Support

A service worker caches the application shell. Local storage retains the last 400 deliveries. Live chat, questions and predictions require an active internet connection.

## 11. Scalability

The default deployment uses a single Node.js instance. Redis Pub/Sub can support event distribution across multiple gateway processes.

For larger workloads, the architecture could be extended with shared durable storage, distributed rate limiting, bounded event replay and separate AI workers.

## 12. Testing

Automated tests cover scoring, persistence, HTTP APIs, WebSocket communication and restart behaviour.

Run tests using:

npm test

## 13. Deployment

The application is hosted on Render.

Build command: npm ci
Start command: npm start

The server binds to 0.0.0.0 in the hosted environment and uses the platform-provided PORT.

## 14. Limitations and Future Improvements

- Match data is simulated rather than sourced from real cricket matches.
- Free hosting may introduce cold-start delays.
- Durable production database storage is needed.
- External AI services require valid credentials.
- Push notifications require production VAPID configuration.
- Future improvements include distributed deployment, real cricket data integration and enhanced monitoring.
