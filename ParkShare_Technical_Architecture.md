# ParkShare - Technical Architecture Document

**Version:** 2.0  
**Last Updated:** December 30, 2024  
**Launch Target:** February 2026 (Soft Launch - Brixton Place)  
**Technical Lead:** Solo Founder + Claude Code

---

## Executive Summary

This document defines the technical architecture for ParkShare, a parking marketplace platform designed for condominium communities. The architecture emphasizes:

- **Simplicity:** Monolithic design for MVP, microservices-ready
- **Performance:** Virtual threads for high concurrency
- **Scalability:** Horizontal scaling capability from day one
- **Cost-effectiveness:** ~₱3,000/month operational budget
- **Mobile-first:** Progressive Web App approach

**Target Launch:** February 2026 at Brixton Place (1,900 units, 50+ owners, 200+ residents)

---

## Table of Contents

1. [System Architecture Overview](#1-system-architecture-overview)
2. [Technology Stack Decisions](#2-technology-stack-decisions)
3. [Data Architecture](#3-data-architecture)
4. [API Design](#4-api-design)
5. [Application Architecture](#5-application-architecture)
6. [Authentication & Security Architecture](#6-authentication--security-architecture)
7. [Integration Architecture](#7-integration-architecture)
8. [Deployment Architecture](#8-deployment-architecture)
9. [Testing Strategy](#9-testing-strategy)
10. [Operational Architecture](#10-operational-architecture)
11. [Development Roadmap](#11-development-roadmap)
12. [Cost & Scaling Model](#12-cost--scaling-model)

---

## 1. System Architecture Overview

### 1.1 Architecture Principles

**KISS (Keep It Simple, Stupid)**
- Monolithic application for MVP
- No premature optimization
- Microservices extraction only when needed

**Mobile-First**
- Progressive Web App (PWA)
- Offline-capable guard application
- Touch-optimized interfaces

**API-First**
- RESTful API as primary interface
- Frontend is just a client
- Enables future mobile apps

**Security by Design**
- Authentication at every layer
- Encryption in transit and at rest
- Audit trail for compliance

### 1.2 High-Level System Context

```
┌─────────────────────────────────────────────────────────┐
│                    EXTERNAL ACTORS                       │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  👤 Residents    👤 Owners    👮 Guards    👨‍💼 PMO Staff │
│                                                          │
└────────────┬────────────────────────────────────────────┘
             │
             │ HTTPS / WebSocket
             │
┌────────────▼────────────────────────────────────────────┐
│                    PARKSHARE PLATFORM                    │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  ┌────────────┐  ┌──────────────┐  ┌────────────────┐  │
│  │   Web UI   │  │  Mobile PWA  │  │   Guard PWA   │  │
│  │  (React)   │  │   (React)    │  │   (React)     │  │
│  └─────┬──────┘  └──────┬───────┘  └────────┬───────┘  │
│        │                │                    │          │
│        └────────────────┼────────────────────┘          │
│                         │                                │
│                ┌────────▼────────┐                       │
│                │   API Gateway   │                       │
│                │  (Spring Boot)  │                       │
│                └────────┬────────┘                       │
│                         │                                │
│        ┌────────────────┼────────────────┐              │
│        │                │                │              │
│   ┌────▼─────┐    ┌────▼─────┐    ┌────▼─────┐        │
│   │PostgreSQL│    │  Redis   │    │  Files   │        │
│   │   17.x   │    │   7.2    │    │(Cloudinary)│       │
│   └──────────┘    └──────────┘    └──────────┘        │
│                                                          │
└────────────┬────────────────────────────────────────────┘
             │
             │ Webhooks / API
             │
┌────────────▼────────────────────────────────────────────┐
│                 EXTERNAL SERVICES                        │
├──────────────────────────────────────────────────────────┤
│                                                          │
│  💳 Xendit          📱 Semaphore         ☁️ Cloudinary   │
│  (Payments)         (SMS)               (Files)         │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

### 1.3 Deployment View

```
┌─────────────────────────────────────────────────────────┐
│                    PRODUCTION (Railway)                  │
├─────────────────────────────────────────────────────────┤
│                                                          │
│  ┌──────────────────────────────────────────────────┐  │
│  │              Cloudflare CDN + DDoS               │  │
│  │         (SSL Termination, Rate Limiting)         │  │
│  └────────────────────┬─────────────────────────────┘  │
│                       │                                 │
│  ┌────────────────────▼─────────────────────────────┐  │
│  │         Application Instances (Containers)       │  │
│  │                                                  │  │
│  │  ┌─────────────┐  ┌─────────────┐              │  │
│  │  │Spring Boot 1│  │Spring Boot 2│  (Auto-scale)│  │
│  │  │   Java 25   │  │   Java 25   │              │  │
│  │  └──────┬──────┘  └──────┬──────┘              │  │
│  │         │                 │                      │  │
│  │         └────────┬────────┘                      │  │
│  │                  │                               │  │
│  └──────────────────┼───────────────────────────────┘  │
│                     │                                   │
│       ┌─────────────┼─────────────┐                    │
│       │             │             │                     │
│  ┌────▼────┐   ┌───▼────┐   ┌───▼─────┐              │
│  │PostgreSQL│   │ Redis  │   │ Backup  │              │
│  │  Primary │   │ Cluster│   │Storage  │              │
│  └──────────┘   └────────┘   └─────────┘              │
│                                                          │
└──────────────────────────────────────────────────────────┘
```

---

## 2. Technology Stack Decisions

### 2.1 Backend Technology Selection

#### Runtime & Framework

**Selected:** Java 25 + Spring Boot 3.4

**Rationale:**
- **Virtual Threads (Project Loom):** Handle 1000+ concurrent connections with minimal resources
- **Mature Ecosystem:** battle-tested libraries for payments, security, database
- **Type Safety:** reduces runtime errors, better IDE support
- **Spring Boot:** convention over configuration, rapid development
- **Long-term Support:** Java LTS strategy ensures stability

**Alternatives Considered:**
- Node.js: excellent for I/O but weaker type safety
- Python: rapid prototyping but slower runtime performance
- Go: great performance but smaller ecosystem for financial integrations

#### Database Selection

**Selected:** PostgreSQL 17

**Rationale:**
- **ACID Compliance:** critical for financial transactions
- **Row-level Locking:** prevents double-booking race conditions
- **JSONB Support:** flexible schema for metadata
- **Performance:** proven at scale, excellent query optimizer
- **Open Source:** no licensing costs

**Alternatives Considered:**
- MySQL: solid but weaker JSONB support
- MongoDB: flexible but no ACID guarantees
- CockroachDB: excellent but overkill for single-location MVP

#### Cache & Queue

**Selected:** Redis 7.2

**Rationale:**
- **In-Memory Performance:** sub-millisecond response times
- **Multiple Use Cases:** cache, sessions, queues, rate limiting
- **Pub/Sub:** real-time notifications
- **TTL Support:** automatic expiration for magic links
- **Persistence Options:** RDB/AOF for durability

### 2.2 Frontend Technology Selection

**Selected:** React 18 + Tailwind CSS + Vite

**Rationale:**
- **React:** component reusability, large ecosystem, team familiarity
- **Tailwind:** rapid UI development, mobile-first utilities
- **Vite:** fast build times, modern tooling
- **PWA Support:** offline-capable guard app

**State Management:**
- Zustand (global state): minimal boilerplate
- TanStack Query (server state): built-in caching, mutations

### 2.3 Infrastructure Selection

**Selected:** Railway

**Rationale:**
- **Simplicity:** zero-config deployments
- **Cost-effective:** ~₱1,200/month for MVP
- **Integrated Services:** PostgreSQL + Redis included
- **Auto-scaling:** handles traffic spikes
- **GitHub Integration:** automatic CI/CD

**Alternatives Considered:**
- AWS: more control but complex and expensive
- Heroku: similar but pricier
- DigitalOcean: good but manual setup required

---

## 3. Data Architecture

### 3.1 Entity-Relationship Model

```
┌──────────────┐
│  PROPERTIES  │
│              │
│ - id (PK)    │
│ - name       │
│ - subdomain  │
└──────┬───────┘
       │ 1
       │
       │ N
┌──────▼───────┐         N ┌──────────────┐
│    USERS     ├───────────┤ PARKING_SLOTS│
│              │  owns     │              │
│ - id (PK)    │           │ - id (PK)    │
│ - email      │           │ - slot_number│
│ - unit_num   │           │ - car_rate   │
│ - status     │           └──────┬───────┘
└──────┬───────┘                  │
       │                          │
       │ renter                   │ slot
       │                          │
       │         ┌────────────────┘
       │         │
       │ N       │ N
┌──────▼─────────▼───┐
│     BOOKINGS       │
│                    │
│ - id (PK)          │
│ - booking_number   │
│ - start_datetime   │
│ - end_datetime     │
│ - status           │
│ - total_amount     │
└──────┬─────────────┘
       │ 1
       │
       │ 1
┌──────▼─────────────┐
│     PAYMENTS       │
│                    │
│ - id (PK)          │
│ - xendit_id        │
│ - status           │
│ - paid_at          │
└────────────────────┘
```

### 3.2 Core Domain Model

```
┌─────────────────────────────────────────────────────┐
│                  DOMAIN MODEL                        │
├─────────────────────────────────────────────────────┤
│                                                      │
│  ┌──────────────┐                                   │
│  │   Property   │                                   │
│  ├──────────────┤                                   │
│  │ + name       │                                   │
│  │ + subdomain  │                                   │
│  │ + rules      │                                   │
│  └──────┬───────┘                                   │
│         │                                            │
│         │ contains                                   │
│         │                                            │
│  ┌──────▼───────┐      ┌──────────────┐            │
│  │    User      │      │ ParkingSlot  │            │
│  ├──────────────┤      ├──────────────┤            │
│  │ + register() │◄─────┤ + list()     │            │
│  │ + verify()   │ owns │ + setAvail() │            │
│  │ + login()    │      │ + deactivate()│           │
│  └──────┬───────┘      └──────┬───────┘            │
│         │                     │                     │
│         │ creates             │                     │
│         │                     │                     │
│  ┌──────▼─────────────────────▼───┐                │
│  │         Booking                │                │
│  ├────────────────────────────────┤                │
│  │ + create()                     │                │
│  │ + checkConflict()              │                │
│  │ + cancel()                     │                │
│  │ + complete()                   │                │
│  └──────┬─────────────────────────┘                │
│         │                                            │
│         │ requires                                   │
│         │                                            │
│  ┌──────▼─────────┐      ┌──────────────┐          │
│  │    Payment     │      │   Payout     │          │
│  ├────────────────┤      ├──────────────┤          │
│  │ + process()    │      │ + batch()    │          │
│  │ + escrow()     │      │ + disburse() │          │
│  │ + release()    │      │ + retry()    │          │
│  └────────────────┘      └──────────────┘          │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 3.3 Data Storage Strategy

**Relational Data (PostgreSQL)**
- Users, properties, slots, bookings, payments
- Strong consistency requirements
- Complex queries, joins, aggregations

**Cache Layer (Redis)**
- Session tokens (JWT refresh)
- Magic link tokens (15-min TTL)
- Rate limiting counters
- API response cache (slot listings)

**File Storage (Cloudinary)**
- User profile photos
- Residency proof documents
- Dispute evidence
- Parking maps

**Data Lifecycle:**
```
Write → PostgreSQL → Cache invalidation
Read  → Cache check → DB if miss → Cache update
```

### 3.4 Data Consistency Model

**Strong Consistency (ACID)**
- Booking creation (prevent conflicts)
- Payment processing (financial accuracy)
- Balance updates (owner earnings)

**Eventual Consistency**
- Notification delivery
- Analytics updates (materialized views)
- Search index updates

**Optimistic Locking**
- Concurrent slot availability updates
- User profile edits

---

## 4. API Design

### 4.1 API Architecture Pattern

**Style:** RESTful HTTP/JSON
**Versioning:** URL-based (`/api/v1`, `/api/v2`)
**Authentication:** JWT Bearer tokens

### 4.2 API Contract

```
┌─────────────────────────────────────────────────────┐
│                  API STRUCTURE                       │
├─────────────────────────────────────────────────────┤
│                                                      │
│  BASE URL: https://bxp.parkshare.com/api/v1        │
│                                                      │
│  AUTHENTICATION                                      │
│  POST   /auth/register                              │
│  POST   /auth/login                                 │
│  POST   /auth/refresh                               │
│  POST   /auth/logout                                │
│                                                      │
│  PARKING SLOTS                                       │
│  GET    /slots                 (search)             │
│  POST   /slots                 (create)             │
│  GET    /slots/{id}                                 │
│  PATCH  /slots/{id}                                 │
│  POST   /slots/{id}/availability                    │
│                                                      │
│  BOOKINGS                                            │
│  GET    /bookings              (my bookings)        │
│  POST   /bookings              (create)             │
│  GET    /bookings/{id}                              │
│  PATCH  /bookings/{id}/cancel                       │
│  GET    /bookings/{id}/qr                           │
│                                                      │
│  PAYMENTS                                            │
│  POST   /payments/invoice      (Xendit)             │
│  POST   /webhooks/xendit       (callback)           │
│                                                      │
│  GUARD                                               │
│  POST   /guard/login           (magic link)         │
│  POST   /guard/scan            (QR verify)          │
│  POST   /guard/search          (plate)              │
│                                                      │
│  ADMIN                                               │
│  GET    /admin/dashboard                            │
│  GET    /admin/analytics                            │
│  PATCH  /admin/users/{id}/block                     │
│                                                      │
└──────────────────────────────────────────────────────┘
```

### 4.3 API Response Format

**Success Response Pattern:**
```json
{
  "success": true,
  "data": { ... },
  "meta": {
    "timestamp": "ISO-8601",
    "version": "1.0"
  }
}
```

**Error Response Pattern:**
```json
{
  "success": false,
  "error": {
    "code": "ERROR_CODE",
    "message": "Human-readable message",
    "details": { ... }
  }
}
```

### 4.4 API Security Model

```
┌─────────────────────────────────────────────────────┐
│              API SECURITY LAYERS                     │
├─────────────────────────────────────────────────────┤
│                                                      │
│  Layer 1: NETWORK                                    │
│  - HTTPS only (TLS 1.3)                             │
│  - Cloudflare DDoS protection                       │
│  - Rate limiting (Redis)                            │
│                                                      │
│  Layer 2: AUTHENTICATION                             │
│  - JWT tokens (RS256)                               │
│  - 15-min access token expiry                       │
│  - 7-day refresh token                              │
│  - Magic links (guards)                             │
│                                                      │
│  Layer 3: AUTHORIZATION                              │
│  - Role-based access (RBAC)                         │
│  - Resource ownership checks                        │
│  - Property-level isolation                         │
│                                                      │
│  Layer 4: INPUT VALIDATION                           │
│  - Schema validation                                │
│  - SQL injection prevention                         │
│  - XSS prevention                                   │
│                                                      │
│  Layer 5: AUDIT                                      │
│  - Request logging                                  │
│  - Action tracking                                  │
│  - Compliance trail                                 │
│                                                      │
└──────────────────────────────────────────────────────┘
```

---

## 5. Application Architecture

### 5.1 Layered Architecture

```
┌─────────────────────────────────────────────────────┐
│                PRESENTATION LAYER                    │
│              (REST Controllers, DTOs)                │
├─────────────────────────────────────────────────────┤
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│               APPLICATION LAYER                      │
│        (Use Cases, Business Logic, Services)         │
├─────────────────────────────────────────────────────┤
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│                  DOMAIN LAYER                        │
│         (Entities, Value Objects, Aggregates)        │
├─────────────────────────────────────────────────────┤
                         │
                         ▼
┌─────────────────────────────────────────────────────┐
│              INFRASTRUCTURE LAYER                    │
│      (Repositories, External APIs, Persistence)      │
└─────────────────────────────────────────────────────┘
```

### 5.2 Component Diagram

```
┌──────────────────────────────────────────────────────┐
│              SPRING BOOT APPLICATION                  │
├──────────────────────────────────────────────────────┤
│                                                       │
│  ┌────────────┐  ┌────────────┐  ┌──────────────┐  │
│  │   Auth     │  │  Booking   │  │   Payment    │  │
│  │  Module    │  │   Module   │  │   Module     │  │
│  └────┬───────┘  └────┬───────┘  └──────┬───────┘  │
│       │               │                  │          │
│       └───────────────┼──────────────────┘          │
│                       │                              │
│              ┌────────▼────────┐                     │
│              │  Shared Kernel  │                     │
│              │  - Utilities    │                     │
│              │  - Common DTOs  │                     │
│              │  - Exceptions   │                     │
│              └─────────────────┘                     │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 5.3 Concurrency Model

**Virtual Threads Architecture:**

```
┌──────────────────────────────────────────────────────┐
│            REQUEST HANDLING (Virtual Threads)         │
├──────────────────────────────────────────────────────┤
│                                                       │
│  HTTP Request                                         │
│       │                                               │
│       ▼                                               │
│  ┌─────────────┐                                     │
│  │   Servlet   │ (Platform Thread)                   │
│  │  Container  │                                     │
│  └──────┬──────┘                                     │
│         │                                             │
│         │ Dispatch to Virtual Thread                 │
│         │                                             │
│         ▼                                             │
│  ┌──────────────────────────────────────┐           │
│  │    Virtual Thread Pool (Unlimited)   │           │
│  │                                      │           │
│  │  VT-1   VT-2   VT-3  ... VT-1000+  │           │
│  │   │      │      │           │       │           │
│  └───┼──────┼──────┼───────────┼───────┘           │
│      │      │      │           │                    │
│      ▼      ▼      ▼           ▼                    │
│  ┌─────────────────────────────────┐               │
│  │     Carrier Threads (OS)        │               │
│  │   (Small pool: ~CPU cores)      │               │
│  └─────────────────────────────────┘               │
│                                                       │
│  Benefits:                                           │
│  - Lightweight: 1000+ concurrent connections        │
│  - No blocking: Auto-yields on I/O                  │
│  - Simple code: Sequential style, no callbacks      │
│                                                       │
└───────────────────────────────────────────────────────┘
```

---

## 6. Authentication & Security Architecture

### 6.1 Authentication Flow

**JWT-based Authentication:**

```
┌────────────┐                              ┌────────────┐
│   Client   │                              │   Server   │
└──────┬─────┘                              └─────┬──────┘
       │                                          │
       │  POST /auth/login                        │
       │  {email, password}                       │
       ├─────────────────────────────────────────►│
       │                                          │
       │                                          │ Verify credentials
       │                                          │ Generate JWT
       │                                          │
       │  200 OK                                  │
       │  {accessToken, refreshToken}             │
       │◄─────────────────────────────────────────┤
       │                                          │
       │ Store tokens                             │
       │                                          │
       │  GET /bookings                           │
       │  Authorization: Bearer {accessToken}     │
       ├─────────────────────────────────────────►│
       │                                          │
       │                                          │ Validate JWT
       │                                          │ Extract user
       │                                          │
       │  200 OK                                  │
       │  {bookings: [...]}                       │
       │◄─────────────────────────────────────────┤
       │                                          │
```

**Magic Link Authentication (Guards):**

```
┌────────────┐         ┌────────────┐         ┌────────────┐
│   Guard    │         │   Server   │         │  Semaphore │
└──────┬─────┘         └─────┬──────┘         └─────┬──────┘
       │                     │                       │
       │ POST /guard/login   │                       │
       │ {phone}             │                       │
       ├────────────────────►│                       │
       │                     │                       │
       │                     │ Generate token        │
       │                     │ Store in Redis (15m)  │
       │                     │                       │
       │                     │ Send SMS              │
       │                     ├──────────────────────►│
       │                     │                       │
       │ 200 OK              │                       │
       │◄────────────────────┤                       │
       │                     │                       │
       │                                             │
       │◄────────────────────────────────────────────┤
       │         SMS: Login link                     │
       │                                             │
       │ Click link                                  │
       │ GET /guard/login/verify?token=xxx           │
       ├────────────────────►│                       │
       │                     │                       │
       │                     │ Validate token        │
       │                     │ Delete from Redis     │
       │                     │ Create 12h session    │
       │                     │                       │
       │ 302 Redirect        │                       │
       │◄────────────────────┤                       │
       │                     │                       │
```

### 6.2 Authorization Model (RBAC)

```
┌──────────────────────────────────────────────────────┐
│               ROLE-BASED ACCESS CONTROL               │
├──────────────────────────────────────────────────────┤
│                                                       │
│  ROLES                           PERMISSIONS          │
│                                                       │
│  ┌──────────┐                                        │
│  │   USER   │─────────► book:create                  │
│  │(Resident)│─────────► booking:own:read             │
│  └──────────┘─────────► slot:create                  │
│                ─────────► slot:own:update             │
│                                                       │
│  ┌──────────┐                                        │
│  │  GUARD   │─────────► booking:verify               │
│  │          │─────────► qr:scan                      │
│  └──────────┘─────────► plate:search                 │
│                                                       │
│  ┌──────────┐                                        │
│  │  ADMIN   │─────────► user:all:read                │
│  │  (PMO)   │─────────► user:block                   │
│  └──────────┘─────────► analytics:view               │
│                ─────────► property:manage             │
│                                                       │
└───────────────────────────────────────────────────────┘
```

---

## 7. Integration Architecture

### 7.1 External Service Integration

```
┌──────────────────────────────────────────────────────┐
│            EXTERNAL INTEGRATIONS                      │
├──────────────────────────────────────────────────────┤
│                                                       │
│  ┌─────────────────────────────────────────────┐    │
│  │              XENDIT (Payments)              │    │
│  ├─────────────────────────────────────────────┤    │
│  │                                             │    │
│  │  Outbound:                                  │    │
│  │  - Create invoice (payment link)            │    │
│  │  - Create disbursement (payout)             │    │
│  │  - Get payment status                       │    │
│  │                                             │    │
│  │  Inbound (Webhook):                         │    │
│  │  - invoice.paid                             │    │
│  │  - invoice.expired                          │    │
│  │  - disbursement.completed                   │    │
│  │                                             │    │
│  │  Pattern: Request/Response + Event-driven   │    │
│  │  Retry: Exponential backoff                 │    │
│  │  Security: Signature verification           │    │
│  └─────────────────────────────────────────────┘    │
│                                                       │
│  ┌─────────────────────────────────────────────┐    │
│  │           SEMAPHORE (SMS)                   │    │
│  ├─────────────────────────────────────────────┤    │
│  │                                             │    │
│  │  Outbound:                                  │    │
│  │  - Send SMS (magic link, notifications)     │    │
│  │                                             │    │
│  │  Pattern: Fire and forget                   │    │
│  │  Retry: 3 attempts                          │    │
│  │  Fallback: Log failure, manual intervention │    │
│  └─────────────────────────────────────────────┘    │
│                                                       │
│  ┌─────────────────────────────────────────────┐    │
│  │          CLOUDINARY (Files)                 │    │
│  ├─────────────────────────────────────────────┤    │
│  │                                             │    │
│  │  Outbound:                                  │    │
│  │  - Upload image                             │    │
│  │  - Transform image (resize, format)         │    │
│  │  - Delete image                             │    │
│  │                                             │    │
│  │  Pattern: Request/Response                  │    │
│  │  CDN: Automatic global distribution         │    │
│  │  Optimization: Automatic WebP conversion    │    │
│  └─────────────────────────────────────────────┘    │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 7.2 Integration Resilience Patterns

**Circuit Breaker:**
```
Closed ──[failures]──► Open ──[timeout]──► Half-Open
   ▲                     │                      │
   │                     │                      │
   └────[success]────────┴─────[success]───────┘
```

**Retry Strategy:**
- Immediate retry: 0s
- Second retry: 2s
- Third retry: 4s
- Fourth retry: 8s
- Fifth retry: 16s (max)

---

## 8. Deployment Architecture

### 8.1 Environment Strategy

```
┌──────────────────────────────────────────────────────┐
│             ENVIRONMENT TOPOLOGY                      │
├──────────────────────────────────────────────────────┤
│                                                       │
│  ┌────────────────┐                                  │
│  │  PRODUCTION    │                                  │
│  ├────────────────┤                                  │
│  │ bxp.parkshare.com                                │
│  │ - Auto-scaling                                    │
│  │ - Full monitoring                                 │
│  │ - Daily backups                                   │
│  └────────────────┘                                  │
│                                                       │
│  ┌────────────────┐                                  │
│  │   STAGING      │                                  │
│  ├────────────────┤                                  │
│  │ staging-bxp.parkshare.com                        │
│  │ - Pre-production testing                          │
│  │ - Identical to prod config                        │
│  │ - Synthetic data                                  │
│  └────────────────┘                                  │
│                                                       │
│  ┌────────────────┐                                  │
│  │  DEVELOPMENT   │                                  │
│  ├────────────────┤                                  │
│  │ localhost:8080                                    │
│  │ - Docker Compose                                  │
│  │ - Hot reload                                      │
│  │ - Local database                                  │
│  └────────────────┘                                  │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 8.2 CI/CD Pipeline

```
┌──────────────────────────────────────────────────────┐
│              CI/CD WORKFLOW (GitHub Actions)          │
├──────────────────────────────────────────────────────┤
│                                                       │
│  Developer Push                                       │
│       │                                               │
│       ▼                                               │
│  ┌────────────┐                                      │
│  │  Checkout  │                                      │
│  │    Code    │                                      │
│  └─────┬──────┘                                      │
│        │                                              │
│        ▼                                              │
│  ┌────────────┐                                      │
│  │ Run Tests  │                                      │
│  │  - Unit    │                                      │
│  │  - Int.    │                                      │
│  │  - BDD     │                                      │
│  └─────┬──────┘                                      │
│        │                                              │
│        ▼                                              │
│  ┌────────────┐                                      │
│  │   Build    │                                      │
│  │    JAR     │                                      │
│  └─────┬──────┘                                      │
│        │                                              │
│        ▼                                              │
│  ┌────────────┐                                      │
│  │  Deploy    │                                      │
│  │  Railway   │                                      │
│  └─────┬──────┘                                      │
│        │                                              │
│        ▼                                              │
│  ┌────────────┐                                      │
│  │ Run DB     │                                      │
│  │ Migrations │                                      │
│  └─────┬──────┘                                      │
│        │                                              │
│        ▼                                              │
│  ┌────────────┐                                      │
│  │Smoke Tests │                                      │
│  │  - Health  │                                      │
│  │  - API     │                                      │
│  └────────────┘                                      │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 8.3 Scaling Strategy

**Vertical Scaling (Phase 1: MVP)**
- Increase RAM/CPU on Railway
- Sufficient for 0-1,000 users

**Horizontal Scaling (Phase 2: Growth)**
- Multiple application instances
- Load balancer
- Redis cluster
- Database read replicas

**Auto-scaling Triggers:**
- CPU > 70% for 5 minutes
- Memory > 80%
- Request queue > 100

---

## 9. Testing Strategy

### 9.1 Test Pyramid

```
┌──────────────────────────────────────────────────────┐
│                 TEST PYRAMID                          │
├──────────────────────────────────────────────────────┤
│                                                       │
│                   ┌─────────┐                        │
│                   │   E2E   │  (10%)                 │
│                   │ (Manual)│                        │
│                   └─────────┘                        │
│                 ┌─────────────┐                      │
│                 │     BDD     │  (30%)               │
│                 │ Integration │                      │
│                 └─────────────┘                      │
│            ┌───────────────────────┐                 │
│            │       Unit Tests      │  (60%)          │
│            │  (Fast, Isolated)     │                 │
│            └───────────────────────┘                 │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 9.2 BDD Test Coverage

**Critical Business Flows (100% Coverage):**

1. **Authentication**
   - User registration (valid, duplicate, invalid)
   - Login (success, failure, blocked accounts)
   - Token refresh and expiration

2. **Slot Management**
   - List slot (success, duplicate prevention)
   - Set availability (one-time, recurring, conflicts)
   - Update and deactivation

3. **Booking Lifecycle**
   - Create booking (success, conflicts, validation)
   - Concurrent booking prevention
   - Cancellation (before/after check-in)
   - Automatic completion

4. **Payment Flow**
   - Payment processing (success, failure)
   - Escrow and release
   - Weekly payout automation
   - Refund handling

5. **Guard Operations**
   - Magic link authentication
   - QR code validation
   - Plate search
   - Entry authorization

### 9.3 Testing Tools

**Backend:**
- JUnit 5 (unit tests)
- Mockito (mocking)
- Testcontainers (integration with real PostgreSQL)
- Cucumber (BDD)
- REST Assured (API testing)

**Frontend:**
- Vitest (unit tests)
- React Testing Library (component tests)
- Playwright (E2E - optional for MVP)

---

## 10. Operational Architecture

### 10.1 Observability Stack

```
┌──────────────────────────────────────────────────────┐
│                OBSERVABILITY                          │
├──────────────────────────────────────────────────────┤
│                                                       │
│  ┌────────────────────────────────────────────┐     │
│  │             LOGGING                        │     │
│  ├────────────────────────────────────────────┤     │
│  │ - Structured JSON logs                     │     │
│  │ - Request/Response logging                 │     │
│  │ - Error stack traces                       │     │
│  │ - Audit trail                              │     │
│  │                                            │     │
│  │ Storage: Railway logs / CloudWatch         │     │
│  └────────────────────────────────────────────┘     │
│                                                       │
│  ┌────────────────────────────────────────────┐     │
│  │            METRICS                         │     │
│  ├────────────────────────────────────────────┤     │
│  │ - Request rate, latency                    │     │
│  │ - Error rate, status codes                 │     │
│  │ - Database connection pool                 │     │
│  │ - JVM memory, GC                           │     │
│  │ - Business metrics (bookings, GMV)         │     │
│  │                                            │     │
│  │ Tool: Spring Boot Actuator + Prometheus    │     │
│  └────────────────────────────────────────────┘     │
│                                                       │
│  ┌────────────────────────────────────────────┐     │
│  │            TRACING                         │     │
│  ├────────────────────────────────────────────┤     │
│  │ - Request flow across services             │     │
│  │ - Database query timing                    │     │
│  │ - External API calls                       │     │
│  │                                            │     │
│  │ Tool: Spring Boot Actuator (Future)        │     │
│  └────────────────────────────────────────────┘     │
│                                                       │
│  ┌────────────────────────────────────────────┐     │
│  │           ALERTING                         │     │
│  ├────────────────────────────────────────────┤     │
│  │ - Error rate > 5%                          │     │
│  │ - Response time > 1s (P95)                 │     │
│  │ - Database connection failures             │     │
│  │ - Payment webhook failures                 │     │
│  │                                            │     │
│  │ Channel: Email / Telegram                  │     │
│  └────────────────────────────────────────────┘     │
│                                                       │
└───────────────────────────────────────────────────────┘
```

### 10.2 Backup & Recovery

**Database Backup:**
- Automated daily backups (Railway)
- 30-day retention
- Point-in-time recovery (PITR)

**Recovery Time Objectives:**
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 24 hours

**Disaster Recovery Plan:**
1. Detect incident
2. Assess impact
3. Restore from backup
4. Verify data integrity
5. Resume operations
6. Post-mortem analysis

---

## 11. Development Roadmap

### 11.1 Phase 1: Foundation (Weeks 1-4)

**Backend:**
- Project setup (Spring Boot, PostgreSQL, Redis)
- Database schema implementation
- Core entities (User, Slot, Booking, Payment)
- Authentication (JWT)
- Basic CRUD operations

**Frontend:**
- React project setup (Vite, Tailwind)
- Authentication pages
- Basic navigation

**Deliverable:** Working authentication system

### 11.2 Phase 2: Core Features (Weeks 5-8)

**Backend:**
- Slot listing and availability
- Booking creation with conflict detection
- Xendit payment integration
- Guard magic link authentication

**Frontend:**
- Slot search and listing
- Booking flow
- Payment integration
- Guard PWA

**Deliverable:** End-to-end booking flow

### 11.3 Phase 3: Polish & Launch (Weeks 9-12)

**Backend:**
- Weekly payout automation
- Notification system
- Admin dashboard
- Performance optimization

**Frontend:**
- Owner dashboard
- Earnings page
- Admin panel
- Mobile optimization

**Testing:**
- BDD test suite completion
- Integration testing
- Load testing

**Deliverable:** Production-ready application

### 11.4 Post-Launch (Month 2-3)

- Monitor metrics and errors
- Gather user feedback
- Iterate on UX pain points
- Performance optimization
- Prepare for second property

---

## 12. Cost & Scaling Model

### 12.1 Monthly Operational Costs

**Infrastructure (Railway):**
- Base: ₱1,200/month
- Scales with usage

**Third-Party Services:**
- Xendit: Pay-per-transaction (2.9% payment, ₱25 payout)
- Semaphore: ₱0.50/SMS
- Cloudinary: Free tier (10GB)

**Total: ~₱3,000/month for MVP**

### 12.2 Break-Even Analysis

**Fixed Costs:** ₱1,750/month
**Variable Cost per Booking:** ₱1.85 (Xendit payment fee + SMS)
**Revenue per Booking:** ₱6.00 (10% platform fee on ₱60 avg)
**Contribution Margin:** ₱4.15

**Break-even: 422 bookings/month**

Achievable at Brixton Place (current Viber volume: 450-750/month)

### 12.3 Profitability Scenarios

**Low (500 bookings/month):**
- Revenue: ₱3,000
- Costs: ₱2,125
- **Profit: ₱875/month**

**Medium (1,000 bookings/month):**
- Revenue: ₱6,000
- Costs: ₱3,350
- **Profit: ₱2,650/month**

**High (2,000 bookings/month):**
- Revenue: ₱12,000
- Costs: ₱6,200
- **Profit: ₱5,800/month**

### 12.4 Scaling Economics

**At 5 properties (10,000 bookings/month):**
- Infrastructure: ₱10,000/month
- Revenue: ₱60,000/month
- **Profit: ₱40,000/month**

**Unit economics remain strong at scale**

---

## Appendices

### A. Technology Alternatives Evaluated

| Category | Selected | Alternatives | Decision Rationale |
|----------|----------|--------------|-------------------|
| Backend | Java 25 + Spring Boot | Node.js, Python | Virtual threads, type safety, mature ecosystem |
| Database | PostgreSQL | MySQL, MongoDB | ACID compliance, JSONB, row-level locking |
| Cache | Redis | Memcached | Multiple use cases, pub/sub, persistence |
| Frontend | React | Vue, Angular | Ecosystem size, component reusability |
| Hosting | Railway | AWS, Heroku, DigitalOcean | Simplicity, cost, integrated services |
| Payments | Xendit | PayMongo, Stripe | Local payment methods, pricing |

### B. Security Compliance

**Data Protection:**
- PII encrypted in transit (TLS 1.3)
- Passwords hashed (BCrypt)
- Audit logging enabled

**Privacy:**
- User data isolated by property
- Soft deletes (no data loss)
- GDPR-compliant data export

**Financial:**
- PCI-DSS compliance (via Xendit)
- Transaction audit trail
- Fraud detection (manual review for MVP)

### C. Glossary

- **BDD:** Behavior-Driven Development
- **RBAC:** Role-Based Access Control
- **TTL:** Time To Live
- **PWA:** Progressive Web App
- **GMV:** Gross Merchandise Value
- **ACID:** Atomicity, Consistency, Isolation, Durability

---

## Revision History

| Version | Date | Author | Changes |
|---------|------|--------|---------|
| 1.0 | 2024-12-30 | Founder | Initial draft with code samples |
| 2.0 | 2024-12-30 | Founder | Architecture-focused rewrite with UML diagrams |

---

## Approvals

**Technical Lead:** [Founder]  
**Date:** December 30, 2024  
**Status:** Approved for Implementation

---

**End of Technical Architecture Document**
