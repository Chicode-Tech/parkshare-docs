# ParkShare - Implementation Plan

**Version:** 1.0
**Last Updated:** December 31, 2024
**Project Timeline:** 15 weeks (January - April 2026)
**Target Launch:** February 28, 2026 (Soft Launch)
**Document Owner:** Technical Lead

---

## Executive Summary

This implementation plan outlines the development roadmap for ParkShare, a parking marketplace platform for condominium communities. The plan spans **15 weeks** divided into **9 phases**, delivering a production-ready application with core features for parking owners, renters, security guards, and property management offices.

**Key Objectives:**
- Deliver end-to-end parking booking and payment system
- Enable secure guard verification via QR codes
- Automate weekly payouts to parking owners
- Provide PMO oversight and analytics
- Launch at Brixton Place with 50+ owners and 200+ residents

**Current Status:** ✅ Entities and repositories created | ⏳ Service layer and integrations pending

**Critical Success Factors:**
1. Early integration with Xendit (payments) to derisk external dependencies
2. Robust booking conflict prevention using database row-level locking
3. Simple, reliable guard authentication and QR scanning
4. Thorough testing before production deployment

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Timeline & Milestones](#timeline--milestones)
3. [Phase Breakdown](#phase-breakdown)
4. [Task Dependencies & Critical Path](#task-dependencies--critical-path)
5. [Resource Requirements](#resource-requirements)
6. [Risk Matrix](#risk-matrix)
7. [Success Metrics](#success-metrics)
8. [Glossary](#glossary)

---

## Project Overview

### Scope

**In Scope:**
- User authentication and verification
- Parking slot listing and availability management
- Real-time slot search and booking
- Payment processing via Xendit (GCash, Maya, cards)
- QR code generation and guard verification
- Automated weekly payouts
- PMO admin dashboard and analytics
- SMS notifications via Semaphore
- File uploads via Cloudinary

**Out of Scope (Post-MVP):**
- Rating and review system
- In-app chat between users
- Advanced dispute resolution automation
- Mobile native applications (PWA only for MVP)
- Multi-property infrastructure (single property for launch)

### Technology Stack

- **Backend:** Java 25, Spring Boot 4.0, Virtual Threads
- **Database:** PostgreSQL 17 (primary), Redis 7.2 (cache/sessions)
- **Frontend:** React 18, Tailwind CSS, Vite
- **Infrastructure:** Railway (PaaS)
- **External Services:** Xendit (payments), Semaphore (SMS), Cloudinary (file storage)

### Team Structure

- **Full Stack Developer** (primary role)
- **AI Assistant** (Claude Code for accelerated development)
- **PMO Partner** (user acceptance testing, feedback)
- **Security Guards** (UAT for guard app)

---

## Timeline & Milestones

```
Week 1-4:   Foundation & Authentication
Week 5-6:   Parking Slot Management
Week 7:     Payment Integration
Week 8-9:   Core Booking Flow
Week 10:    Guard Verification
Week 11:    Owner Features
Week 12:    Admin/PMO Features
Week 13-14: Polish & Launch Prep
Week 15:    Soft Launch
```

### Major Milestones

| Milestone | Week | Deliverable | Success Criteria |
|-----------|------|-------------|------------------|
| **M1: Authentication Ready** | 4 | Users can register and login | - JWT auth working<br>- Email verification functional<br>- Profile management complete |
| **M2: Slot Management Ready** | 6 | Owners can list slots | - Slots created with pricing<br>- Availability calendar working<br>- Search returns available slots |
| **M3: Payments Integrated** | 7 | Payment flow functional | - Xendit sandbox working<br>- Webhooks handling payment status<br>- Escrow logic implemented |
| **M4: Booking Flow Complete** | 9 | End-to-end booking works | - Users can create bookings<br>- Conflicts prevented<br>- QR codes generated |
| **M5: Guard App Live** | 10 | Guards can verify guests | - Magic link login works<br>- QR scanning validates bookings<br>- Plate search functional |
| **M6: Payouts Automated** | 11 | Owners receive earnings | - Weekly payout job runs<br>- Xendit disbursements work<br>- Balance tracking accurate |
| **M7: Admin Dashboard Ready** | 12 | PMO has oversight | - User management functional<br>- Analytics dashboard live<br>- Guest verification list working |
| **M8: Production Ready** | 14 | Launch-ready application | - All tests passing<br>- Performance benchmarks met<br>- Security audit complete |
| **M9: Soft Launch** | 15 | Live at Brixton Place | - 20+ owners onboarded<br>- 50+ users registered<br>- First bookings completed |

---

## Phase Breakdown

---

## PHASE 1: Foundation & Authentication
**Duration:** 4 weeks (Weeks 1-4)
**Goal:** Secure, verified user access to the platform
**Team:** Backend Developer + Frontend Developer

---

### Task 1.1: Database Migration Setup

**ID:** `PARK-001`
**Priority:** 🔴 CRITICAL
**Effort:** 8 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Migrate from JPA auto-DDL to Flyway-managed database migrations to ensure schema version control and safe production deployments.

**Acceptance Criteria:**
- [ ] Flyway dependencies added to `build.gradle`
- [ ] Initial migration created for all existing entities (User, Property, ParkingSlot, Booking, Payment, Payout)
- [ ] Migration scripts validated against existing schema
- [ ] `spring.jpa.hibernate.ddl-auto` set to `validate` in `application.yml`
- [ ] Migration runs successfully on clean database
- [ ] Baseline migration tagged as `V1__initial_schema.sql`

**Technical Notes:**
- Follow naming convention: `V{version}__{description}.sql`
- Include indexes for foreign keys and frequently queried fields
- Add unique constraints (e.g., slot_number per property, booking_number)

---

### Task 1.2: JWT Authentication Implementation

**ID:** `PARK-002`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Implement JWT-based authentication with Spring Security, supporting access tokens (15-min expiry) and refresh tokens (7-day expiry).

**Acceptance Criteria:**
- [ ] Spring Security configured with JWT filter
- [ ] RS256 signature algorithm implemented (RSA key pair generation)
- [ ] `POST /api/v1/auth/login` endpoint returns access + refresh tokens
- [ ] `POST /api/v1/auth/refresh` endpoint validates refresh token and issues new access token
- [ ] `POST /api/v1/auth/logout` endpoint invalidates refresh token
- [ ] Password hashing using BCrypt (cost factor 12)
- [ ] Token claims include: userId, email, role, propertyId
- [ ] Unauthorized requests return 401 with clear error messages
- [ ] Unit tests for token generation, validation, expiration

**Technical Notes:**
- Store refresh tokens in Redis with 7-day TTL
- Use `@PreAuthorize` annotations for role-based access
- Implement custom `AuthenticationEntryPoint` for consistent error responses

---

### Task 1.3: User Registration Endpoint

**ID:** `PARK-003`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** `PARK-002`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Create user registration endpoint with email verification flow.

**Acceptance Criteria:**
- [ ] `POST /api/v1/auth/register` endpoint accepts email, password, phone, unit number
- [ ] Email uniqueness validation
- [ ] Phone number format validation (Philippine format: `+63XXXXXXXXXX`)
- [ ] Verification email sent with unique token (24-hour expiry)
- [ ] `GET /api/v1/auth/verify?token=xxx` endpoint verifies email
- [ ] User status set to `PENDING_VERIFICATION` after registration
- [ ] Verification token stored in Redis with TTL
- [ ] Email template created for verification message
- [ ] Integration test for full registration flow

**Technical Notes:**
- Use Bean Validation (`@Valid`, `@Email`, `@Pattern`)
- Send email asynchronously to avoid blocking registration response
- Token should be cryptographically secure (UUID or signed JWT)

---

### Task 1.4: User Verification by PMO

**ID:** `PARK-004`
**Priority:** HIGH
**Effort:** 8 hours
**Dependencies:** `PARK-003`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Enable PMO administrators to manually verify users and view residency proof documents.

**Acceptance Criteria:**
- [ ] `PATCH /api/v1/admin/users/{id}/verify` endpoint (admin only)
- [ ] Sets `isVerified=true`, `verifiedAt`, `verifiedBy`
- [ ] `PATCH /api/v1/admin/users/{id}/reject` endpoint with reason
- [ ] `GET /api/v1/admin/users/pending` returns users needing verification
- [ ] View uploaded residency proof (Cloudinary URL)
- [ ] Notification sent to user on verification (email/SMS)
- [ ] Audit log entry created for verification action

**Technical Notes:**
- Restrict access to users with `ROLE_ADMIN`
- Log all verification actions for compliance

---

### Task 1.5: Property Management & Multi-Tenancy

**ID:** `PARK-005`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** `PARK-002`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Implement property-based multi-tenancy to isolate data by subdomain (e.g., `bxp.parkshare.com`).

**Acceptance Criteria:**
- [ ] Servlet filter extracts subdomain from request
- [ ] `PropertyContext` ThreadLocal stores current property ID
- [ ] All repository queries scoped to current property
- [ ] `@PropertyScoped` custom annotation for automatic filtering
- [ ] Property configuration loaded on application startup
- [ ] Property settings endpoint: `GET /api/v1/property/settings`
- [ ] Invalid subdomain returns 404 with helpful error
- [ ] Unit tests verify data isolation between properties

**Technical Notes:**
- Use Spring AOP to inject property filter into JPA queries
- Cache property configuration in Redis for performance
- Consider Hibernate filters as alternative approach

---

### Task 1.6: User Profile Management

**ID:** `PARK-006`
**Priority:** HIGH
**Effort:** 10 hours
**Dependencies:** `PARK-002`, `PARK-005`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Create endpoints for users to view and update their profiles.

**Acceptance Criteria:**
- [ ] `GET /api/v1/users/me` returns current user profile
- [ ] `PATCH /api/v1/users/me` updates profile (name, phone, unit number)
- [ ] Email and password change require re-authentication
- [ ] Profile DTO excludes sensitive fields (password hash)
- [ ] Validation for all updatable fields
- [ ] Optimistic locking prevents concurrent update conflicts
- [ ] Unit tests for profile update scenarios

---

### Task 1.7: Cloudinary File Upload Integration

**ID:** `PARK-007`
**Priority:** HIGH
**Effort:** 8 hours
**Dependencies:** `PARK-006`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Integrate Cloudinary for profile photo and residency proof uploads.

**Acceptance Criteria:**
- [ ] Cloudinary SDK configured with API credentials
- [ ] `POST /api/v1/uploads/profile-photo` endpoint uploads and returns URL
- [ ] `POST /api/v1/uploads/residency-proof` endpoint uploads document
- [ ] Image validation (file type, size limit: 5MB)
- [ ] Automatic image optimization (WebP conversion, resize)
- [ ] File deletion when user removes photo
- [ ] Secure upload signatures (prevent unauthorized uploads)
- [ ] Error handling for upload failures

**Technical Notes:**
- Use signed upload URLs to prevent abuse
- Store Cloudinary URL in User entity (not binary data in DB)

---

### Task 1.8: Frontend - Authentication Pages

**ID:** `PARK-008`
**Priority:** 🔴 CRITICAL
**Effort:** 20 hours
**Dependencies:** `PARK-002`, `PARK-003`
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Build React pages for registration, login, email verification, and password reset.

**Acceptance Criteria:**
- [ ] Registration form with client-side validation
- [ ] Login form with "Remember Me" option
- [ ] Email verification landing page
- [ ] Password reset flow (request + confirm)
- [ ] Error messages displayed for API failures
- [ ] Loading states during API calls
- [ ] Redirect to dashboard after successful login
- [ ] Tokens stored securely (HttpOnly cookies or secure storage)
- [ ] Responsive design (mobile-first)

**Technical Notes:**
- Use React Hook Form for form management
- Use Zustand for auth state management
- Implement protected route wrapper for authenticated pages

---

### Task 1.9: Frontend - Profile Management

**ID:** `PARK-009`
**Priority:** MEDIUM
**Effort:** 12 hours
**Dependencies:** `PARK-006`, `PARK-007`, `PARK-008`
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Create user profile page with photo upload and editable fields.

**Acceptance Criteria:**
- [ ] Profile page displays current user data
- [ ] Edit mode for name, phone, unit number
- [ ] Profile photo upload with preview
- [ ] Residency proof upload (if pending verification)
- [ ] Save button calls API and shows success/error
- [ ] Optimistic UI updates
- [ ] Image cropper for profile photos
- [ ] Responsive layout

---

### Phase 1 Milestone: M1 - Authentication Ready

**Completion Criteria:**
- All Phase 1 tasks marked complete
- Users can register with email verification
- Users can login and receive JWT tokens
- Profile management fully functional
- Property multi-tenancy working
- All unit and integration tests passing

**Demo Scenario:**
1. User registers with email/password
2. User verifies email via link
3. PMO admin verifies user residency
4. User logs in successfully
5. User updates profile with photo

---

## PHASE 2: Parking Slot Management
**Duration:** 2 weeks (Weeks 5-6)
**Goal:** Owners can list and manage parking slots; renters can search
**Team:** Backend Developer + Frontend Developer

---

### Task 2.1: Parking Slot CRUD Service

**ID:** `PARK-010`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** `PARK-005`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Implement service layer for creating, reading, updating, and deactivating parking slots.

**Acceptance Criteria:**
- [ ] `POST /api/v1/slots` creates new slot with validation
- [ ] `GET /api/v1/slots` lists user's owned slots
- [ ] `GET /api/v1/slots/{id}` returns slot details
- [ ] `PATCH /api/v1/slots/{id}` updates pricing and vehicle types
- [ ] `DELETE /api/v1/slots/{id}` soft-deletes (sets active=false)
- [ ] Ownership validation (users can only modify their own slots)
- [ ] Slot number uniqueness per property
- [ ] Pricing validation (₱10-100 range)
- [ ] Unit tests with Mockito

**Technical Notes:**
- Slot format: `A3045` (Tower A, Basement 3, Slot 045)
- Vehicle types: Multi-select (Motorcycle, Compact, Sedan, SUV, Van)

---

### Task 2.2: Availability Management Service

**ID:** `PARK-011`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** `PARK-010`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Enable owners to set one-time and recurring availability for their parking slots.

**Acceptance Criteria:**
- [ ] `POST /api/v1/slots/{id}/availability` accepts date range + time slots
- [ ] Support for one-time availability (specific dates)
- [ ] Support for recurring availability (weekly schedule: "Mon-Fri 8am-6pm")
- [ ] `GET /api/v1/slots/{id}/availability?start=DATE&end=DATE` returns calendar view
- [ ] `DELETE /api/v1/slots/{id}/availability/{availabilityId}` removes availability
- [ ] Prevent blocking if booking exists for that time
- [ ] Overlapping availability detection and merge
- [ ] Store availability in separate `slot_availability` table
- [ ] Integration tests with Testcontainers

**Technical Notes:**
- Use PostgreSQL `tsrange` or separate start/end datetime columns
- Index on slot_id + start_datetime for fast queries

---

### Task 2.3: Slot Search with Conflict Detection

**ID:** `PARK-012`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** `PARK-011`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Implement search endpoint that finds available slots based on date, time, and vehicle type.

**Acceptance Criteria:**
- [ ] `GET /api/v1/slots/search?date=DATE&startTime=TIME&duration=HOURS&vehicleType=TYPE`
- [ ] Query joins availability and bookings to find truly available slots
- [ ] Exclude slots with existing bookings in requested time range
- [ ] Filter by vehicle type compatibility
- [ ] Sort by price (low to high), proximity, or popularity
- [ ] Pagination support (default 20 per page)
- [ ] Response includes slot details, owner info (first + last initial), total price
- [ ] Performance optimization (indexes, query plan analysis)
- [ ] Max duration validation (72 hours)

**Technical Notes:**
- Complex SQL query with JOINs and subqueries
- Consider materialized view for popular time slots
- Cache frequently searched dates in Redis

---

### Task 2.4: Frontend - Create Slot Flow

**ID:** `PARK-013`
**Priority:** HIGH
**Effort:** 16 hours
**Dependencies:** `PARK-010`
**Assignee:** Frontend Developer
**Risk:** MEDIUM

**Description:**
Build UI for owners to list parking slots with interactive parking map.

**Acceptance Criteria:**
- [ ] Multi-step form (slot selection → details → pricing)
- [ ] Interactive parking map (click to select slot number)
- [ ] Vehicle type multi-select checkboxes
- [ ] Pricing inputs for cars and motorcycles (conditional on vehicle type)
- [ ] Location notes textarea (optional)
- [ ] Form validation with error messages
- [ ] Success screen after slot creation
- [ ] Redirect to slot management dashboard

**Technical Notes:**
- Use React Hook Form for multi-step form
- SVG-based parking map with clickable zones

---

### Task 2.5: Frontend - Availability Calendar

**ID:** `PARK-014`
**Priority:** HIGH
**Effort:** 20 hours
**Dependencies:** `PARK-011`, `PARK-013`
**Assignee:** Frontend Developer
**Risk:** MEDIUM

**Description:**
Create calendar interface for owners to set and manage slot availability.

**Acceptance Criteria:**
- [ ] Monthly/weekly calendar views
- [ ] Click date to set time range availability
- [ ] Recurring schedule setup (weekday selector + time picker)
- [ ] Color coding: Gray (unavailable), Green (available), Blue (booked)
- [ ] Quick actions: "Available today", "Available this week"
- [ ] Edit/delete existing availability
- [ ] Visual indication of bookings (prevent deletion)
- [ ] Mobile-friendly touch interactions

**Technical Notes:**
- Consider using `react-big-calendar` or custom calendar component
- Optimistic UI updates with rollback on error

---

### Task 2.6: Frontend - Slot Search Interface

**ID:** `PARK-015`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** `PARK-012`
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Build search form and results page for renters to find available parking.

**Acceptance Criteria:**
- [ ] Search form: vehicle type, date picker, time picker, duration selector
- [ ] Results displayed as cards/list with slot details
- [ ] Each result shows: slot number, location, rate, total price, owner info
- [ ] "View on Map" button for each slot
- [ ] Sort dropdown (price, location, popularity)
- [ ] Filter sidebar (tower, price range)
- [ ] Empty state when no results
- [ ] Loading skeleton during search
- [ ] Mobile-responsive grid/list

---

### Phase 2 Milestone: M2 - Slot Management Ready

**Completion Criteria:**
- Owners can create slots with pricing
- Availability calendar fully functional
- Search returns accurate available slots
- All conflict detection working
- UI responsive and intuitive

**Demo Scenario:**
1. Owner lists parking slot A3045 with ₱25/hr rate
2. Owner sets availability: weekdays 8am-6pm
3. Renter searches for parking on Tuesday 2pm-5pm
4. Slot A3045 appears in results with ₱75 total price
5. Slot correctly excluded if already booked

---

## PHASE 3: Payment Integration
**Duration:** 1 week (Week 7)
**Goal:** Secure payment processing via Xendit
**Team:** Backend Developer

---

### Task 3.1: Xendit Payment Invoice Creation

**ID:** `PARK-016`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** HIGH

**Description:**
Integrate Xendit API to create payment invoices for bookings.

**Acceptance Criteria:**
- [ ] Xendit SDK added to dependencies
- [ ] Configuration: `parkshare.xendit.api-key`, `parkshare.xendit.base-url`
- [ ] `POST /api/v1/payments/invoice` creates Xendit invoice
- [ ] Invoice includes: booking ID, amount, description, success URL, failure URL
- [ ] Payment methods enabled: GCash, Maya, cards
- [ ] Invoice URL returned to client for redirect
- [ ] Payment record created in database (status: PENDING)
- [ ] Exponential backoff retry for API failures (3 attempts)
- [ ] Unit tests with mocked Xendit client

**Technical Notes:**
- Use Xendit Invoice API: https://developers.xendit.co/api-reference/#create-invoice
- Store `xendit_invoice_id` for tracking
- Set invoice expiry to 24 hours

---

### Task 3.2: Xendit Webhook Handler

**ID:** `PARK-017`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** `PARK-016`
**Assignee:** Backend Developer
**Risk:** HIGH

**Description:**
Handle payment status updates from Xendit via webhooks.

**Acceptance Criteria:**
- [ ] `POST /api/v1/webhooks/xendit` endpoint (public, no auth)
- [ ] Webhook signature verification (HMAC)
- [ ] Event types handled: `invoice.paid`, `invoice.expired`, `invoice.failed`
- [ ] Update Payment entity status based on event
- [ ] Idempotent processing (prevent duplicate handling)
- [ ] Move booking to CONFIRMED status on payment success
- [ ] Release funds to escrow (internal ledger update)
- [ ] Send confirmation notification (SMS + email)
- [ ] Log all webhook events for debugging
- [ ] Integration tests with Xendit sandbox

**Technical Notes:**
- Verify webhook signature: `X-CALLBACK-TOKEN` header
- Use database transaction to ensure atomicity
- Consider async processing with Redis queue for reliability

---

### Task 3.3: Escrow Logic Implementation

**ID:** `PARK-018`
**Priority:** HIGH
**Effort:** 12 hours
**Dependencies:** `PARK-017`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Implement escrow pattern to hold payment until booking completes.

**Acceptance Criteria:**
- [ ] Payment status: PENDING → ESCROWED → RELEASED
- [ ] Funds held in Xendit until rental time ends
- [ ] When booking ends, update Payment status to RELEASED
- [ ] Credit owner's internal balance (net of 10% platform fee)
- [ ] Handle refund scenarios (cancellation, disputes)
- [ ] Transaction ledger table tracks all balance changes
- [ ] Reconciliation report compares internal ledger vs Xendit

**Technical Notes:**
- Xendit holds funds automatically; we track state in our DB
- Release timing: when booking `end_datetime` passes
- Use scheduled job to check completed bookings and release payments

---

### Task 3.4: Payment Testing Infrastructure

**ID:** `PARK-019`
**Priority:** MEDIUM
**Effort:** 8 hours
**Dependencies:** `PARK-016`, `PARK-017`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Set up testing tools for Xendit integration in sandbox environment.

**Acceptance Criteria:**
- [ ] Xendit sandbox account configured
- [ ] Test API keys in `application-test.yml`
- [ ] Webhook forwarding tool (e.g., ngrok) for local testing
- [ ] Mock payment scenarios documented
- [ ] Automated tests for webhook handling
- [ ] Test cases: successful payment, failed payment, expired invoice
- [ ] Postman collection for manual testing

---

### Phase 3 Milestone: M3 - Payments Integrated

**Completion Criteria:**
- Xendit invoice creation working
- Webhooks processing payment events
- Escrow logic tracks funds correctly
- All tests passing in sandbox

**Demo Scenario:**
1. User initiates booking (creates payment invoice)
2. User redirected to Xendit payment page
3. User pays via GCash (sandbox)
4. Webhook received, payment marked ESCROWED
5. Booking status updated to CONFIRMED

---

## PHASE 4: Core Booking Flow
**Duration:** 2 weeks (Weeks 8-9)
**Goal:** End-to-end booking creation with QR codes
**Team:** Backend Developer + Frontend Developer

---

### Task 4.1: Booking Creation with Conflict Prevention

**ID:** `PARK-020`
**Priority:** 🔴 CRITICAL
**Effort:** 20 hours
**Dependencies:** `PARK-012`, `PARK-016`
**Assignee:** Backend Developer
**Risk:** HIGH

**Description:**
Implement booking creation with database-level conflict prevention.

**Acceptance Criteria:**
- [ ] `POST /api/v1/bookings` accepts slot, datetime range, guest/vehicle details
- [ ] Validate booking duration (1-72 hours)
- [ ] Use PostgreSQL row-level locking: `SELECT FOR UPDATE`
- [ ] Check slot availability before creating booking
- [ ] Prevent double-booking with unique constraint
- [ ] Create booking with status: PENDING_PAYMENT
- [ ] Trigger payment invoice creation
- [ ] Return booking ID and payment URL
- [ ] Concurrent request tests (simulate race conditions)
- [ ] Database deadlock handling with retry logic

**Technical Notes:**
- Lock slot availability row during transaction
- Unique constraint: `UNIQUE(slot_id, start_datetime, end_datetime)` where status IN (CONFIRMED, ACTIVE)
- Use pessimistic locking to prevent conflicts

---

### Task 4.2: Booking Lifecycle Management

**ID:** `PARK-021`
**Priority:** HIGH
**Effort:** 12 hours
**Dependencies:** `PARK-020`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Manage booking status transitions and cancellations.

**Acceptance Criteria:**
- [ ] Booking states: PENDING_PAYMENT → CONFIRMED → ACTIVE → COMPLETED
- [ ] `PATCH /api/v1/bookings/{id}/cancel` cancels booking
- [ ] Cancellation rules: free if >1 hour before start, no refund after
- [ ] Automatic refund via Xendit on cancellation
- [ ] Scheduled job transitions CONFIRMED → ACTIVE at start time
- [ ] Scheduled job transitions ACTIVE → COMPLETED at end time
- [ ] Notification sent on each state transition
- [ ] Owner notified when booking canceled

**Technical Notes:**
- Use Spring `@Scheduled` for batch status updates
- Run every 5 minutes to check bookings needing status change

---

### Task 4.3: QR Code Generation

**ID:** `PARK-022`
**Priority:** 🔴 CRITICAL
**Effort:** 8 hours
**Dependencies:** `PARK-020`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Generate unique QR codes for each confirmed booking.

**Acceptance Criteria:**
- [ ] QR code generated on booking confirmation (payment success)
- [ ] QR payload: signed JWT with booking ID, guest name, plate, valid until
- [ ] `GET /api/v1/bookings/{id}/qr` returns QR code as PNG image
- [ ] QR code size: 512x512 pixels
- [ ] Include ParkShare branding in QR image
- [ ] QR expires after booking end time
- [ ] Unit tests for QR generation and validation

**Technical Notes:**
- Use `zxing` library for QR code generation
- Sign QR payload with same RSA key as JWT tokens
- Cache generated QR images in Redis for performance

---

### Task 4.4: My Bookings Endpoints

**ID:** `PARK-023`
**Priority:** MEDIUM
**Effort:** 8 hours
**Dependencies:** `PARK-020`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Provide endpoints for users to view their bookings.

**Acceptance Criteria:**
- [ ] `GET /api/v1/bookings/renter` returns bookings I made
- [ ] `GET /api/v1/bookings/owner` returns bookings for my slots
- [ ] Filter by status: upcoming, active, completed
- [ ] Sort by date (newest first)
- [ ] Pagination support
- [ ] Include slot details, guest info, payment status
- [ ] Response time < 200ms (use indexes)

---

### Task 4.5: Frontend - Booking Flow UI

**ID:** `PARK-024`
**Priority:** 🔴 CRITICAL
**Effort:** 24 hours
**Dependencies:** `PARK-020`, `PARK-022`
**Assignee:** Frontend Developer
**Risk:** MEDIUM

**Description:**
Build multi-step booking form from slot selection to payment confirmation.

**Acceptance Criteria:**
- [ ] Step 1: Slot detail view with booking summary
- [ ] Step 2: Guest details form (name, phone, vehicle info)
- [ ] Step 3: Review screen with total price and terms checkbox
- [ ] Step 4: Payment redirect to Xendit
- [ ] Step 5: Confirmation screen with QR code display
- [ ] QR code download button (PNG)
- [ ] QR code share button (SMS, email, WhatsApp)
- [ ] Error handling for payment failures
- [ ] Loading states between steps
- [ ] Mobile-optimized flow

**Technical Notes:**
- Use state machine pattern for step navigation
- Poll booking status after payment redirect to detect success
- Store booking in localStorage during flow to prevent loss

---

### Task 4.6: Frontend - Booking Management Dashboard

**ID:** `PARK-025`
**Priority:** HIGH
**Effort:** 16 hours
**Dependencies:** `PARK-023`, `PARK-024`
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Create dashboard for users to view and manage bookings.

**Acceptance Criteria:**
- [ ] Tabs: Upcoming, Active, History
- [ ] Booking cards show key details (date, time, slot, status)
- [ ] Click to expand full details
- [ ] QR code accessible from booking detail
- [ ] Cancel button (conditionally shown based on time)
- [ ] Countdown timer for active bookings
- [ ] Empty states for each tab
- [ ] Pull-to-refresh on mobile

---

### Phase 4 Milestone: M4 - Booking Flow Complete

**Completion Criteria:**
- End-to-end booking creation working
- Conflict prevention validated under load
- QR codes generated and displayable
- Cancellation and refunds functional
- UI polished and responsive

**Demo Scenario:**
1. Renter searches and selects slot
2. Fills guest/vehicle details
3. Reviews and accepts terms
4. Completes payment via GCash
5. Receives QR code confirmation
6. Can view booking in dashboard

---

## PHASE 5: Guard Verification
**Duration:** 1 week (Week 10)
**Goal:** Guards can verify guests via QR or plate search
**Team:** Full Stack Developer

---

### Task 5.1: Magic Link Authentication for Guards

**ID:** `PARK-026`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Implement passwordless authentication for guards using SMS magic links.

**Acceptance Criteria:**
- [ ] `POST /api/v1/guard/login` accepts phone number
- [ ] Generate unique token (UUID) and store in Redis (15-min TTL)
- [ ] Send SMS via Semaphore with login link
- [ ] `GET /api/v1/guard/login/verify?token=xxx` validates token
- [ ] Token one-time use (delete after validation)
- [ ] Create 12-hour session on successful verification
- [ ] Guard role assigned automatically
- [ ] PMO can add/remove guard phone numbers
- [ ] Rate limiting: max 3 login requests per 15 minutes

**Technical Notes:**
- SMS template: "ParkShare Guard Login: {url} - Expires in 15 minutes"
- Use Redis for token storage and session management
- Semaphore API: https://semaphore.co/docs

---

### Task 5.2: QR Code Scanning & Validation

**ID:** `PARK-027`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** `PARK-022`, `PARK-026`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Create endpoint for guards to validate booking QR codes.

**Acceptance Criteria:**
- [ ] `POST /api/v1/guard/scan` accepts QR payload (JWT)
- [ ] Verify JWT signature and expiration
- [ ] Check booking status (must be CONFIRMED or ACTIVE)
- [ ] Check current time within booking window
- [ ] Response: VALID (allow entry), INVALID (deny entry), EXPIRED
- [ ] Log check-in event with guard ID and timestamp
- [ ] Update booking status to ACTIVE on first scan
- [ ] Return guest details, vehicle info, slot location
- [ ] Handle expired bookings gracefully

**Technical Notes:**
- Return detailed error codes for different failure scenarios
- Consider offline mode (pre-fetch today's bookings for PWA)

---

### Task 5.3: Manual Plate Search

**ID:** `PARK-028`
**Priority:** HIGH
**Effort:** 6 hours
**Dependencies:** `PARK-026`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Provide fallback search by license plate for guards.

**Acceptance Criteria:**
- [ ] `GET /api/v1/guard/search?plate=ABC1234` searches bookings
- [ ] Case-insensitive search
- [ ] Return active bookings matching plate
- [ ] Include guest details and slot info
- [ ] Allow check-in from search results
- [ ] No results message if plate not found

---

### Task 5.4: Guard PWA Frontend

**ID:** `PARK-029`
**Priority:** 🔴 CRITICAL
**Effort:** 20 hours
**Dependencies:** `PARK-026`, `PARK-027`, `PARK-028`
**Assignee:** Frontend Developer
**Risk:** MEDIUM

**Description:**
Build ultra-simple Progressive Web App for guards.

**Acceptance Criteria:**
- [ ] PWA manifest for home screen installation
- [ ] Service worker for offline capability
- [ ] Magic link login screen
- [ ] Home screen: large "Scan QR" button + "Search by Plate" button
- [ ] Camera integration for QR scanning
- [ ] Scan result screen: VALID (green) or INVALID (red)
- [ ] Guest details displayed on valid scan
- [ ] "Allow Entry" confirmation button
- [ ] Manual plate search interface
- [ ] Parking map view (all levels)
- [ ] Recent activity log (last 10 scans)
- [ ] Logout button
- [ ] Large touch targets (minimum 44x44px)

**Technical Notes:**
- Use `react-qr-reader` for camera QR scanning
- Design for one-handed operation
- Minimal text, maximum visual clarity (green/red indicators)

---

### Phase 5 Milestone: M5 - Guard App Live

**Completion Criteria:**
- Magic link login working reliably
- QR scanning validates bookings correctly
- Plate search returns accurate results
- PWA installable and offline-capable
- Guards trained and comfortable using app

**Demo Scenario:**
1. Guard requests magic link via SMS
2. Guard clicks link and logs in (12h session)
3. Guest arrives and shows QR code
4. Guard scans QR, sees "VALID - Allow Entry"
5. Guest details displayed (name, plate, slot)
6. Guard confirms entry, guest proceeds to parking

---

## PHASE 6: Owner Features
**Duration:** 1 week (Week 11)
**Goal:** Owners can track bookings, earnings, and receive payouts
**Team:** Backend Developer + Frontend Developer

---

### Task 6.1: Owner Booking Views

**ID:** `PARK-030`
**Priority:** HIGH
**Effort:** 8 hours
**Dependencies:** `PARK-023`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Provide detailed booking information for parking slot owners.

**Acceptance Criteria:**
- [ ] `GET /api/v1/bookings/owner/upcoming` lists future bookings
- [ ] `GET /api/v1/bookings/owner/active` lists ongoing bookings
- [ ] `GET /api/v1/bookings/owner/history` lists completed bookings
- [ ] Include renter info (first + last initial until confirmed)
- [ ] Full guest details visible after confirmation
- [ ] Earnings breakdown per booking (gross, fee, net)
- [ ] Filter by slot ID, date range
- [ ] Sort by date, earnings

---

### Task 6.2: Earnings & Balance Tracking

**ID:** `PARK-031`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** `PARK-018`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Track owner earnings and prepare for weekly payouts.

**Acceptance Criteria:**
- [ ] `GET /api/v1/earnings/balance` returns current balance
- [ ] Balance updated when booking completes (end time passes)
- [ ] Platform fee (10%) deducted automatically
- [ ] `GET /api/v1/earnings/this-week` shows running total
- [ ] `GET /api/v1/earnings/history` lists past payouts
- [ ] Transaction ledger tracks all credits/debits
- [ ] Reconciliation endpoint for admin

**Technical Notes:**
- Booking completion triggers balance credit via scheduled job
- Use database transactions for balance updates
- Consider double-entry bookkeeping pattern

---

### Task 6.3: Weekly Payout Automation

**ID:** `PARK-032`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** `PARK-031`
**Assignee:** Backend Developer
**Risk:** HIGH

**Description:**
Automate weekly payout disbursements to owners via Xendit.

**Acceptance Criteria:**
- [ ] Scheduled job runs every Friday at midnight
- [ ] Query all owners with balance >= ₱50
- [ ] Create Xendit disbursement for each owner
- [ ] Disbursement to GCash or Maya (owner's linked account)
- [ ] Update payout record with Xendit ID and status
- [ ] Handle disbursement failures with retry logic
- [ ] Notify owner via SMS when payout sent
- [ ] Admin report of all payouts processed
- [ ] Dry-run mode for testing

**Technical Notes:**
- Use Xendit Disbursement API
- Cron expression: `0 0 * * FRI`
- Log all payout attempts for audit trail

---

### Task 6.4: Notification Service

**ID:** `PARK-033`
**Priority:** HIGH
**Effort:** 12 hours
**Dependencies:** `PARK-026` (Semaphore setup)
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Send SMS and email notifications for key events.

**Acceptance Criteria:**
- [ ] Notification templates: booking confirmed, guest checked in, booking completed, payout sent
- [ ] SMS via Semaphore with retry logic
- [ ] Email via SMTP (or SendGrid)
- [ ] Async processing (don't block main flow)
- [ ] Failed notification logging
- [ ] User preferences for notification channels (future)

**Technical Notes:**
- Use Spring's `@Async` for asynchronous sending
- Consider Redis queue for reliability
- Template variables: {userName}, {slotNumber}, {amount}, etc.

---

### Task 6.5: Frontend - Owner Dashboard

**ID:** `PARK-034`
**Priority:** HIGH
**Effort:** 20 hours
**Dependencies:** `PARK-030`, `PARK-031`
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Create comprehensive dashboard for parking slot owners.

**Acceptance Criteria:**
- [ ] Overview cards: upcoming bookings count, this week earnings, next payout date
- [ ] Upcoming bookings list with expand/collapse
- [ ] Active bookings with countdown timers
- [ ] Booking history table with search/filter
- [ ] Cancel booking modal (with confirmation)
- [ ] Booking detail modal (guest info, vehicle, earnings)
- [ ] Real-time status updates (polling or WebSocket)
- [ ] Mobile-responsive layout

---

### Task 6.6: Frontend - Earnings Page

**ID:** `PARK-035`
**Priority:** HIGH
**Effort:** 16 hours
**Dependencies:** `PARK-031`, `PARK-032`
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Build earnings and payout history interface.

**Acceptance Criteria:**
- [ ] Current balance prominently displayed
- [ ] This week earnings with breakdown
- [ ] Next payout date countdown
- [ ] Payout history table (date, amount, status)
- [ ] Transaction detail modal (booking ID, guest, gross/fee/net)
- [ ] Download statement button (PDF)
- [ ] Charts for earnings over time (optional)

---

### Phase 6 Milestone: M6 - Payouts Automated

**Completion Criteria:**
- Owners can view all bookings for their slots
- Earnings tracked accurately with fee deduction
- Weekly payout job runs successfully
- Notifications sent reliably
- Owner dashboard fully functional

**Demo Scenario:**
1. Booking completes (3-hour rental)
2. Owner balance credited ₱54 (₱60 - 10% fee)
3. Friday midnight: payout job runs
4. ₱54 transferred to owner's GCash
5. Owner receives SMS: "ParkShare payout: ₱54"
6. Payout visible in earnings history

---

## PHASE 7: Admin/PMO Features
**Duration:** 1 week (Week 12)
**Goal:** PMO oversight and property management tools
**Team:** Backend Developer + Frontend Developer

---

### Task 7.1: User Management Endpoints

**ID:** `PARK-036`
**Priority:** HIGH
**Effort:** 10 hours
**Dependencies:** `PARK-004`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Admin endpoints for managing users.

**Acceptance Criteria:**
- [ ] `GET /api/v1/admin/users` lists all users with search/filter
- [ ] `GET /api/v1/admin/users/{id}` returns full user profile
- [ ] `PATCH /api/v1/admin/users/{id}/block` blocks user (with reason)
- [ ] `PATCH /api/v1/admin/users/{id}/unblock` unblocks user
- [ ] Blocking cancels all active bookings (as owner and renter)
- [ ] `GET /api/v1/admin/users/pending` returns unverified users
- [ ] Filter: role (owner/renter/both), status (active/blocked), date
- [ ] Search by name, email, unit number
- [ ] Audit log for all admin actions

---

### Task 7.2: Analytics Dashboard Endpoints

**ID:** `PARK-037`
**Priority:** MEDIUM
**Effort:** 12 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Provide metrics and analytics for PMO.

**Acceptance Criteria:**
- [ ] `GET /api/v1/admin/analytics/overview` returns key metrics
  - Total users, active bookings, today's bookings, GMV
- [ ] `GET /api/v1/admin/analytics/bookings?start=DATE&end=DATE` time series
- [ ] Completion rate, cancellation rate, avg duration
- [ ] Utilization metrics (% of slots shared, occupancy rate)
- [ ] Revenue breakdown (GMV, platform fees)
- [ ] Top owners and renters (by booking count)
- [ ] Peak hours/days analysis
- [ ] Export to CSV/Excel

**Technical Notes:**
- Use database aggregation queries
- Consider materialized views for performance
- Cache results in Redis (5-minute TTL)

---

### Task 7.3: Active Bookings & Guest List

**ID:** `PARK-038`
**Priority:** MEDIUM
**Effort:** 6 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Real-time view of active bookings for PMO monitoring.

**Acceptance Criteria:**
- [ ] `GET /api/v1/admin/bookings/active` lists currently active bookings
- [ ] Include: guest name, vehicle, slot, owner, check-in time, ends at
- [ ] `GET /api/v1/admin/bookings/today` lists all bookings for today
- [ ] Search by guest name, plate number, slot
- [ ] QR code thumbnail for backup verification
- [ ] Export to CSV

---

### Task 7.4: Frontend - Admin Dashboard

**ID:** `PARK-039`
**Priority:** HIGH
**Effort:** 24 hours
**Dependencies:** `PARK-036`, `PARK-037`, `PARK-038`
**Assignee:** Frontend Developer
**Risk:** MEDIUM

**Description:**
Build comprehensive admin panel for PMO.

**Acceptance Criteria:**
- [ ] Dashboard homepage with overview cards
- [ ] User management page: table with search, filter, block/unblock actions
- [ ] User detail modal: full profile, booking history, verification status
- [ ] Analytics page: charts and metrics
- [ ] Active bookings table with real-time updates
- [ ] Guest verification list for today
- [ ] Settings page: property info, parking map upload
- [ ] Role-based UI (only admins see admin menu)
- [ ] Responsive layout (desktop-optimized)

**Technical Notes:**
- Use chart library (Recharts, Chart.js)
- Implement table pagination and sorting
- Consider WebSocket for real-time active bookings

---

### Phase 7 Milestone: M7 - Admin Dashboard Ready

**Completion Criteria:**
- PMO can manage users (verify, block, unblock)
- Analytics dashboard displays key metrics
- Active bookings visible in real-time
- Guest verification list functional
- All admin actions logged

**Demo Scenario:**
1. PMO logs into admin panel
2. Views dashboard: 5 active bookings, 18 today, ₱810 GMV
3. Clicks into active bookings table
4. Sees real-time check-in events
5. Searches for guest by plate number
6. Verifies pending user with residency proof

---

## PHASE 8: Polish & Launch Prep
**Duration:** 2 weeks (Weeks 13-14)
**Goal:** Production-ready application
**Team:** Full Stack Developer + QA

---

### Task 8.1: Dispute Handling (Basic)

**ID:** `PARK-040`
**Priority:** MEDIUM
**Effort:** 12 hours
**Dependencies:** `PARK-021`
**Assignee:** Backend Developer
**Risk:** LOW

**Description:**
Allow renters to report issues with bookings.

**Acceptance Criteria:**
- [ ] `POST /api/v1/bookings/{id}/dispute` creates dispute
- [ ] Issue types: slot occupied, slot blocked, doesn't match description
- [ ] Description and photo upload
- [ ] Payment held (not released to owner)
- [ ] Owner notified with options: accept refund or dispute claim
- [ ] Auto-refund if owner doesn't respond in 24 hours
- [ ] Admin view of all disputes
- [ ] Manual resolution by founder (for MVP)

---

### Task 8.2: Performance Optimization

**ID:** `PARK-041`
**Priority:** HIGH
**Effort:** 16 hours
**Dependencies:** All backend tasks
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Optimize application performance for production load.

**Acceptance Criteria:**
- [ ] Database indexes on all foreign keys and query columns
- [ ] N+1 query elimination (use JOIN FETCH)
- [ ] Redis caching for slot search results (5-min TTL)
- [ ] Connection pooling (HikariCP) tuned for load
- [ ] API response time: P95 < 500ms, P99 < 1000ms
- [ ] Database query performance: P95 < 100ms
- [ ] Virtual thread configuration validated
- [ ] Load testing with 100 concurrent users

**Technical Notes:**
- Use JMeter or Gatling for load testing
- Profile with Spring Boot Actuator and query logs
- Consider database read replicas if needed (future)

---

### Task 8.3: Security Audit

**ID:** `PARK-042`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** All backend tasks
**Assignee:** Backend Developer
**Risk:** HIGH

**Description:**
Conduct security review against OWASP Top 10.

**Acceptance Criteria:**
- [ ] SQL injection: All queries use JPA parameterization
- [ ] XSS: Input sanitization and output encoding
- [ ] CSRF: Stateless JWT (no CSRF needed)
- [ ] Authentication: JWT tokens secure, refresh tokens in HttpOnly cookies
- [ ] Authorization: All endpoints protected with role checks
- [ ] Rate limiting: 300 req/min per user (Redis-based)
- [ ] Dependency vulnerability scan (OWASP Dependency-Check)
- [ ] Secrets management: No hardcoded credentials
- [ ] TLS 1.3 enforced
- [ ] Security headers: CSP, HSTS, X-Frame-Options

**Technical Notes:**
- Use OWASP ZAP or Burp Suite for penetration testing
- Review Spring Security configuration
- Audit logging for sensitive actions

---

### Task 8.4: BDD Test Suite Completion

**ID:** `PARK-043`
**Priority:** HIGH
**Effort:** 24 hours
**Dependencies:** All backend tasks
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Complete Behavior-Driven Development test suite for critical flows.

**Acceptance Criteria:**
- [ ] BDD scenarios for all critical paths (100% coverage)
  - User registration and verification
  - Slot listing and availability
  - Booking creation and conflict prevention
  - Payment processing and webhooks
  - Guard QR scanning
  - Weekly payout automation
- [ ] Integration tests with Testcontainers (PostgreSQL)
- [ ] Cucumber feature files documented
- [ ] All scenarios passing
- [ ] Test data seeding scripts

**Technical Notes:**
- Use Cucumber + JUnit 5
- Run BDD tests in CI pipeline
- Keep scenarios business-readable (Gherkin syntax)

---

### Task 8.5: Frontend - Mobile Optimization

**ID:** `PARK-044`
**Priority:** HIGH
**Effort:** 16 hours
**Dependencies:** All frontend tasks
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Ensure all interfaces work flawlessly on mobile devices.

**Acceptance Criteria:**
- [ ] Responsive breakpoints: mobile (< 640px), tablet (640-1024px), desktop (> 1024px)
- [ ] Touch targets minimum 44x44px
- [ ] Swipe gestures for common actions
- [ ] Bottom navigation for mobile (thumb-friendly)
- [ ] Fast page load: First Contentful Paint < 1.5s
- [ ] Tested on iOS Safari and Android Chrome
- [ ] No horizontal scrolling
- [ ] Form inputs don't zoom on focus (iOS)

---

### Task 8.6: Cross-Browser Testing

**ID:** `PARK-045`
**Priority:** MEDIUM
**Effort:** 8 hours
**Dependencies:** All frontend tasks
**Assignee:** Frontend Developer
**Risk:** LOW

**Description:**
Test application across major browsers.

**Acceptance Criteria:**
- [ ] Chrome (latest)
- [ ] Safari (latest, iOS and macOS)
- [ ] Firefox (latest)
- [ ] Edge (latest)
- [ ] Camera QR scanning works on all browsers
- [ ] Payment flow works (Xendit redirect)
- [ ] No visual glitches or layout issues

---

### Task 8.7: Production Deployment Setup

**ID:** `PARK-046`
**Priority:** 🔴 CRITICAL
**Effort:** 12 hours
**Dependencies:** None
**Assignee:** Backend Developer
**Risk:** HIGH

**Description:**
Configure production environment on Railway.

**Acceptance Criteria:**
- [ ] Railway production project created
- [ ] PostgreSQL database provisioned (primary)
- [ ] Redis cluster configured
- [ ] Environment variables set (secrets, API keys)
- [ ] Domain configured: `bxp.parkshare.com`
- [ ] SSL certificate active (auto-renewal)
- [ ] Cloudflare CDN and DDoS protection enabled
- [ ] Automated daily database backups (30-day retention)
- [ ] Point-in-time recovery verified
- [ ] Application deployed and accessible

**Technical Notes:**
- Use Railway's GitHub integration for CI/CD
- Configure health check endpoint: `/actuator/health`
- Set production JVM args for performance

---

### Task 8.8: Monitoring & Alerting

**ID:** `PARK-047`
**Priority:** HIGH
**Effort:** 10 hours
**Dependencies:** `PARK-046`
**Assignee:** Backend Developer
**Risk:** MEDIUM

**Description:**
Set up observability and alerting for production.

**Acceptance Criteria:**
- [ ] Structured JSON logging configured
- [ ] Log aggregation (Railway logs or CloudWatch)
- [ ] Spring Boot Actuator endpoints enabled
- [ ] Metrics: request rate, error rate, latency, DB connections
- [ ] Alerts configured:
  - Error rate > 5%
  - P95 latency > 1s
  - Database connection failures
  - Payment webhook failures
- [ ] Alert channels: Email + Telegram
- [ ] Weekly health report automation

**Technical Notes:**
- Use Spring Boot Actuator with Prometheus export
- Consider Grafana for visualization (future)

---

### Task 8.9: Documentation Finalization

**ID:** `PARK-048`
**Priority:** MEDIUM
**Effort:** 12 hours
**Dependencies:** All tasks
**Assignee:** Technical Lead
**Risk:** LOW

**Description:**
Finalize all user-facing and technical documentation.

**Acceptance Criteria:**
- [ ] User guide for parking owners
- [ ] User guide for renters
- [ ] Guard manual (with screenshots)
- [ ] Admin manual for PMO
- [ ] API documentation (Swagger/OpenAPI)
- [ ] README.md updated with setup instructions
- [ ] Deployment guide
- [ ] Troubleshooting guide
- [ ] FAQ page content

---

### Phase 8 Milestone: M8 - Production Ready

**Completion Criteria:**
- All P0/P1 bugs fixed
- Performance benchmarks met
- Security audit complete
- All tests passing (unit, integration, BDD)
- Production environment live
- Monitoring and alerting active
- Documentation complete

**Go/No-Go Checklist:**
- [ ] Load testing passed (1000 concurrent users)
- [ ] Payment flow tested end-to-end in production
- [ ] Backup and recovery verified
- [ ] All critical paths have BDD coverage
- [ ] Security vulnerabilities addressed
- [ ] PMO partnership confirmed
- [ ] 20+ owners seeded and trained

---

## PHASE 9: Soft Launch
**Duration:** 1 week (Week 15)
**Goal:** Live deployment at Brixton Place
**Team:** Full Stack Developer + PMO Partner

---

### Task 9.1: Owner Seeding & Onboarding

**ID:** `PARK-049`
**Priority:** 🔴 CRITICAL
**Effort:** 16 hours
**Dependencies:** `PARK-046`
**Assignee:** Founder
**Risk:** HIGH

**Description:**
Recruit and onboard initial parking slot owners.

**Acceptance Criteria:**
- [ ] Identify 20 active Viber group owners
- [ ] Personal outreach via message/call
- [ ] Onboarding calls (10-15 min each)
- [ ] Help list slots and set availability
- [ ] Pre-verify accounts with PMO
- [ ] Special offer: 0% platform fee for first month
- [ ] At least 20 slots listed before launch day

---

### Task 9.2: Renter Seeding

**ID:** `PARK-050`
**Priority:** HIGH
**Effort:** 8 hours
**Dependencies:** `PARK-046`
**Assignee:** Founder
**Risk:** MEDIUM

**Description:**
Invite early adopter renters.

**Acceptance Criteria:**
- [ ] Identify 50 frequent Viber renters
- [ ] Send exclusive early access invitations
- [ ] Pre-verify accounts with PMO
- [ ] Demo booking flow (screen share or in-person)
- [ ] At least 50 renters registered before launch

---

### Task 9.3: Guard Training

**ID:** `PARK-051`
**Priority:** 🔴 CRITICAL
**Effort:** 6 hours
**Dependencies:** `PARK-029`
**Assignee:** Founder + PMO
**Risk:** MEDIUM

**Description:**
Train security guards on using the PWA.

**Acceptance Criteria:**
- [ ] Training session scheduled with all guards
- [ ] Hands-on demo: magic link login, QR scanning, plate search
- [ ] Printed quick reference guide distributed
- [ ] Magic link phone numbers configured
- [ ] Trial run with test bookings
- [ ] Guards comfortable with app (confidence check)

---

### Task 9.4: Launch Day Execution

**ID:** `PARK-052`
**Priority:** 🔴 CRITICAL
**Effort:** 8 hours
**Dependencies:** `PARK-049`, `PARK-050`, `PARK-051`
**Assignee:** Founder
**Risk:** HIGH

**Description:**
Execute launch day plan and monitor closely.

**Acceptance Criteria:**
- [ ] Morning health check (9am)
- [ ] Announcement email sent to all invited users (10am)
- [ ] Post in Brixton Viber group
- [ ] Post in Brixton Facebook group
- [ ] Flyers posted in elevators and bulletin boards
- [ ] Monitor server errors every 30 minutes
- [ ] Track registrations and first bookings
- [ ] Respond to support requests < 1 hour
- [ ] Evening debrief: review metrics, document issues

---

### Task 9.5: Week 1 Active Monitoring

**ID:** `PARK-053`
**Priority:** HIGH
**Effort:** 40 hours
**Dependencies:** `PARK-052`
**Assignee:** Founder
**Risk:** MEDIUM

**Description:**
Intensive monitoring and support during first week.

**Acceptance Criteria:**
- [ ] Daily morning health checks
- [ ] Respond to support requests < 2 hours
- [ ] Fix critical bugs within 24 hours
- [ ] Daily Viber group updates (new features, fixes)
- [ ] Collect user feedback via calls and messages
- [ ] Reach out to inactive invitees
- [ ] Celebrate milestones (first booking, 10th booking, etc.)
- [ ] End-of-week metrics review

**Week 1 Goals:**
- 50+ active users (owners + renters)
- 20+ slots listed
- 10+ bookings completed
- < 3 critical bugs
- Positive user sentiment

---

### Phase 9 Milestone: M9 - Soft Launch Complete

**Completion Criteria:**
- 20+ owners onboarded
- 50+ users registered
- First bookings completed successfully
- Guards using app reliably
- Payment and payout flows validated
- No critical bugs blocking usage
- Positive user feedback

**Success Metrics (Week 1):**
- ✅ 10+ bookings completed
- ✅ 0 payment failures
- ✅ 0 double-booking incidents
- ✅ Guards successfully verified 100% of guests
- ✅ At least 3 owners received first payouts

---

## Task Dependencies & Critical Path

### Dependency Graph (Simplified)

```
PARK-001 (Migrations)
    └── PARK-002 (JWT Auth)
            ├── PARK-003 (Registration)
            │       └── PARK-004 (Verification)
            ├── PARK-005 (Multi-tenancy)
            │       ├── PARK-006 (User Profile)
            │       │       └── PARK-007 (Cloudinary)
            │       └── PARK-010 (Slot CRUD)
            │               └── PARK-011 (Availability)
            │                       └── PARK-012 (Search)
            └── PARK-016 (Xendit Invoice)
                    ├── PARK-017 (Webhook)
                    │       └── PARK-018 (Escrow)
                    └── PARK-020 (Booking Creation) ⭐ CRITICAL PATH
                            ├── PARK-021 (Lifecycle)
                            ├── PARK-022 (QR Code)
                            │       └── PARK-027 (QR Scanning)
                            └── PARK-023 (My Bookings)

PARK-026 (Magic Link)
    └── PARK-027 (QR Scanning)
            └── PARK-029 (Guard PWA)

PARK-031 (Earnings)
    └── PARK-032 (Payouts) ⭐ CRITICAL PATH

All backend tasks
    └── PARK-046 (Production Deploy) ⭐ CRITICAL PATH
            └── PARK-052 (Launch Day)
```

### Critical Path Tasks

The following tasks are on the **critical path** and have zero slack. Delays in these tasks will delay the launch:

1. **PARK-001** - Database migrations (blocks all feature work)
2. **PARK-002** - JWT authentication (blocks all authenticated endpoints)
3. **PARK-005** - Multi-tenancy (blocks data isolation)
4. **PARK-012** - Slot search (blocks booking creation)
5. **PARK-016** - Xendit integration (high-risk external dependency)
6. **PARK-020** - Booking creation (core business logic)
7. **PARK-027** - QR scanning (blocks guard workflow)
8. **PARK-032** - Weekly payouts (owner retention risk)
9. **PARK-042** - Security audit (launch blocker)
10. **PARK-046** - Production deployment (launch blocker)

**Mitigation Strategy:**
- Allocate best resources to critical path tasks
- Start high-risk integrations (Xendit) early (Week 7)
- Parallelize non-dependent work (frontend + backend)
- Build buffer time into Weeks 13-14 for unforeseen issues

---

## Resource Requirements

### Team Allocation

| Role | Weeks 1-4 | Weeks 5-6 | Week 7 | Weeks 8-9 | Week 10 | Week 11 | Week 12 | Weeks 13-14 | Week 15 |
|------|-----------|-----------|--------|-----------|---------|---------|---------|-------------|---------|
| **Backend Developer** | 32h/week | 32h/week | 32h/week | 32h/week | 32h/week | 32h/week | 32h/week | 32h/week | 16h/week |
| **Frontend Developer** | 20h/week | 32h/week | 0h/week | 32h/week | 20h/week | 32h/week | 32h/week | 24h/week | 8h/week |
| **QA/Testing** | - | - | - | - | - | - | - | 16h/week | 8h/week |
| **PMO Partner** | 2h/week | - | - | - | 2h/week | - | 4h/week | 8h/week | 16h/week |

**Total Effort Estimate:** ~600 hours over 15 weeks

### Development Tools & Infrastructure

**Required:**
- Railway production account (~₱1,200/month)
- Xendit business account (pay-per-transaction)
- Semaphore SMS credits (~₱500/month)
- Cloudinary free tier (10GB)
- Domain registration: parkshare.com (~₱500/year)
- Cloudflare free tier (CDN + DDoS)

**Optional:**
- GitHub Copilot (~₱500/month)
- Postman Team (~₱600/month)
- Figma Professional (~₱600/month)

**Total Monthly Cost:** ~₱3,000

---

## Risk Matrix

| Risk ID | Description | Probability | Impact | Severity | Mitigation | Owner |
|---------|-------------|-------------|--------|----------|------------|-------|
| **R1** | Xendit payment gateway downtime | LOW | CRITICAL | HIGH | Retry logic, circuit breaker, manual fallback | Backend Dev |
| **R2** | Double-booking race condition | MEDIUM | CRITICAL | HIGH | Row-level locking, unique constraints, extensive testing | Backend Dev |
| **R3** | Semaphore SMS delivery failure | MEDIUM | MEDIUM | MEDIUM | Email fallback, retry logic, monitoring | Backend Dev |
| **R4** | Low owner adoption | MEDIUM | CRITICAL | HIGH | Pre-launch outreach, 0% fee promo, PMO partnership | Founder |
| **R5** | Low renter adoption | MEDIUM | HIGH | MEDIUM | Viber group marketing, referral program | Founder |
| **R6** | Guards refuse to use app | LOW | HIGH | MEDIUM | Training, simple UX, PMO enforcement | Founder |
| **R7** | Security vulnerability exploited | LOW | CRITICAL | MEDIUM | Security audit, penetration testing, monitoring | Backend Dev |
| **R8** | Database corruption or data loss | VERY LOW | CRITICAL | MEDIUM | Daily backups, PITR, soft deletes | Backend Dev |
| **R9** | Founder burnout (solo dev) | MEDIUM | HIGH | MEDIUM | Realistic timeline, AI tools, breaks every 2 weeks | Founder |
| **R10** | Scope creep delays launch | MEDIUM | MEDIUM | MEDIUM | Strict MVP scope, defer non-critical features | Founder |

### Risk Mitigation Actions

**Pre-Launch (Weeks 1-14):**
- Weekly risk review every Friday
- Early integration with Xendit (Week 7) to derisk
- Concurrent booking tests before Week 9 cutoff
- Security audit scheduled for Week 13 (not last minute)
- Owner outreach starts Week 10 (parallel to dev)

**Post-Launch (Week 15+):**
- 24/7 monitoring first week
- Hotfix deployment capability (< 1 hour)
- Dedicated support channel (email + phone)
- Weekly retrospectives and iteration

---

## Success Metrics

### Development Metrics

**Code Quality:**
- Test coverage: 80% unit tests, 100% critical paths (BDD)
- Code review: 100% of commits reviewed (AI-assisted)
- Static analysis: Zero critical SonarLint issues
- Dependency vulnerabilities: Zero high/critical

**Performance:**
- API response time: P95 < 500ms, P99 < 1000ms
- Database queries: P95 < 100ms
- Page load: First Contentful Paint < 1.5s
- Throughput: Support 100 concurrent users (MVP)

**Reliability:**
- Uptime: 99.5% (MVP target)
- Payment success rate: 99%
- Notification delivery: 95%

### Launch Metrics (6 Months)

**Adoption:**
- ✅ 50+ parking owners onboarded
- ✅ 200+ residents registered
- ✅ 500+ bookings completed (cumulative)

**Engagement:**
- ✅ 70%+ booking completion rate
- ✅ 3+ bookings per owner per month
- ✅ 50%+ repeat renter rate

**Financial:**
- ✅ ₱50,000+ GMV (6 months cumulative)
- ✅ ₱5,000+ monthly platform revenue (Month 6)
- ✅ Break-even (422 bookings/month by Month 6)

**Operational:**
- ✅ < 5% booking cancellation rate
- ✅ Zero manual payment interventions
- ✅ PMO satisfaction 8/10+
- ✅ 99% guard QR verification success rate

---

## Glossary

| Term | Definition |
|------|------------|
| **BDD** | Behavior-Driven Development - Testing methodology using business-readable scenarios |
| **Escrow** | Payment held by platform until service completed |
| **GMV** | Gross Merchandise Value - Total transaction volume before fees |
| **JWT** | JSON Web Token - Stateless authentication token |
| **Magic Link** | Passwordless login via SMS link |
| **PMO** | Property Management Office - Condominium administration |
| **PWA** | Progressive Web App - Web app installable on mobile devices |
| **QR** | Quick Response code - 2D barcode for guest verification |
| **RBAC** | Role-Based Access Control - Permission system by user role |
| **TTL** | Time To Live - Expiration duration for cached data |
| **UUID** | Universally Unique Identifier - Random unique ID format |

---

## Appendix A: Task Summary Table

| Task ID | Task Name | Priority | Effort (hours) | Phase | Dependencies | Assignee |
|---------|-----------|----------|----------------|-------|--------------|----------|
| PARK-001 | Database Migration Setup | CRITICAL | 8 | 1 | None | Backend |
| PARK-002 | JWT Authentication | CRITICAL | 16 | 1 | None | Backend |
| PARK-003 | User Registration | CRITICAL | 12 | 1 | PARK-002 | Backend |
| PARK-004 | User Verification (PMO) | HIGH | 8 | 1 | PARK-003 | Backend |
| PARK-005 | Multi-Tenancy | CRITICAL | 12 | 1 | PARK-002 | Backend |
| PARK-006 | User Profile Management | HIGH | 10 | 1 | PARK-002, PARK-005 | Backend |
| PARK-007 | Cloudinary Integration | HIGH | 8 | 1 | PARK-006 | Backend |
| PARK-008 | Frontend - Auth Pages | CRITICAL | 20 | 1 | PARK-002, PARK-003 | Frontend |
| PARK-009 | Frontend - Profile | MEDIUM | 12 | 1 | PARK-006, PARK-007 | Frontend |
| PARK-010 | Slot CRUD Service | CRITICAL | 12 | 2 | PARK-005 | Backend |
| PARK-011 | Availability Management | CRITICAL | 16 | 2 | PARK-010 | Backend |
| PARK-012 | Slot Search | CRITICAL | 16 | 2 | PARK-011 | Backend |
| PARK-013 | Frontend - Create Slot | HIGH | 16 | 2 | PARK-010 | Frontend |
| PARK-014 | Frontend - Availability Calendar | HIGH | 20 | 2 | PARK-011 | Frontend |
| PARK-015 | Frontend - Slot Search | CRITICAL | 16 | 2 | PARK-012 | Frontend |
| PARK-016 | Xendit Invoice Creation | CRITICAL | 12 | 3 | None | Backend |
| PARK-017 | Xendit Webhook Handler | CRITICAL | 16 | 3 | PARK-016 | Backend |
| PARK-018 | Escrow Logic | HIGH | 12 | 3 | PARK-017 | Backend |
| PARK-019 | Payment Testing | MEDIUM | 8 | 3 | PARK-016, PARK-017 | Backend |
| PARK-020 | Booking Creation | CRITICAL | 20 | 4 | PARK-012, PARK-016 | Backend |
| PARK-021 | Booking Lifecycle | HIGH | 12 | 4 | PARK-020 | Backend |
| PARK-022 | QR Code Generation | CRITICAL | 8 | 4 | PARK-020 | Backend |
| PARK-023 | My Bookings Endpoints | MEDIUM | 8 | 4 | PARK-020 | Backend |
| PARK-024 | Frontend - Booking Flow | CRITICAL | 24 | 4 | PARK-020, PARK-022 | Frontend |
| PARK-025 | Frontend - Booking Dashboard | HIGH | 16 | 4 | PARK-023 | Frontend |
| PARK-026 | Magic Link Auth (Guards) | CRITICAL | 12 | 5 | None | Backend |
| PARK-027 | QR Scanning & Validation | CRITICAL | 12 | 5 | PARK-022, PARK-026 | Backend |
| PARK-028 | Manual Plate Search | HIGH | 6 | 5 | PARK-026 | Backend |
| PARK-029 | Guard PWA | CRITICAL | 20 | 5 | PARK-026, PARK-027 | Frontend |
| PARK-030 | Owner Booking Views | HIGH | 8 | 6 | PARK-023 | Backend |
| PARK-031 | Earnings & Balance | CRITICAL | 12 | 6 | PARK-018 | Backend |
| PARK-032 | Weekly Payout Automation | CRITICAL | 16 | 6 | PARK-031 | Backend |
| PARK-033 | Notification Service | HIGH | 12 | 6 | PARK-026 | Backend |
| PARK-034 | Frontend - Owner Dashboard | HIGH | 20 | 6 | PARK-030 | Frontend |
| PARK-035 | Frontend - Earnings Page | HIGH | 16 | 6 | PARK-031, PARK-032 | Frontend |
| PARK-036 | User Management Endpoints | HIGH | 10 | 7 | PARK-004 | Backend |
| PARK-037 | Analytics Endpoints | MEDIUM | 12 | 7 | None | Backend |
| PARK-038 | Active Bookings & Guests | MEDIUM | 6 | 7 | None | Backend |
| PARK-039 | Frontend - Admin Dashboard | HIGH | 24 | 7 | PARK-036, PARK-037 | Frontend |
| PARK-040 | Dispute Handling | MEDIUM | 12 | 8 | PARK-021 | Backend |
| PARK-041 | Performance Optimization | HIGH | 16 | 8 | All backend | Backend |
| PARK-042 | Security Audit | CRITICAL | 12 | 8 | All backend | Backend |
| PARK-043 | BDD Test Suite | HIGH | 24 | 8 | All backend | Backend |
| PARK-044 | Mobile Optimization | HIGH | 16 | 8 | All frontend | Frontend |
| PARK-045 | Cross-Browser Testing | MEDIUM | 8 | 8 | All frontend | Frontend |
| PARK-046 | Production Deployment | CRITICAL | 12 | 8 | None | Backend |
| PARK-047 | Monitoring & Alerting | HIGH | 10 | 8 | PARK-046 | Backend |
| PARK-048 | Documentation | MEDIUM | 12 | 8 | All tasks | Tech Lead |
| PARK-049 | Owner Seeding | CRITICAL | 16 | 9 | PARK-046 | Founder |
| PARK-050 | Renter Seeding | HIGH | 8 | 9 | PARK-046 | Founder |
| PARK-051 | Guard Training | CRITICAL | 6 | 9 | PARK-029 | Founder |
| PARK-052 | Launch Day Execution | CRITICAL | 8 | 9 | PARK-049, PARK-050 | Founder |
| PARK-053 | Week 1 Monitoring | HIGH | 40 | 9 | PARK-052 | Founder |

**Total Tasks:** 53
**Total Estimated Effort:** ~680 hours

---

## Appendix B: Gantt Chart Overview

```
Week   1    2    3    4    5    6    7    8    9   10   11   12   13   14   15
Phase  [------1------][--2--][-3-][--4--][-5-][-6-][-7-][-----8-----][-9-]

M1: Auth Ready            ✓
M2: Slots Ready                      ✓
M3: Payments Ready                        ✓
M4: Booking Complete                          ✓
M5: Guard App Live                                ✓
M6: Payouts Automated                                 ✓
M7: Admin Ready                                          ✓
M8: Production Ready                                            ✓
M9: Launch Complete                                                   ✓
```

**Critical Path Highlighted:**
- Weeks 1-4: Foundation (no slack)
- Week 7: Xendit integration (high risk, must complete)
- Weeks 8-9: Booking creation (core feature, zero slack)
- Weeks 13-14: Buffer for testing and polish
- Week 15: Launch execution

---

## Appendix C: Change Log

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-12-31 | Technical Lead | Initial implementation plan created |

---

## Document Approval

**Prepared By:** Technical Lead
**Reviewed By:** [Founder Name]
**Approved By:** [Founder Name]
**Date:** December 31, 2024
**Status:** ✅ APPROVED FOR EXECUTION

---

**END OF IMPLEMENTATION PLAN**

---

## Next Steps

1. **Import into Project Management Tool:**
   - Create epics for each phase
   - Create stories/tasks from task IDs
   - Set dependencies and assignees
   - Configure sprint schedule (2-week sprints recommended)

2. **Kickoff Meeting:**
   - Review plan with all stakeholders
   - Confirm resource availability
   - Align on launch date and milestones
   - Establish communication cadence

3. **Begin Phase 1:**
   - Start with PARK-001 (Database migrations)
   - Daily standups (15 min)
   - Weekly sprint planning
   - Bi-weekly demos to PMO

**Let's build ParkShare! 🚗🅿️**
