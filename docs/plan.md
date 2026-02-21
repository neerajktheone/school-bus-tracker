# School Bus Tracking Platform – High-Level Plan

## 1. Product overview

Build a multi‑tenant school bus tracking platform with three primary user roles:

- Parents: Track their child’s school bus in (near) real time via mobile app, see ETA to stop, receive delay and route‑change alerts, manage subscription.
- Drivers: Use a mobile app to log in, select assigned route, start/end trips, and stream GPS location while driving.
- School admins: Use a web console to manage students, parents, buses, routes, capacity‑aware route planning, and communications.

The system is subscription‑based at the parent level (monthly plan), with per‑school onboarding and configuration.

---

## 2. High-level architecture

- Client apps
  - Parent app: React Native (iOS/Android). Shows child list, map with bus and stops, ETA, notifications, subscription status.
  - Driver app: React Native. Login, route selection, start/end trip, background GPS streaming.
  - Admin UI: initially can be a simple web UI or even NestJS Swagger + minimal front‑end; we can grow this later.

- Backend
  - Stack: Node.js + TypeScript, NestJS, REST + WebSockets.
  - Data: Postgres for relational data, Redis for real‑time positions and pub/sub.
  - External services:
    - Maps: Google Maps Platform (geocoding, directions, ETA).
    - Payments: Stripe subscriptions.
    - Email: SendGrid (or similar).
    - Push: FCM/APNs.

- Hosting
  - Cloud provider TBD (AWS/GCP/Azure), initial focus is on local development and clean separation of modules.
  - CI/CD via GitHub Actions (later).

---

## 3. Core domain model (initial)

Entities (to be refined as we implement):

- School
  - id, name, address, timezone, configuration (delay thresholds, school day times, etc.).

- Bus
  - id, school_id, plate/identifier, capacity, optional notes.

- Route
  - id, school_id, route_number (unique per school), bus_id, direction (to_school / from_school), active_flag, description.

- Stop
  - id, route_id, sequence_number, lat, lng, stop_name, planned_arrival_time, planned_departure_time.

- Student
  - id, school_id, name, grade, home_address, geo_lat, geo_lng, status (active/inactive).

- ParentUser
  - id, school_id, name, email, phone, password_hash or external_auth_id, notification_preferences.

- StudentParentLink
  - student_id, parent_id, relationship_type, primary_flag.

- StudentRouteAssignment
  - student_id, route_id, stop_id, effective_from, effective_to.

- DriverUser
  - id, school_id, name, phone, credentials, active_flag.

- RouteSession (Trip)
  - id, route_id, driver_id, scheduled_start_time, actual_start_time, actual_end_time, state (not_started/in_progress/completed), metadata.

- LocationPing (for history / diagnostics)
  - id, trip_id, timestamp, lat, lng, speed, heading (may be stored more sparsely or in a time‑series table).

- Subscription
  - id, parent_id, school_id, plan_id, status, renewal_date, stripe_customer_id, stripe_subscription_id.

- NotificationEvent
  - id, parent_id, student_id, route_id, type (delay_alert, approaching_stop, route_update, welcome, billing), channel (push/email/in‑app), payload, sent_at.

This is the initial relational model; we will refine fields and indexes as needed.

---

## 4. Key flows

### 4.1 Parent onboarding and access

1. School admin imports students and parent emails.
2. Admin assigns students to routes and stops (initially manually).
3. System sends welcome email to each parent with:
   - App download links.
   - Their child’s route number and stop details.
   - Scheduled pickup/dropoff times.
4. Parent sets password or uses magic link to log into the app.
5. Parent sees list of children and can view route, ETA, and subscription status.

### 4.2 Driver flow

1. Driver logs into driver app (phone + password or email/password).
2. App fetches list of routes assigned to that driver.
3. Driver selects a route and taps “Start trip”.
4. Backend creates RouteSession, driver app starts foreground + background GPS updates.
5. Driver completes route and taps “End trip”; session is marked completed.

### 4.3 Real-time tracking and ETA

1. Driver app sends GPS updates every N seconds to backend via WebSocket or HTTP.
2. Backend validates driver and active RouteSession.
3. Latest position is stored in Redis keyed by route_id (or trip_id).
4. ETA engine:
   - Uses last known bus position + route path to compute ETA to upcoming stops via Google Directions.
   - Computes delay vs planned times per stop.
5. Parent app:
   - Subscribes to updates via WebSocket or polls a REST endpoint.
   - Receives bus position + ETA + delay info for their child’s stop.
6. If delay exceeds configured threshold, a NotificationEvent is produced, and push/email/in‑app alert is sent.

### 4.4 Subscriptions and billing

1. Parent taps “Subscribe” in app.
2. Backend creates a Stripe Checkout session for that parent.
3. Parent completes payment in Stripe UI (webview or external browser).
4. Stripe webhook notifies backend of subscription status changes.
5. Backend updates Subscription record; parent’s tracking features are enabled only when status is active.

### 4.5 Route planning (later phase)

1. Admin uploads/updates student addresses.
2. System geocodes addresses to lat/lng.
3. Route planner:
   - Clusters students into groups based on geography and bus capacity.
   - Creates route candidates per bus with ordered stops.
   - Estimates travel times per segment using Maps Directions and assigns planned stop times.
4. Admin reviews and accepts plan, which writes Routes, Stops, and StudentRouteAssignments.
5. Parents are notified of new or updated routes and ETAs.

---

## 5. Phased implementation

**Phase 1 – Backend core and auth**

- NestJS project with Postgres + Redis.
- Entities and TypeORM mapping for core domain.
- Auth module (JWT for admin/parent/driver, parent magic‑link).
- Basic admin CRUD APIs (no UI yet) for schools, buses, routes, stops, students, parents, drivers, assignments.

**Phase 2 – Driver app MVP**

- React Native driver app:
  - Login, fetch driver’s routes, select route.
  - Start/end RouteSession.
  - Send GPS updates in foreground + background.

- Backend:
  - WebSocket/HTTP ingestion for LocationPings.
  - Save latest position per route/session in Redis.

**Phase 3 – Parent app MVP**

- React Native parent app:
  - Login (including magic‑link handling).
  - List children, view route details.
  - Map with bus position + stops.
  - Simple ETA (one‑step map API call).

- Backend:
  - Parent‑side WebSocket or polling endpoint for latest bus position + ETA.

**Phase 4 – Subscriptions and alerts**

- Stripe subscription integration (backend + parent app).
- Subscription gating for parent features.
- Delay detection and notifications (push/email/in‑app).
- Basic NotificationEvent logging.

**Phase 5 – Route planner MVP**

- Geocoding service.
- Capacity‑aware clustering and simple route construction.
- Admin endpoints to propose/accept routes.
- Welcome and route‑update emails incorporating ETA.

We will refine this plan as we implement and discover constraints.

