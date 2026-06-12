# TravelWise — Backend (Spring Boot + MongoDB)

REST API server for TravelWise built with Spring Boot 4, MongoDB Atlas, and AI-powered itinerary generation (Gemini / Groq).

## Table of contents
- Project overview
- Tech stack
- Project structure
- Requirements
- Quick start
- Environment variables
- API endpoints
- Development notes

## Project overview

The backend handles user authentication (JWT), trip creation with AI-generated itineraries, and pre-packaged tour listings. It exposes a REST API consumed by the React frontend.

## Tech stack

| Layer | Technology |
|-------|-----------|
| Framework | Spring Boot 4.0.5 |
| Language | Java 21 |
| Database | MongoDB Atlas |
| Auth | JWT (jjwt 0.12.6) + Spring Security |
| AI | Google Gemini (primary) / Groq–Llama (fallback) |
| Build | Maven |
| Other | Lombok, Jackson, Spring DevTools |

## Project structure

```
src/main/java/travelwise/backend/
├── BackendApplication.java        # Entry point
├── controller/
│   ├── AuthController.java        # Auth & user endpoints
│   └── MainController.java        # Trips & packages endpoints
├── service/
│   ├── GeminiService.java         # AI itinerary generation
│   └── TripService.java           # Trip business logic
├── Models/
│   ├── User.java
│   ├── Trips.java
│   ├── Packages.java
│   └── ItineraryRequest.java
├── dto/
│   ├── LoginRequest.java
│   ├── SignupRequest.java
│   └── UserDTO.java
├── Repo/
│   ├── UserRepo.java
│   ├── TripRepo.java
│   └── PackageRepo.java
├── security/
│   ├── JwtUtil.java               # JWT token generation & parsing
│   └── SecurityConfig.java        # Spring Security & CORS config
└── config/
    └── TripsEventListener.java    # MongoDB event listener
```

## Requirements

- Java 21+
- Maven 3.9+ (or use the included `mvnw` wrapper)
- MongoDB Atlas cluster (or a local MongoDB instance)
- API key for Google Gemini and/or Groq

## Quick start

1. **Clone & navigate**

   ```cmd
   cd backend
   ```

2. **Create a `.env` file** in the project root (see [Environment variables](#environment-variables))

3. **Build & run**

   ```cmd
   mvnw.cmd spring-boot:run
   ```

   The server starts on the port defined in `.env` (default `5000`).

## Environment variables

Create a `.env` file in the backend root with the following keys:

| Variable | Description | Example |
|----------|-------------|---------|
| `PORT` | Server port | `5000` |
| `MONGO_USERNAME` | MongoDB Atlas username | `myuser` |
| `MONGO_PASSWORD` | MongoDB Atlas password | `mypassword` |
| `JWT_SECRET` | Secret key for signing JWTs (≥ 32 chars) | `supersecretkey-must-be-at-least-32-chars-long!!` |
| `GEMINI_API_KEY` | Google Gemini API key | `AIza...` |
| `GROK_API_KEY` | Groq API key (fallback AI provider) | `gsk_...` |
| `CORS_ORIGINS` | Allowed frontend origin | `http://localhost:5173` |

### `.env` File Template
Copy the following template and save it as `.env` in the backend root directory:

```properties
PORT=5000
CORS_ORIGINS=http://localhost:5173

# Database (MongoDB Atlas)
MONGO_USERNAME=your_mongodb_username
MONGO_PASSWORD=your_mongodb_password

# SQL Server Database (Optional/Legacy Config)
DB_URL=jdbc:sqlserver://localhost;databaseName=travelwise;encrypt=false;trustServerCertificate=true
DB_USERNAME=sa
DB_PASSWORD=your_sql_password

# Security (JWT)
JWT_SECRET=supersecretkey-must-be-at-least-32-chars-long!!

# AI API Keys
GEMINI_API_KEY=your_gemini_api_key
GROK_API_KEY=your_groq_api_key
```

Spring Boot loads these via `spring.config.import=optional:file:.env[.properties]` in `application.properties`.

## API endpoints

### Authentication (`AuthController`)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `GET` | `/` | No | Health check |
| `POST` | `/signup` | No | Register a new user |
| `POST` | `/login` | No | Login with email/username + password |
| `GET` | `/me` | Bearer | Get current user profile |
| `PUT` | `/users/update` | Bearer | Update user name/email |

#### POST `/signup`
```json
{ "name": "John", "email": "john@example.com", "password": "secret123" }
```

#### POST `/login`
```json
{ "identifier": "john@example.com", "password": "secret123" }
```
Returns `{ "message", "user", "token" }`.

---

### Trips & Packages (`MainController` — prefix `/api`)

| Method | Path | Auth | Description |
|--------|------|------|-------------|
| `POST` | `/api/trips/create` | Bearer | Create a trip with AI itinerary |
| `GET` | `/api/trips/{userId}` | Bearer | Get all trips for a user |
| `GET` | `/api/packages` | Bearer | List all pre-packaged tours |

#### POST `/api/trips/create` — query params
| Param | Type | Required | Default |
|-------|------|----------|---------|
| `location` | String | Yes | — |
| `travelers` | Integer | Yes | — |
| `startDate` | String | Yes | — |
| `endDate` | String | Yes | — |
| `preferences` | String | No | `""` |
| `budget` | String | No | `"moderate"` |

## Development notes

- **AI providers**: Gemini is the primary provider; Groq (Llama) is configured as a fallback. See `ai.primary-provider` and `ai.fallback-provider` in `application.properties`.
- **CORS**: Allowed origins are configured via the `CORS_ORIGINS` env variable and applied in `SecurityConfig.java`.
- **JWT**: Tokens expire after 24 hours (`jwt.expiration=86400000` ms). The secret must be at least 32 characters.
- **MongoDB**: The app connects to MongoDB Atlas. The connection URI is built from `MONGO_USERNAME` and `MONGO_PASSWORD` in `application.properties`.
- **DevTools**: Spring Boot DevTools is included for hot-reload during development.
