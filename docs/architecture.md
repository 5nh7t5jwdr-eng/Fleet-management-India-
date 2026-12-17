# Architecture

## Application boundaries

- `apps/web`: dispatcher and administrator console, delivered as a responsive web app.
- `apps/mobile`: driver-facing Android and iOS app built with Expo / React Native.
- `apps/api`: NestJS API used by both clients.
- `packages/shared`: API contracts and shared validation/types, with no platform-specific UI.

## Data and location

PostgreSQL is the system of record. PostGIS supports spatial queries for vehicle positions,
trip routes, and geofences. The API will receive location updates from the driver app and
authorized vehicle trackers; location access must be limited by organization and user role.

## Initial domain

- Organization and user
- Vehicle and driver
- Trip and trip assignment
- Trip status and location event

## Important constraints

- Keep GPS collection opt-in and limited to active shifts/trips where possible.
- Do not commit credentials; use environment variables and a local `.env` excluded by git.
- India-specific compliance or integrations are not assumed to be included until confirmed.
- Use migrations for schema changes and preserve an audit trail for operational changes.
