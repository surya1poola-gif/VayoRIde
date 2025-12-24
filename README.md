# VayoRIde — MVP scaffold

Prototype long-distance ride-sharing (web + mobile).

This scaffold contains:
- apps/web — Next.js + TypeScript + Tailwind starter
- apps/mobile — Expo + React Native starter
- services/api — NestJS (TypeScript) API starter with Prisma schema
- infra — docker-compose (Postgres, Redis, MinIO) for local dev
- libs/shared — shared TypeScript types

Getting started (local)
1. Copy .env.example into .env for each service and fill credentials (Postgres, Redis, S3, STRIPE_KEY, GOOGLE_MAPS_KEY, SMS provider).
2. Start infra: `docker compose -f infra/docker-compose.yml up -d`
3. Run API:
   - cd services/api
   - npm install
   - npx prisma migrate dev
   - npm run start:dev
4. Run web:
   - cd apps/web
   - npm install
   - npm run dev
5. Run mobile:
   - cd apps/mobile
   - npm install
   - expo start

Roadmap (next commits)
- Implement Auth + Phone OTP
- Trips CRUD + search (PostGIS)
- Booking flow + Stripe / Razorpay init
- Basic web UI: search, trip list, trip detail, booking flow
- Basic mobile UI: trip list, trip detail, booking flow
- CI (lint/test) and issue backlog

If everything looks good, reply "push" and I will commit these files to scaffold/mvp. If you want edits, tell me which files/changes.
