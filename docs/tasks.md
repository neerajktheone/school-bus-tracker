# Tasks – School Bus Tracking Platform

Use this file as a living backlog. Check items as they are completed and adjust as we learn.

## Phase 1 – Backend core and auth

- [ ] Initialize mono‑repo structure
  - [ ] Create /backend NestJS project (TypeScript).
  - [ ] Set up basic tooling (ESLint, Prettier, .editorconfig).
  - [ ] Add Docker Compose for Postgres and Redis.

- [ ] Data layer
  - [ ] Configure TypeORM (or Prisma) with Postgres.
  - [ ] Implement entities:
    - [ ] School
    - [ ] Bus
    - [ ] Route
    - [ ] Stop
    - [ ] Student
    - [ ] ParentUser
    - [ ] StudentParentLink
    - [ ] StudentRouteAssignment
    - [ ] DriverUser
    - [ ] RouteSession
    - [ ] Subscription
    - [ ] NotificationEvent
    - [ ] (optional later) LocationPing

- [ ] Auth module
  - [ ] JWT-based login for AdminUser/ParentUser/DriverUser.
  - [ ] Role-based guards for admin/parent/driver.
  - [ ] Magic-link login flow for parents:
    - [ ] Endpoint to request magic link.
    - [ ] Email sending via SendGrid (stub in dev).
    - [ ] Endpoint to consume magic link and issue JWT.

- [ ] Admin APIs (no fancy UI yet)
  - [ ] CRUD for School.
  - [ ] CRUD for Bus.
  - [ ] CRUD for Route.
  - [ ] CRUD for Stop.
  - [ ] CRUD for Student.
  - [ ] CRUD for ParentUser and StudentParentLink.
  - [ ] CRUD for DriverUser.
  - [ ] CRUD for StudentRouteAssignment.
  - [ ] Basic endpoint to list “routes assigned to this driver”.
  - [ ] Basic endpoint to list “children and their route/stop for this parent”.

- [ ] Basic configuration
  - [ ] Global school-level config (delay threshold, timezone) placeholder.
  - [ ] Seed script for dev data (one school, few buses/routes/students).

---

## Phase 2 – Driver app MVP

- [ ] Initialize React Native driver app (TypeScript)
  - [ ] Project bootstrap (CLI or Expo).
  - [ ] Setup navigation (react-navigation).
  - [ ] Basic theme + layout.

- [ ] Auth and route selection
  - [ ] Login screen calling backend /auth/login (driver).
  - [ ] Store JWT securely.
  - [ ] Screen to list routes assigned to driver (GET /driver/routes).
  - [ ] Screen to view route details (stops, description).

- [ ] Trip lifecycle and GPS streaming
  - [ ] Endpoint on backend to create RouteSession (start trip).
  - [ ] Endpoint or WebSocket event to end RouteSession.
  - [ ] Implement background/foreground location tracking in driver app.
  - [ ] Implement WebSocket client to send {tripId, lat, lng, speed, timestamp}.
  - [ ] Backend WebSocket/HTTP handler:
    - [ ] Authenticate driver connection.
    - [ ] Validate active RouteSession.
    - [ ] Write latest position to Redis keyed by route/session.
    - [ ] (Optional early) Append to LocationPing table for history.

- [ ] Basic monitoring endpoints
  - [ ] Admin endpoint to fetch “current location per active route”.
  - [ ] Simple JSON view for debugging (e.g. /debug/routes/active).

---

## Phase 3 – Parent app MVP

- [ ] Initialize React Native parent app (TypeScript)
  - [ ] Project bootstrap.
  - [ ] Navigation and basic shell.
  - [ ] Shared design system (if any) with driver app (optional at first).

- [ ] Auth and onboarding
  - [ ] Login screen for email/password.
  - [ ] Magic-link consumption flow (open from email and log user in).
  - [ ] Store JWT securely.

- [ ] Core parent features
  - [ ] Screen to list children (GET /parents/me/children).
  - [ ] Route details screen for a child:
    - [ ] Show route number and stop info.
    - [ ] Show scheduled pickup/dropoff times.
  - [ ] Map screen:
    - [ ] Display bus marker (live position).
    - [ ] Display route stops.
    - [ ] Show simple ETA and delay for child’s stop.

- [ ] Real-time updates to parent
  - [ ] Backend WebSocket channel (or polling endpoint) for parents:
    - [ ] Subscribe to route_id or child_id.
    - [ ] Receive {lat, lng, eta_to_stop, delay_minutes}.
  - [ ] Parent app WebSocket client, reconnect logic, basic error handling.

---

## Phase 4 – Subscriptions and alerts

- [ ] Stripe integration (backend)
  - [ ] Add Stripe SDK and config.
  - [ ] Implement Subscription entity logic.
  - [ ] Endpoint to create Checkout session for a parent.
  - [ ] Webhook handler to process subscription events.
  - [ ] Enforce subscription status in parent APIs (guard).

- [ ] Parent app subscription flow
  - [ ] UI to show current subscription status.
  - [ ] Button to “Manage subscription” → open Stripe Checkout / billing portal.
  - [ ] Refresh subscription status after successful payment.

- [ ] Delay detection and notifications
  - [ ] Implement ETA service using Google Directions (simple version).
  - [ ] Compute delay_minutes vs planned stop time.
  - [ ] When delay exceeds threshold:
    - [ ] Create NotificationEvent.
    - [ ] Send push (FCM/APNs).
    - [ ] Send email (SendGrid).
  - [ ] Parent in-app notifications screen to list past alerts.

---

## Phase 5 – Route planner MVP

- [ ] Geocoding
  - [ ] Service to geocode student home_address to geo_lat/geo_lng.
  - [ ] Batch endpoint or job to geocode all missing coordinates.

- [ ] Capacity-aware route planning
  - [ ] Implement simple clustering algorithm to group students under bus capacity.
  - [ ] Implement heuristic to order stops within a cluster (nearest-neighbor or similar).
  - [ ] Compute planned stop times using Maps Directions + dwell time.

- [ ] Admin route-planning endpoints
  - [ ] Endpoint to generate a proposed plan for a school.
  - [ ] Endpoint to inspect and accept a proposed plan.
  - [ ] On acceptance, write Routes, Stops, StudentRouteAssignments.

- [ ] Communications
  - [ ] Welcome email template including route, stop, and ETA.
  - [ ] Route update email when assignments or times change.

---

## Ongoing / cross-cutting tasks

- [ ] Logging and monitoring (at least structured logs).
- [ ] Basic error handling and validation everywhere.
- [ ] Unit tests for critical services (auth, ETA, subscription, notifications).
- [ ] Security hardening (JWT expiry/refresh, rate limiting, input validation).
- [ ] CI (GitHub Actions) to run tests and lint on push.

