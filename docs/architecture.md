# OctoFit Tracker architecture

OctoFit Tracker is a three-tier application for a school fitness program. The starter code includes API contracts and intentionally incomplete implementation points so you can use GitHub Copilot agent mode in a test-driven loop.

![Three-tier OctoFit architecture](../.github/images/octofit-architecture.svg)

## Tier boundaries

- **Presentation tier**: React 19, Vite, React Router, Bootstrap, and a shared API client in `octofit-tracker/frontend/src`.
- **Logic tier**: Express and TypeScript routes/services in `octofit-tracker/backend/src` expose `/api/*` behavior on port `8000`.
- **Data tier**: Mongoose models and seed data in `octofit-tracker/backend/src/models` and `src/scripts/seed.ts` persist to MongoDB on port `27017`.

## Ports and environment rules

- MongoDB: `27017`
- Express API: `8000`
- Vite frontend: `5173`
- The browser calls relative `/api` paths. Vite proxies them to `http://localhost:8000`, so the unauthenticated API port stays private in Codespaces. `VITE_API_BASE_URL` can override the base URL.

## API contract

| Capability | Method and path | Expected behavior |
| --- | --- | --- |
| Activity tracking | `GET /api/activities`, `POST /api/activities` | List and create valid activity records. POST accepts `userId`, `teamId`, `type`, and `minutes`; `userId` and `teamId` must be well-formed IDs for an existing user and team; otherwise respond with a deliberate 4xx (never a 500 from a cast error). A created activity stores the submitted `user`, `team`, `type`, and `minutes` plus computed `points` and `occurredAt`. |
| Teams | `GET /api/teams`, `POST /api/teams` | List and create teams with members. Created and listed teams keep the submitted `name` and `mascot`. Reject a team without a name with `400`. |
| Leaderboard | `GET /api/leaderboard` | Return teams ordered by the sum of their activity points, highest first. Each entry has `teamName`, `totalPoints`, and a 1-based `rank`. |
| Workout suggestions | `GET /api/workouts/suggestions/:userEmail` | Recommend workouts from recent activity patterns for the matching seeded user's email address. The first suggestion's `focus` matches that user's goal or recent activity, with a `reason` explaining why. An email with no matching user returns a deliberate 4xx (for example, `404`). |

## Implementation decisions

- Presentation tier decision: Use the existing React 19 route components and shared `src/api/client.ts`; keep fetching and loading/error/empty rendering in the presentation components rather than the route or API client.
- Logic tier decision: Keep HTTP concerns in `src/routes/api.ts` and validation, input checks, aggregation, and recommendations in explicit functions in `src/services/octofitService.ts`. Return deliberate 4xx errors for invalid or missing resources and let the shared Express error handler produce JSON errors.
- Data tier decision: Define required fields and validation in Mongoose schemas in `src/models`, use `src/config/database.ts` for all connections, and keep stable demo records in `src/scripts/seed.ts` with upserts and team-membership reconciliation.
- Activity tracking approach: Validate `userId`, `teamId`, `type`, and `minutes` before database writes; verify that both IDs are well formed and that referenced documents exist; compute `points` from activity minutes/type consistently and set `occurredAt` when the activity is created.
- Team management approach: Require `name` and `mascot` in the team schema and reject missing names with `400`; accept an optional `members` array, preserve valid member IDs, and expose teams with their submitted and stored fields.
- Leaderboard approach: Aggregate activity `points` by team, sum them through the Mongoose data layer or an explicit service calculation, sort descending, and assign a 1-based rank only after sorting.
- Workout suggestions approach: Decode the email route parameter, find the matching user and their recent activities, choose workouts whose `focus` matches the user's goal or recent activity pattern, and return a relevant human-readable reason; return `404` when no user exists.

## Test plan

Run the smallest relevant tier test after implementing each tier. Move to the next tier only when the current contract passes.

- Data-tier command: `npm run test:data --prefix octofit-tracker/backend`
  - Purpose: Verify Mongoose validation and stable, idempotent seed behavior.
  - Failure meaning: A model is missing a required field or default; seed data is incomplete, duplicates records, clears unrelated data, or does not reconcile existing team memberships.
- API command: `npm run test:api --prefix octofit-tracker/backend`
  - Purpose: Verify the Express routes, service behavior, 4xx input handling, leaderboard, and workout recommendations.
  - Failure meaning: A route or service does not satisfy the API contract, accepts invalid IDs, exposes an implementation placeholder, or returns incorrect aggregation/recommendation data.
- Frontend command: `npm test --prefix octofit-tracker/frontend`
  - Purpose: Verify routes fetch and render API data, including loading, empty, success, and accessible error states.
  - Failure meaning: Presentation components are missing, call the wrong URL, or do not render data and states in an accessible way.
- Backend build command: `npm run build --prefix octofit-tracker/backend`
  - Purpose: Type-check the complete Express and Mongoose implementation.
  - Failure meaning: The implementation has TypeScript errors or incompatible imports/types, even if individual tests pass.
- Frontend build command: `npm run build --prefix octofit-tracker/frontend`
  - Purpose: Type-check and produce the Vite production bundle.
  - Failure meaning: The React/TypeScript implementation has type errors or a route/component cannot be bundled.
