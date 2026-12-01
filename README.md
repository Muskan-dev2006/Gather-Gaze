# Gather & Gaze

Gather & Gaze is a recipe discovery and sharing web app. Visitors can browse and search recipes, while signed-in cooks can publish recipes, keep a saved collection, react to recipes, leave reviews, and receive activity notifications.

## Contents

- [Features](#features)
- [Technology](#technology)
- [Architecture](#architecture)
- [Getting started](#getting-started)
- [Environment variables](#environment-variables)
- [HTTP API](#http-api)
- [Data model](#data-model)
- [How key flows work](#how-key-flows-work)
- [Seed data](#seed-data)
- [Current scope](#current-scope)

## Features

- Recipe discovery on the home page, with cuisine, diet, difficulty, and maximum-cook-time filters.
- Text search across recipe titles, tags, and ingredient names, with cuisine, diet, difficulty, and cook-time filters.
- Cursor-paginated recipe feeds and personal recipe lists; the home feed supports loading more as the reader scrolls.
- Recipe detail pages with author, ingredients, ordered preparation steps, cook time, servings, diet, difficulty, rating, and community activity.
- Google sign-in and sign-out, with a persistent HTTP-only session cookie.
- Create, edit, and delete your own recipes. Recipe titles get unique, URL-friendly slugs.
- Cover image selection/upload, with signed Cloudinary uploads from the browser.
- Like and save/unsave recipes.
- One review per user per recipe. A user can update their existing rating and comment.
- Notifications for likes and reviews on a user's recipes; notifications can be marked read individually or all at once.
- Signed-in profile summary, authored recipes, saved recipes, and notifications.
- Responsive navigation, mobile menu, sign-in modal, loading placeholders, empty states, and error/retry states.

## Technology

| Area | Technology |
| --- | --- |
| Client | React 18, Vite, React Router, Axios |
| Styling | Tailwind CSS 3, PostCSS, Autoprefixer, project CSS |
| Server | Node.js (ES modules), Express 4 |
| Database | MongoDB with Mongoose 8 |
| Validation | Zod request validation and Mongoose schema validation |
| Authentication | Google Identity Services client, `google-auth-library` token verification, JWT session cookie |
| Recipe images | Cloudinary signed direct uploads from the browser |
| Development | npm workspaces, `concurrently`, `nodemon` |

The repository is an npm workspace with `client` and `server` packages. The Vite development server proxies `/api` requests to Express at `http://localhost:5001`.

## Architecture

```text
Browser (React/Vite)
  ├─ React Router pages and shared components
  ├─ Axios API modules (/api/*)
  └─ Cloudinary direct image upload
             │ Vite proxy in development; configured CORS in deployment
             ▼
Express API
  ├─ Routes → authentication/validation middleware → controllers
  ├─ Mongoose models and MongoDB
  └─ Google token verification / Cloudinary upload signatures
```

The server starts in `server/server.js`, loads configuration in `server/config/env.js`, connects to MongoDB when `MONGODB_URI` is configured, and builds the Express app in `server/app.js`. Shared middleware handles rate limiting, optional or required authentication, validation, and API errors. Feature logic lives in controllers; persistence schemas and indexes live in `server/models`.

On the client, `client/src/App.jsx` declares routes and the global navigation/footer/sign-in modal. Page components compose reusable recipe, layout, and home components. Calls to the backend are grouped in `client/src/api`. `AuthContext` and the login-required route/modal provide shared signed-in state and gated actions.

## Getting started

### Prerequisites

- Node.js 18 or later and npm.
- A MongoDB database (local or hosted).
- A Google OAuth web client ID for sign-in.
- Cloudinary credentials and an upload preset for recipe image uploads.

### Install and configure

From the repository root:

```bash
npm install
cp server/.env.example server/.env
cp client/.env.example client/.env
```

Fill in the environment values described below. The server reads `server/.env`; Vite reads `client/.env`. `CLIENT_ORIGIN` should match the client origin (usually `http://localhost:5173`). The Google client ID used by the browser and the server must belong to the same OAuth web client.

Start both development servers:

```bash
npm run dev
```

The client is available at `http://localhost:5173`; the API listens on `http://localhost:5001` by default. Check server availability at `http://localhost:5001/health`.

Other root commands:

```bash
npm run build       # production-build the client
npm start           # start the API server
```

## Environment variables

### `server/.env`

| Variable | Required for | Description |
| --- | --- | --- |
| `MONGODB_URI` | Persistent app data | MongoDB connection string. Without it, the API starts but skips connecting to the database. |
| `JWT_SECRET` | Google sign-in | Long, random secret used to sign session JWTs. |
| `GOOGLE_CLIENT_ID` | Google sign-in | OAuth web client ID; also used by the server to verify ID tokens. |
| `CLIENT_ORIGIN` | Browser/API communication | Allowed client origin for credentialed CORS. Defaults to `http://localhost:5173`. |
| `PORT` | Server port | Defaults to `5001`. |
| `CLOUDINARY_CLOUD_NAME` | Image uploads | Cloudinary cloud name. |
| `CLOUDINARY_API_KEY` | Image uploads | Cloudinary API key. |
| `CLOUDINARY_API_SECRET` | Image uploads | Server-only signing secret; keep private. |
| `CLOUDINARY_UPLOAD_PRESET` | Image uploads | Cloudinary upload preset included in the signed upload request. |
| `PIXABAY_API_KEY` | Optional demo seed images | Used by the seed script to find recipe photos. It is not needed by ordinary app browsing. |

### `client/.env`

| Variable | Required for | Description |
| --- | --- | --- |
| `VITE_GOOGLE_CLIENT_ID` | Google sign-in UI | Google OAuth web client ID exposed to the Vite client. Use the same client configured as `GOOGLE_CLIENT_ID` on the server. |

Never put `CLOUDINARY_API_SECRET`, `JWT_SECRET`, or other server secrets in client variables or commit real `.env` files.

## HTTP API

All application endpoints are prefixed with `/api`. JSON request bodies are accepted up to 1 MB. Authenticated endpoints use the `session` cookie; browser requests include credentials. Read endpoints marked “optional auth” work without a session and include per-user flags when signed in. Rate limiting is applied to `/api`.

| Method | Endpoint | Access | Purpose |
| --- | --- | --- | --- |
| `GET` | `/health` | Public | Health check; returns `{ "status": "ok" }`. |
| `GET` | `/api/auth/me` | Public | Read the current session user, or `null`. |
| `POST` | `/api/auth/google` | Public | Verify `{ "idToken": "..." }`, create/find the user, and set the session cookie. |
| `POST` | `/api/auth/logout` | Public | Clear the session cookie; returns HTTP 204. |
| `GET` | `/api/recipes` | Optional auth | Browse recipes with filters and cursor pagination. |
| `GET` | `/api/recipes/search` | Optional auth | Full-text recipe search, optionally filtered. |
| `POST` | `/api/recipes` | Sign-in required | Create a recipe owned by the current user. |
| `GET` | `/api/recipes/:slug` | Optional auth | Read a recipe by slug, including whether the current user authored it. |
| `PUT` | `/api/recipes/:id` | Author only | Update one or more recipe fields. |
| `DELETE` | `/api/recipes/:id` | Author only | Delete a recipe. |
| `GET` | `/api/uploads/signature` | Sign-in required | Get a short-lived signature and upload parameters for Cloudinary. |
| `POST` | `/api/recipes/:id/like` | Sign-in required | Like a recipe. |
| `DELETE` | `/api/recipes/:id/like` | Sign-in required | Remove the current user's like. |
| `POST` | `/api/recipes/:id/save` | Sign-in required | Save a recipe. |
| `DELETE` | `/api/recipes/:id/save` | Sign-in required | Remove a saved recipe. |
| `GET` | `/api/recipes/:id/reviews` | Optional auth | Read up to 50 recent reviews and the current user's review, if signed in. |
| `POST` | `/api/recipes/:id/reviews` | Sign-in required | Create or update the current user's rating/comment. |
| `GET` | `/api/me/recipes` | Sign-in required | List recipes authored by the current user. |
| `GET` | `/api/me/saved` | Sign-in required | List recipes saved by the current user. |
| `GET` | `/api/me/profile` | Sign-in required | Read the user's profile and published/received-like/saved counts. |
| `GET` | `/api/notifications` | Sign-in required | Read up to 50 recent notifications and unread count. |
| `PATCH` | `/api/notifications/:id/read` | Sign-in required | Mark one notification as read. |
| `PATCH` | `/api/notifications/read` | Sign-in required | Mark all notifications as read. |

### Browse and search parameters

`GET /api/recipes` accepts `cuisine`, `diet`, `maxTime`, `difficulty`, `limit`, and `cursor`. Page size defaults to 20 and is capped at 50. The response is `{ items, nextCursor }`.

`GET /api/recipes/search` requires `q` (1–100 characters) and accepts `cuisine`, `diet`, `maxTime`, and `difficulty`. Search uses MongoDB text search over title, tags, and ingredient names, ranks by text score, and returns up to 30 results as `{ items, nextCursor: null }`.

Diet values are `veg`, `vegan`, `keto`, and `non-veg`; difficulty values are `easy`, `medium`, and `hard`. Cuisine is a free-text value. Invalid inputs return a JSON error object with `message` and `code`; common status codes include 400 (validation), 401 (authentication), 403 (not owner), 404 (not found), and 409 (duplicate resource).

### Recipe payload

Creation requires `title`, `coverUrl`, `cuisine`, `diet`, `difficulty`, `cookTime`, `servings`, at least one ingredient, and at least one step. Optional fields include `description`, `imageCredit`, and `tags`. Each ingredient has `name`, numeric `qty`, and optional `unit`; each step has an integer `order` and `text`. See `server/validators/recipe.validator.js` for exact limits and formats. Updating accepts a non-empty subset of the same fields.

Example:

```json
{
  "title": "Roasted tomato pasta",
  "description": "A quick weeknight pasta.",
  "coverUrl": "https://res.cloudinary.com/example/image/upload/pasta.jpg",
  "cuisine": "Italian",
  "diet": "veg",
  "difficulty": "easy",
  "cookTime": 30,
  "servings": 4,
  "tags": ["pasta", "weeknight"],
  "ingredients": [
    { "name": "Tomatoes", "qty": 4, "unit": "whole" },
    { "name": "Pasta", "qty": 400, "unit": "g" }
  ],
  "steps": [
    { "order": 1, "text": "Roast the tomatoes until soft." },
    { "order": 2, "text": "Cook the pasta and combine." }
  ]
}
```

## Data model

- **User** stores Google identity and basic profile information.
- **Recipe** stores its author, unique slug, recipe details, ingredients, steps, optional image credit, and denormalized rating/like counters. MongoDB text and filter indexes support search and browse queries.
- **Like** and **Save** associate a user with a recipe; uniqueness constraints prevent duplicate activity records.
- **Review** stores one rating/comment per user per recipe. Recipe rating sum/count are updated when a review is created or edited.
- **Notification** records a like or review event for the recipe author, with a read state.

## How key flows work

### Sign-in

The browser obtains a Google ID token using the configured Google client. It posts the token to `/api/auth/google`; the server verifies the token and verified email, upserts the user, signs a seven-day JWT, and sends it in an HTTP-only `session` cookie. Subsequent browser API calls send credentials. Authentication middleware verifies the cookie and attaches the user to the request.

### Publish a recipe

The recipe editor validates user input in the client. For a cover image, it asks the server for a Cloudinary signature, then uploads the selected image directly to Cloudinary so the API secret stays on the server. It submits the resulting secure URL and recipe data to `POST /api/recipes`. The server validates the payload, generates a unique slug, sets the signed-in user as author, and stores the recipe in MongoDB.

### Browse and search

The client sends selected filter values to the browse API. Browse pages use a descending MongoDB `_id` cursor and return a `nextCursor` for incremental loading. Search uses the Recipe text index and a bounded result set. Optional authentication lets the API add `isLiked`/`isSaved` flags to recipe cards for signed-in users.

### Likes, saves, reviews, and notifications

Sign-in is required for these actions. Likes and saves are stored as separate records. Reviews are unique per user/recipe; submitting a review again updates the existing one and adjusts the aggregate rating. A like or a first review on another user's recipe creates a notification for its author. Notification endpoints are scoped to the signed-in recipient.

## Seed data

The server package includes demo recipe data and a seed script. It can obtain food photos from Pixabay and upload them to Cloudinary, so seeding requires `MONGODB_URI`, `PIXABAY_API_KEY`, and Cloudinary settings in `server/.env`.

```bash
npm run seed -w server
npm run seed:reset -w server
```

`seed:reset` clears the demo dataset before reseeding; use it only with a database intended for local/demo data. The script caches Pixabay results in an ignored local cache file.

## Current scope

The implemented application is a single-user-account experience: a signed-in person manages their own recipes/profile/saved list, while recipe content and search are public. The current API does not expose public author profiles, recipe comments separate from ratings, recipe collections, social follow, meal planning, or a general-purpose image search endpoint. Pixabay is only used in the optional demo seed script; recipe cover upload in the app uses Cloudinary.

Client routes are declared in `client/src/App.jsx`; API routes are declared in `server/routes` and mounted in `server/app.js`. Those files are the source of truth if the route surface changes.
