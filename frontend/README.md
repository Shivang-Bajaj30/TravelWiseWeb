# TravelWise — Frontend (React + TypeScript + Vite)

This repository contains the TravelWise web frontend built with React, TypeScript and Vite.

## Table of contents
- Project overview
- Requirements
- Quick start
- API surface
- Development notes
- License

## Project overview

- Frontend: React + TypeScript + Vite
- UI: Tailwind CSS + custom components in `src/components`
- API client: `src/lib/api.ts` centralizes all API calls
- Pages: `src/pages` contains the main screens (Home, Login, SignUp, TripDetails, Itinerary, MyTrips...)

## Requirements

- Node.js 18+ (or compatible)
- npm or yarn

## Quick start

1. Install dependencies

   ```cmd
   cd frontend
   npm install
   ```

2. Start the dev server

   ```cmd
   npm run dev
   ```

3. Open the app in your browser at the Vite URL printed (usually http://localhost:5173)

### API base URL

The API base URL is set in `src/lib/api.ts`:

```ts
const BASE_URL = "http://127.0.0.1:5000";
```

Update this value if your backend runs on a different address.

## API surface

All API calls are centralized in `src/lib/api.ts`:

- `login(email, password)` — POST `${BASE_URL}/login`
- `signup({ name, email, password })` — POST `${BASE_URL}/signup`
- `generateItinerary(payload)` — POST `${BASE_URL}/generate_itinerary`
- `submitTripDetails(...)` — POST `${BASE_URL}/trip`

## Development notes

- UI components live under `src/components` and `src/pages`.
- API surface is in `src/lib/api.ts`. Keep network logic there to make it easy to swap or mock responses during testing.
- Auth token and user object are stored in `localStorage` (see `login` implementation).
