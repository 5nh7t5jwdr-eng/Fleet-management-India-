# Fleet Management India

Open-source fleet and transport operations software designed for Indian operators.

## Planned capabilities

- Web console for managing vehicles, drivers, trips, dispatch, and fleet activity.
- Android and iOS driver app for assigned trips, status updates, and GPS sharing.
- Live fleet location and trip progress on a map.
- India-focused integrations and workflows to be added as requirements are confirmed.

## Technology

- Web: Next.js
- Mobile: Expo / React Native
- API: NestJS
- Data: PostgreSQL with PostGIS
- License: GNU AGPL-3.0

## Repository layout

```text
apps/
  api/       NestJS API
  mobile/    Expo driver app
  web/       Next.js operations console
packages/
  shared/    Shared types and validation contracts
docs/        Architecture and MVP notes
```

The repository is currently at the planning/scaffolding stage; these apps are not yet runnable.
See [the MVP scope](docs/mvp.md) and [architecture](docs/architecture.md).
