# VayoRide (BlaBlaCar-like) — Prototype

<p align="center">
  <img src="assets/logo/vayoride-logo.svg" alt="VayoRide logo" width="420" />
</p>

VayoRide is a long-distance ride-sharing / carpool prototype inspired by platforms such as BlaBlaCar. The project aims to let drivers publish trips while enabling riders to search and book seats with built-in messaging and payments.

## Brand assets
- Primary logo: `assets/logo/vayoride-logo.svg`
- Palette: Vayo Blue `#2EA3E6`, Deep Blue `#1E88E5`, Road Green `#7FCB3F`, Midnight `#0D1B2A`, Accent Yellow `#F9C74F`.
- Usage: keep generous padding around the mark, avoid stretching the logo, and prefer dark or white backgrounds for contrast.

## Goals
- Publish and search trips
- Booking with simple, secure payments
- In-app messaging
- Ratings and admin tooling
- Scalable architecture for growth

## Recommended Tech Stack
- **Frontend:** Next.js + TailwindCSS (TypeScript)
- **Mobile:** React Native (optional)
- **Backend:** Node.js + NestJS (TypeScript)
- **Database:** PostgreSQL (+ PostGIS)
- **Cache:** Redis
- **Storage:** S3-compatible
- **Payments:** Stripe / Razorpay
- **Maps:** Google Maps / Mapbox

## Getting Started (Local Dev)
1. Create `.env` files for each service (see `/apps/web/.env.example` and `/services/api/.env.example`).
2. Start Postgres, Redis, and MinIO with Docker Compose (examples in `/infra`).
3. Run backend: `npm --prefix services/api run start:dev`.
4. Run web: `npm --prefix apps/web run dev`.

## Roadmap (MVP)
- Authentication
- Publish/search trips
- Booking and payments
- Messaging
- Ratings
- Admin

## Contributing
See `CONTRIBUTING.md` for code style, testing, and PR guidelines.

## License
MIT

## Contact
Project owner / maintainer: TBD
