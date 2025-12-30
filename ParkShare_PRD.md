# ParkShare - Product Requirements Document

**Version:** 1.0 (Final)  
**Last Updated:** December 30, 2024  
**Launch Target:** February 2026 (Soft Launch - Brixton Place)  
**Product Owner:** Solo Founder

---

## Table of Contents

1. [Product Overview](#1-product-overview)
2. [Features & User Flows](#2-features--user-flows)
   - 2.1 [Parking Owner Features](#21-parking-owner-features)
   - 2.2 [Parking Renter Features](#22-parking-renter-features)
   - 2.3 [PMO/Admin Features](#23-pmoadmin-features)
   - 2.4 [Security Guard Features](#24-security-guard-features)

---

## 1. Product Overview

### 1.1 Product Identity

**Name:** ParkShare  
**Tagline:** Share. Park. Go.  
**Domain Strategy:** Property-specific subdomains (e.g., `bxp.parkshare.com` for Brixton Place)

---

### 1.2 Product Description

ParkShare is a marketplace that connects condo residents who have unused parking spaces with residents who need temporary hourly parking for themselves or their guests.

---

### 1.3 Problem Statement

**Current Situation at Brixton Place:**

Residents share parking via an informal Viber group, creating multiple friction points:

**Operational Pain Points:**
- Chaotic Viber threads make it difficult to find available parking slots
- Manual payment coordination (peer-to-peer GCash/Maya transfers) creates trust issues and delays
- Google Forms endorsement process adds unnecessary administrative burden for owners
- Guard verification via radio calls is slow, error-prone, and creates entry delays
- No accountability, transaction history, or dispute resolution mechanism
- No structured search or booking system

**Market Inefficiencies:**
- Severe parking shortage: 1,900 units but only 1,100 slots (41% deficit)
- Latent supply untapped: Many owners avoid renting due to process hassle
- Current activity: 10-40 parking shares daily via Viber (validated demand)
- Minimal visitor parking (only 2 dedicated slots)
- Pricing inconsistency: ₱20-25/hour for cars, ₱15/hour for motorcycles (negotiable)

**User Pain Points:**
- **Owners:** Time-consuming coordination, no-show risk, manual forms
- **Renters:** Difficulty finding parking, waiting for responses, unclear availability
- **PMO:** Administrative burden processing endorsements, no visibility into activity
- **Security:** Manual verification, radio confusion during peak times

---

### 1.4 Solution

ParkShare digitizes the entire parking-sharing workflow:

**For Parking Owners:**
- One-time listing setup with calendar-based availability
- Automatic payment collection and weekly payouts
- Zero manual coordination or forms
- Earnings tracking and booking history

**For Renters/Residents:**
- Real-time search of available slots
- Instant booking with QR code confirmation
- Secure payment via Xendit (GCash, Maya, cards)
- Digital gate verification
- Book for self or guests

**For PMO:**
- Automated guest endorsement (replaces Google Forms)
- Real-time parking activity visibility
- Analytics dashboard
- Reduced administrative workload
- FREE for first 6 months

**For Security Guards:**
- QR code scanning via magic link login
- Clear guest details and vehicle information
- Backup plate search
- Reduced radio calls and confusion

---

### 1.5 Target Market

**Initial Launch: Brixton Place, Kapitolyo, Pasig City (February 2026)**

**Property Details:**
- 2 towers: Brent (A) and Weston (B)
- ~46 floors per tower
- ~1,900 residential units
- ~1,100 parking slots (41% shortage)
- Slot numbering: A3045 (Tower A, Basement 3, Slot 045)
- All parking underground/covered

**Demographics:**
- Mixed (young professionals, families, retirees)
- 60-70% car ownership rate
- Multiple-car households common
- Active Viber sharing community

**Market Validation:**
- Daily shares: 10-20 (regular), 20-40 (peak/holidays)
- Monthly volume: 450-750 transactions
- Current pricing: ₱20-25/hour cars, ₱15/hour motorcycles
- Active suppliers: 10-20 on Viber
- Latent suppliers: 50-100+ (would rent if easier)

**User Segments:**

1. **Parking Owners** (~1,100 potential, target 100 active at launch)
   - Residents with predictable unused slot times
   - Currently 10-20 active on Viber
   - 50-100+ latent (don't participate due to hassle)

2. **Parking Renters** (~800 without parking + all with guests)
   - Residents without allocated slots
   - Residents temporarily needing extra space
   - Residents hosting guests (primary use case)

**Access Control:**
- ✅ Verified Brixton residents only (both sides)
- ✅ Residents book on behalf of guests
- ✅ Guests receive QR via resident (no app access)
- ❌ No external/non-resident users

**Expansion Roadmap:**
- **Q2 2026:** 5-10 Metro Manila condos
- **Q3-Q4 2026:** B2B property management partnerships

---

### 1.6 Success Metrics (6 Months)

**Adoption:**
- 50+ parking owners onboarded
- 200+ residents registered
- 100+ bookings Month 1
- 500+ bookings Month 6

**Engagement:**
- 70%+ booking completion rate
- 3+ bookings per owner per month average
- 50%+ repeat renter rate

**Financial:**
- ₱10,000+ GMV Month 1
- ₱50,000+ GMV Month 6
- ₱5,000+ monthly platform revenue (10% fee)

**Operational:**
- Zero manual payment interventions
- <5% booking cancellation rate
- PMO satisfaction 8/10+

---

## 2. Features & User Flows

---

## 2.1 PARKING OWNER FEATURES

---

### 2.1.1 Account Setup & Verification

**Registration:**
- Email + password OR social login (Google, Facebook)
- Resident verification:
  - Unit number (e.g., "A2501")
  - Proof of residency upload (utility bill, lease) OR PMO manual verification
- Link payout: GCash or Maya account
- Profile: Name, phone, photo (optional)

**Verification:**
- Auto if unit matches PMO database (Phase 2)
- Manual PMO review if needed (Phase 1)
- Approval time: ~24 hours

---

### 2.1.2 Listing a Parking Space

**Slot Identification:**
- Select from interactive parking map
- Format: A3045 (Tower A, Basement 3, Slot 045)
- Map shows all basement levels

**Specifications:**
- Slot type: "Covered (Underground)" - auto-populated
- Vehicle types accepted: Multi-select
  - ☐ Motorcycle
  - ☐ Compact car
  - ☐ Sedan
  - ☐ SUV
  - ☐ Van
- Location notes: Optional text (100 chars)
  - Examples: "Near elevator," "Corner slot," "Wide space"

**Pricing:**
- Car rate: ₱20-100/hour (platform suggests ₱25)
- Motorcycle rate: ₱10-30/hour (platform suggests ₱15)
  - Only shown if "Motorcycle" checked
- Owner can adjust anytime

**Visual:**
- No individual slot photos required
- Interactive map shows exact location
- Landmarks indicated (elevators, exits, stairs)

**Status:**
- Slot listed as "Not Available" by default
- Owner sets availability separately

---

### 2.1.3 Managing Availability

**Calendar-Based System:**

**Interface:**
- Monthly/weekly calendar views
- Daily time-slot grid

**Default State:**
- Slot NOT available (owner uses it)
- Owner manually marks available dates/times

**Methods:**
1. **One-time:** Click date → set time range
2. **Recurring:** Weekly schedule (e.g., "Mon-Fri 8am-6pm")

**Examples:**
- "Vacation Jan 10-20, mark all days available"
- "Every weekday 8am-6pm (work hours)"
- "This Saturday only, 2pm-10pm"

**Blocking:**
- Can block available dates if plans change
- Cannot block if booking exists (must cancel first)

**UI:**
- Color coding: Gray (unavailable), Green (available), Blue (booked)
- Quick actions: "Available today," "Available this week"

---

### 2.1.4 Managing Bookings

**Views:**

**Upcoming Bookings:**
- Future reservations list
- Shows: Date, time, renter name (first + last initial), car details, earnings
- Filter: This week, Next 7 days, This month

**Active Bookings:**
- Currently ongoing
- Real-time status: "Guest checked in 2:30 PM, ends 5:00 PM"
- Countdown timer

**History:**
- Past bookings
- Search: Date range, renter, earnings
- Export CSV

**Details:**
- Renter: First + last initial, photo, booking count
- Full name visible after booking confirmed
- Guest/vehicle: Name, phone, make/model/color/plate
- Timing: Start, end, duration
- Earnings: Gross, fee (10%), net
- Status: Confirmed → Active → Completed
- QR code (if needed)

**Actions:**

**Cancel Booking:**
- Allowed before guest arrival
- No penalty to owner
- Renter auto-refunded
- Notifications sent

**Contact Renter:**
- In-app chat (booking-specific)
- Short-lived (expires 24h after booking ends)
- Use cases: coordination, issues

**Notifications:**
- "New booking: [Renter] booked [Date, Time]"
- "Guest checked in" (guard scan)
- "Booking completed. ₱54 added to balance"
- "Payment deposited to GCash"

---

### 2.1.5 Earnings & Payouts

**Dashboard:**

**Current Balance:**
- Pending payout amount (since last Friday)
- Breakdown: Bookings count, gross, fees, net
- Next payout: "Friday, Jan 10"

**This Week:**
- Running total (resets Friday post-payout)
- Contributing bookings list

**History:**
- Past payouts with dates/amounts
- Download statements (PDF)

**Transaction Detail:**
```
Booking #12345
Monday, Jan 6, 2-5pm (3 hours)
Renter: Juan D.
Gross: ₱60 (₱20/hr × 3)
Fee (10%): -₱6
Net: ₱54
Status: Paid out Jan 10
```

**Payout Process:**

**Schedule:** Every Friday, automatic batch

**Flow:**
```
1. Bookings complete during week
2. When rental time ends:
   → Payment released (credited to ParkShare balance)
   → Owner sees updated balance
   → Money still in Xendit escrow
3. Friday 12:00 AM: Weekly payout triggered
   → Xendit transfers to owner's GCash/Maya
4. Owner receives SMS: "ParkShare payout: ₱324"
5. Visible in GCash/Maya (immediate or 1-2 hours)
```

**Payment Release Timing:**
- **Release to balance:** When booking rental time ENDS
- **Actual payout:** Every Friday (batch to GCash/Maya)
- **Example:**
  ```
  Mon 2pm: Renter books 2-5pm, pays ₱60 → Xendit escrow
  Mon 2:30pm: Guest arrives, scans QR → Check-in
  Mon 5pm: Booking ends → ₱54 credited to balance
  Fri 12am: ₱54 transferred to GCash
  ```

**Rules:**
- **Minimum payout:** ₱50
  - Under ₱50 on Friday rolls to next week
- **Platform fee:** 10% (auto-deducted before crediting)
- **Payout method:** GCash or Maya (linked during setup)
- **Failed payout:** Owner notified to update details

**Balance Tracking:**
- ParkShare maintains internal ledger (database)
- Tracks: Credits, payouts, current balance
- Reconciled weekly with Xendit
- Owner sees real-time balance (queries database)

---

## 2.2 PARKING RENTER FEATURES

---

### 2.2.1 Searching for Parking

**Search Form:**
- Vehicle type: Dropdown (Motorcycle / Car)
- Date: Calendar (today to 30 days ahead)
- Start time: Dropdown (30-min intervals)
- Duration: 1-72 hours (1-hour increments)
  - **Maximum:** 72 hours (3 days) with API validation

**Results:**

**Display (Grid/List):**
- Slot number (A3045)
- Location: "Brent Tower, Basement 3, Near elevator"
- Slot type: "Covered (Underground)"
- Vehicle types: Icons (Motorcycle/Car compatible)
- Rate: "₱25/hour" or "₱15/hour (motorcycle)"
- **Total:** "₱75 (3 hours)" - auto-calculated
- Owner: Photo, first + last initial (e.g., "Maria S."), "12 bookings"
- **View on Map** button

**Sort:**
- Price: Low to High
- Location: Closest to elevator/exit
- Popularity: Most bookings first

**Filters:**
- Vehicle type (set in search)
- Tower: Brent (A) / Weston (B)
- Price range: ₱0-50 / ₱50-100 slider

**No Results:**
- "No parking available. Try different dates/times."
- Suggest alternative times if nearby slots exist

---

### 2.2.2 Booking Flow

**Step 1: Select Slot**
- Slot detail page:
  - Map showing exact location
  - Specs, owner info (first + last initial)
  - Summary:
    - Date: Jan 10, 2025
    - Time: 2:00 PM - 5:00 PM (3 hours)
    - Rate: ₱25/hour
    - **Total: ₱75**
  - **"Book This Slot"**

**Step 2: Guest Details**
- First name (required)
- Last name (required)
- Phone (required, PH format: +63)
- Booking for: Dropdown
  - "Myself" (renter is driver)
  - "A guest"
- Car make (required, e.g., "Toyota")
- Car model (required, e.g., "Vios")
- Car color (required, dropdown)
- Plate number (required, ABC 1234 format)

**Terms:**
- Checkbox: "I agree to Terms & Cancellation Policy"
  - Free cancellation up to 1 hour before
  - No refunds for early checkout
  - Full duration charged
  - Max 72 hours

**Step 3: Review**
```
Slot: A3045 (Brent Tower, Basement 3)
Owner: Maria S. (15 bookings)
Date: Jan 10, 2025, 2-5pm (3 hours)
Guest: Juan Dela Cruz, +63 917 123 4567
Vehicle: Toyota Vios, Silver, ABC 1234
Total: ₱75
Payment: (GCash/Maya/Card via Xendit)
```
**"Confirm & Pay"**

**Step 4: Payment**
- Xendit checkout
- Options: GCash, Maya, Cards
- Secure processing
- Return to ParkShare

**Step 5: Confirmation**
```
✅ Booking Confirmed!
Booking #12345
Slot: A3045 (Brent, Basement 3)
Jan 10, 2-5pm
Guest: Juan Dela Cruz, Toyota Vios Silver, ABC 1234

QR Code: [Large QR displayed]

Instructions:
1. Guest shows QR at gate
2. Guard scans to verify
3. Proceed to Basement 3, Slot A3045

[Download QR] [Share QR] [View Details]
```

**Notifications:**
- SMS: "Booking confirmed! Show QR at gate."
- Optional SMS to guest's phone
- Push notification (if app)
- Email with QR attached

**Booking Rules:**
- Min: 1 hour
- Max: 72 hours (3 days) - API enforced
- Advance: Up to 30 days
- No overlaps (slot already booked)
- No past dates

---

### 2.2.3 During Active Booking

**Booking Detail Page:**
- Status: "Confirmed - Awaiting" or "Active - Checked in"
- Countdown: "2 hours 15 mins remaining"
- Slot info + map
- QR code (always visible)
- Guest details
- Start/end time

**Actions:**

**1. View/Share QR:**
- Large QR display
- Download (PNG)
- Share (SMS, Viber, WhatsApp, etc.)

**2. Contact Owner:**
- Chat button (booking-specific)
- Expires 24h after booking ends
- Use cases: "Can't find slot," "Issue with slot"

**3. Extend Booking:**
- If slot available for more hours
- Select hours (within 72h max)
- Pay additional
- Instant confirmation (no owner approval)

**4. Report Problem:**
```
Report Problem

Select issue:
○ Slot occupied
○ Slot blocked/inaccessible
○ Doesn't match description
○ Other (specify)

[Description]
[Upload photo - optional]
[Submit]
```

**Dispute Flow (Automatic):**
```
1. Renter submits → Booking flagged
   → Payment HELD (not released to owner)

2. Owner notified: "Renter reported: [Slot occupied]"

3. Owner options:
   A. Accept & Refund
      → Full refund to renter
      → Booking canceled
      → Notes for record
   
   B. Dispute Claim
      → Owner provides explanation + photo
      → System emails both: "Resolve directly"
      → Founder handles manually via support
      → Manual trigger: Refund/Partial/Release

4. No owner response in 24h:
   → Auto full refund to renter
   → Owner warning notification
```

**5. No Early Checkout:**
- Cannot end early for refund
- Pay for full booked duration
- Clearly stated in T&Cs

**6. Cancel Booking:**
- **Free:** Up to 1 hour before start
  - Full auto-refund
  - Owner notified
  - Availability reopened
- **No cancellation:** Within 1 hour or after start
  - No refund

**Notifications:**
- "Guest checked in at 2:30 PM" (guard scan)
- "Session ends in 30 mins" (extend option)
- "Booking ended. Thank you!"

---

### 2.2.4 After Booking

**Automatic:**
- Status: "Completed"
- Receipt generated (PDF)
- Added to history
- Owner payment released (if not disputed)

**Renter Can:**

**1. View Receipt:**
- Booking ID, date, time, duration
- Slot, guest/vehicle details
- Cost breakdown, payment method
- Owner name (full name post-booking)
- Download PDF, email self

**2. Booking History:**
- All past bookings
- Search: Date, owner, location
- Actions: "Book Again," "View Receipt"

**3. Rebook:**
- "Book Again" pre-fills slot
- Quick repeat booking

**4. Contact Support:**
- Email link for issues
- Response: 24-48 hours (manual MVP)

**5. Rate Owner (Phase 2):**
- Not in MVP
- Add when scaling to multiple condos

---

## 2.3 PMO/ADMIN FEATURES

**PMO Dashboard (Web Admin Panel)**

---

### 2.3.1 Real-Time Monitoring

**Overview Cards:**
- Active bookings: **5**
- Total today: **18**
- Occupancy: **5/1,100 (0.45%)**
- GMV today: **₱810**

**Active Bookings Table:**
- Slot, Guest name, Vehicle, Owner, Unit
- Check-in time, Ends at, Time remaining
- Status: 🟢 Active
- **Export CSV**

**Guest List (Backup Verification):**
- Today's expected guests
- Expected arrival, QR thumbnail
- Status: ⏳ Awaiting / ✅ Checked in
- **Search:** Name, plate, slot
- Use: Guard calls, concierge manual verify

---

### 2.3.2 Analytics & Reporting

**Date Range:** Today / Week / Month / Custom

**Metrics:**
- Total bookings (daily graph)
- Completion rate (%)
- Avg duration (hours)
- Peak hours/days

**Utilization:**
- Total slots: 1,100
- Shared on ParkShare: 85 (7.7%)
- Daily avg: 22 bookings
- Rate: 2%

**Revenue:**
- GMV: ₱45,000
- Platform: ₱4,500 (10%)
- Avg transaction: ₱68

**Top:**
- Top 5 owners (bookings/earnings)
- Top 5 renters (bookings made)

**Export:** PDF report, Excel raw data

---

### 2.3.3 User Management

**Residents List:**
- Name, Unit, Role (Owner/Renter/Both)
- Member since, Total bookings
- Status: 🟢 Active / 🔴 Blocked
- **Search:** Name, unit
- **Filter:** Role, status, date

**User Profile:**
- Contact, verification status
- Parking slots owned
- Booking history (both sides)
- Dispute history

**Block/Unblock:**
- PMO can block users
- Blocked: Cannot list/book, existing canceled
- Reason required (logged)

**Verification:**
- PMO manual verify if auto fails
- Can un-verify if fraudulent

**Owner Approval:**
- ✅ Auto-approve (once verified)
- No manual approval per listing
- Matches Viber (anyone can post)
- PMO override: Disable specific listings

---

### 2.3.4 Dispute Monitoring

**Disputes List (Monitor Only):**
- Date, Booking ID, Renter vs Owner
- Issue type, Status
- Resolution: Refund/Partial/Released
- **PMO does NOT resolve**

**PMO Can:**
- View details (description, photos)
- See auto-resolution results
- Monitor patterns (bad actors)
- Alert founder if needed

**Escalated cases:** Founder handles manually

---

### 2.3.5 Settings

**Property:**
- Name: Brixton Place
- Subdomain: bxp.parkshare.com
- Contact, hours, rules

**Parking Layout:**
- Upload/update map images
- Mark slot numbers
- Update if renovations

**Rules:**
- Min/max duration (editable)
- Cancellation policies
- Fee structures

**Access:**
- Add/remove PMO staff
- Roles: Admin, Viewer

---

## 2.4 SECURITY GUARD FEATURES

**Guard App (PWA)**

---

### 2.4.1 Authentication (Magic Link)

**Login Flow:**

**Step 1: Open App**
- Navigate: `bxp.parkshare.com/guard`
```
ParkShare Guard Login
Brixton Place

Mobile number:
[+63 ___ ___ ____]

[Send Login Link]
```

**Step 2: SMS Sent**
- One-time token generated (UUID)
- Stored in Redis (15-min expiry)
- SMS via Semaphore:
```
ParkShare Guard Login:
https://bxp.parkshare.com/guard/login?token=abc123

Expires in 15 minutes.
```

**Step 3: Click Link**
- Opens in SMS
- System validates token
- Token deleted (one-time use)
- Session created (12-hour duration)
- Redirected to home

**Step 4: Active Session**
- Use app for 12 hours (one shift)
- After 12h, need new magic link

**Security:**
- No password
- Token expires 15 mins
- One-time use
- 12-hour session
- PMO controls access (by phone)

**Setup:**
- PMO adds guards (name, phone)
- Guard receives welcome SMS
- Request new link anytime

---

### 2.4.2 QR Scanning (Primary)

**Home Screen:**
```
ParkShare Guard
Brixton Place

[SCAN QR CODE] (Large)

[Search by Plate] (Small)

Today:
✓ 12 checked in
⏳ 3 awaiting

[View Map] [Logout]
```

**Scan Process:**

**Step 1: Tap "Scan QR"**
- Camera opens (native API)
- Point at guest's QR
- Validates (1-2 seconds)

**Step 2: Results**

**✅ VALID:**
```
✅ VALID BOOKING

Guest: Juan Dela Cruz
Phone: +63 917 123 4567

Vehicle:
Toyota Vios, Silver
Plate: ABC 1234

Slot: A3045
Location: Brent, Basement 3

Valid Until: 5:00 PM
Remaining: 2h 30m

Owner: Maria Santos (A2501)

[✓ Allow Entry]
```

**Guard:**
1. Verifies plate: ABC 1234 ✓
2. Taps "Allow Entry"
3. System logs check-in
4. Notifications sent
5. Guest proceeds to B3, A3045

**❌ INVALID:**
```
❌ INVALID BOOKING

Reason:
• Expired / Canceled / Not found

DO NOT ALLOW ENTRY

Contact unit owner/tenant via
radio for verification.

[Deny Entry]
```

**Guard:**
- Denies entry
- Radios concierge: "Invalid booking, Unit A2501"
- Concierge contacts owner to verify
- If legit (app glitch), concierge manual override
- Else guest contacts resident

**⚠️ PLATE MISMATCH:**
```
⚠️ PLATE MISMATCH

Expected: ABC 1234
Actual: XYZ 5678

Guest: Juan Dela Cruz
Valid Until: 5:00 PM

ENTRY DENIED

Plate must match for security.
Guest contact resident.

[Deny Entry]
```

**Guard:**
- **Hard block** (no override)
- Denies entry
- Guest resolves with resident
- Radio concierge if disputed

**Rationale:** Strict plate enforcement

---

### 2.4.3 Manual Search (Backup)

**Use Case:**
- QR damaged, phone dead, scanner error

**Process:**

**Step 1: Tap "Search by Plate"**
```
Manual Search

Plate number:
[ABC 1234]

[Search]
```

**Step 2: Results**
```
Found 1 booking:

#12345
Guest: Juan Dela Cruz
Vehicle: Toyota Vios Silver, ABC 1234
Slot: A3045 (Brent, B3)
Valid: 2-5pm

[View Details]
```

**Step 3: Same Validation**
- Full guest/vehicle details
- Guard verifies, allows
- System logs check-in

**No Results:**
```
No bookings: ABC 1234

Guest should:
1. Check QR code
2. Contact resident
3. Verify booking

[Try Again] [Back]
```

---

### 2.4.4 Guard App (Minimal)

**Features:**

**Home:**
- Scan QR (large, primary)
- Search by Plate (secondary)
- Today stats: ✓12 | ⏳3
- View Map, Logout

**Map:**
- All basement levels
- Active ParkShare bookings highlighted
- Help guests find slots
- Reference: "A3045? B3, near elevator right"

**Recent Activity (Optional):**
- Last 5 scans
- Time, guest, slot, result (✅/❌)

**Settings:**
- Guard name
- Shift start
- Logout

**Design:**
- Ultra-simple (2 main actions)
- Large buttons
- Clear visual (Green=go, Red=stop)
- Minimal text
- Fast (1-2 sec results)

---

## 3. Technical Architecture

### 3.1 Architecture Overview

**Note:** Full technical architecture is documented in `parkshare_technical_architecture.md`

**High-Level Stack:**
- **Backend:** Java 25 + Spring Boot 3.4 + Virtual Threads
- **Frontend:** React 18 + Tailwind CSS + Vite
- **Database:** PostgreSQL 17 (primary) + Redis 7.2 (cache/queue)
- **Infrastructure:** Railway (PaaS deployment)
- **External Services:** Xendit (payments), Semaphore (SMS), Cloudinary (files)

**Architecture Style:**
- Monolithic application (MVP)
- RESTful API
- Mobile-first Progressive Web App (PWA)
- Microservices-ready (future scaling)

**Key Technical Decisions:**

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Language | Java 25 | Virtual threads for high concurrency, type safety, mature ecosystem |
| Database | PostgreSQL | ACID compliance, row-level locking (booking conflicts), JSONB support |
| Deployment | Railway | Simple, cost-effective (~₱3k/month), integrated PostgreSQL + Redis |
| Payment Gateway | Xendit | Local payment methods (GCash/Maya), competitive pricing (2.9%) |

**System Boundaries:**
- Single property per subdomain (e.g., `bxp.parkshare.com`)
- Property-level data isolation
- Multi-property support via subdomains

---

## 4. Development Roadmap

### 4.1 Development Phases

**Total Timeline:** 12 weeks (January - March 2026)  
**Launch Target:** February 28, 2026 (Soft Launch)

---

### 4.2 Phase 1: Foundation (Weeks 1-4)

**Goal:** Core infrastructure and authentication

**Backend (Weeks 1-2):**
- [ ] Project setup (Spring Boot, PostgreSQL, Redis)
- [ ] Database schema implementation
- [ ] Core entities (User, Property, ParkingSlot, Booking, Payment)
- [ ] Repository layer (Spring Data JPA)
- [ ] Authentication (JWT + Spring Security)
- [ ] User registration endpoint
- [ ] User login endpoint
- [ ] Email verification flow

**Frontend (Weeks 3-4):**
- [ ] React project setup (Vite + Tailwind)
- [ ] Design system foundations (colors, typography, components)
- [ ] Authentication pages (register, login, verify email)
- [ ] Protected route wrapper
- [ ] API client (Axios + interceptors)
- [ ] Global state management (Zustand)
- [ ] Responsive layout (mobile-first)

**Testing:**
- [ ] Unit tests (authentication logic)
- [ ] Integration tests (user registration flow)

**Deliverable:** Working authentication system with protected routes

---

### 4.3 Phase 2: Core Booking Flow (Weeks 5-8)

**Goal:** End-to-end booking creation and payment

**Backend (Weeks 5-6):**
- [ ] Parking slot CRUD endpoints
- [ ] Slot availability management
- [ ] Booking creation endpoint
- [ ] Booking conflict detection (row-level locking)
- [ ] Xendit payment integration
  - [ ] Create invoice API
  - [ ] Webhook handler (payment status)
  - [ ] Escrow logic
- [ ] QR code generation
- [ ] Guard magic link authentication
- [ ] Guard QR scan endpoint
- [ ] Guard plate search endpoint

**Frontend (Weeks 7-8):**
- [ ] Slot listing page (owner)
  - [ ] Create slot form
  - [ ] Set availability calendar
  - [ ] View my slots
- [ ] Slot search page (renter)
  - [ ] Search filters (date, time, vehicle type)
  - [ ] Available slots list
  - [ ] Slot details modal
- [ ] Booking flow
  - [ ] Guest/vehicle details form
  - [ ] Booking confirmation screen
  - [ ] Payment redirect (Xendit)
  - [ ] Payment success/failure handling
  - [ ] QR code display
- [ ] Guard PWA
  - [ ] Magic link login
  - [ ] QR scanner interface
  - [ ] Scan result screen (allow/deny)
  - [ ] Manual plate search
  - [ ] Parking map view

**Testing:**
- [ ] BDD scenarios (booking creation, conflict detection)
- [ ] Payment webhook testing (sandbox)
- [ ] QR code validation tests

**Deliverable:** Complete booking flow from search to payment to check-in

---

### 4.4 Phase 3: Owner & Admin Features (Weeks 9-10)

**Goal:** Owner dashboard and PMO admin panel

**Backend:**
- [ ] Owner bookings endpoint (upcoming, active, history)
- [ ] Owner earnings/balance endpoint
- [ ] Weekly payout batch job (scheduled)
- [ ] Xendit disbursement integration
- [ ] Booking cancellation logic
- [ ] Notification service
  - [ ] SMS via Semaphore
  - [ ] In-app notifications
- [ ] Admin dashboard endpoints
  - [ ] User management (list, block, verify)
  - [ ] Booking analytics
  - [ ] Property statistics
- [ ] Dispute creation endpoint (basic)

**Frontend:**
- [ ] Owner dashboard
  - [ ] Upcoming bookings list
  - [ ] Active bookings (live status)
  - [ ] Booking history
  - [ ] Cancel booking modal
- [ ] Earnings page
  - [ ] Current balance
  - [ ] This week earnings
  - [ ] Payout history
  - [ ] Transaction breakdown
- [ ] Admin panel (PMO)
  - [ ] User list (search, filter)
  - [ ] User profile view
  - [ ] Block/unblock user
  - [ ] Verify residency
  - [ ] Analytics dashboard
  - [ ] Booking activity log

**Testing:**
- [ ] BDD scenarios (cancellation, payout)
- [ ] Admin permission tests

**Deliverable:** Full owner experience and PMO admin tools

---

### 4.5 Phase 4: Polish & Testing (Weeks 11-12)

**Goal:** Production readiness

**Week 11: Bug Fixes & Optimization**
- [ ] Fix critical bugs from testing
- [ ] Performance optimization
  - [ ] Database query optimization
  - [ ] N+1 query elimination
  - [ ] Redis caching implementation
- [ ] Mobile responsiveness review
- [ ] Cross-browser testing (Chrome, Safari, Firefox)
- [ ] PWA offline mode testing (Guard app)

**Week 12: Final Testing & Launch Prep**
- [ ] Complete BDD test suite execution
- [ ] Load testing (1000 concurrent users)
- [ ] Security audit
  - [ ] OWASP Top 10 review
  - [ ] Penetration testing (manual)
  - [ ] Dependency vulnerability scan
- [ ] Production environment setup
  - [ ] Railway production deployment
  - [ ] Domain configuration (bxp.parkshare.com)
  - [ ] SSL certificate
  - [ ] Cloudflare setup
- [ ] Monitoring setup
  - [ ] Error tracking (logs)
  - [ ] Performance metrics
  - [ ] Alerting configuration
- [ ] Backup & recovery testing
- [ ] Documentation finalization
  - [ ] User guides
  - [ ] Admin manual
  - [ ] API documentation
- [ ] Soft launch deployment

**Deliverable:** Production-ready application

---

### 4.6 Post-Launch (Month 2-3)

**Ongoing Activities:**
- Monitor system health and errors
- Gather user feedback
- Iterate on UX pain points
- Fix bugs and edge cases
- Performance tuning based on real usage
- Prepare for second property expansion

---

## 5. Non-Functional Requirements

### 5.1 Performance Requirements

**Response Time:**
- API endpoints: P95 < 500ms, P99 < 1000ms
- Page load: First Contentful Paint < 1.5s, Time to Interactive < 3s
- Database queries: P95 < 100ms

**Throughput:**
- Support 100 concurrent users (MVP)
- Scale to 1,000 concurrent users (Phase 2)
- Handle 50 bookings per hour during peak times

**Efficiency:**
- Virtual threads enable 1000+ concurrent connections on single instance
- Redis caching reduces database load by 60%
- Image CDN (Cloudinary) reduces bandwidth usage

---

### 5.2 Scalability Requirements

**Vertical Scaling (MVP):**
- Single Railway instance
- 1 CPU, 2GB RAM initial allocation
- Auto-scale to 4 CPU, 8GB RAM if needed

**Horizontal Scaling (Future):**
- Stateless application design (enables load balancing)
- Redis session storage (shared across instances)
- Database connection pooling (HikariCP)
- Prepare for read replicas (PostgreSQL)

**Data Growth:**
- Support 10,000 users per property
- Handle 1M bookings per year
- Store 5 years of historical data

---

### 5.3 Availability & Reliability

**Uptime Target:**
- 99.5% availability (MVP)
- 99.9% availability (6 months post-launch)
- Downtime: Max 4 hours/month planned maintenance

**Reliability:**
- Zero data loss for financial transactions
- Automatic retry for failed external API calls (3 attempts, exponential backoff)
- Circuit breaker for external service failures
- Database backups: Daily, 30-day retention

**Disaster Recovery:**
- RTO (Recovery Time Objective): 1 hour
- RPO (Recovery Point Objective): 24 hours
- Automated database backups via Railway
- Point-in-time recovery capability

---

### 5.4 Security Requirements

**Authentication:**
- JWT tokens with RS256 signature
- Access token expiry: 15 minutes
- Refresh token expiry: 7 days
- Password hashing: BCrypt (cost factor 12)

**Authorization:**
- Role-Based Access Control (RBAC)
- Property-level data isolation
- Resource ownership validation

**Data Protection:**
- TLS 1.3 encryption in transit
- Sensitive data encrypted at rest (future)
- PII access logging
- GDPR-compliant data export/deletion

**Application Security:**
- Input validation (Bean Validation)
- SQL injection prevention (JPA parameterized queries)
- XSS prevention (input sanitization)
- CSRF protection (stateless JWT)
- Rate limiting: 300 requests/min per user

**Financial Security:**
- PCI-DSS compliance via Xendit (no card data stored)
- Transaction audit trail
- Payment webhook signature verification
- Escrow pattern (hold funds until release)

**Compliance:**
- Data Privacy Act of 2012 (Philippines)
- GDPR-ready (for EU residents)
- Audit logging (user actions, admin changes)

---

### 5.5 Usability Requirements

**Mobile-First Design:**
- Touch targets: Minimum 44×44 pixels
- Thumb-friendly navigation (bottom tabs)
- Swipe gestures for common actions
- Single-hand operation optimized

**Accessibility:**
- WCAG 2.1 Level AA compliance (future)
- Semantic HTML
- Keyboard navigation support
- Screen reader compatibility (future)

**User Experience:**
- Booking flow: Max 3 steps
- Average task completion: < 2 minutes
- Error messages: Clear, actionable
- Loading indicators: Present for operations > 1 second
- Form validation: Real-time feedback

**Internationalization (Future):**
- Support for English and Filipino languages
- Currency: PHP (Phase 1), multi-currency (future)
- Timezone: Asia/Manila

---

### 5.6 Maintainability Requirements

**Code Quality:**
- Test coverage: 80% unit tests, 100% critical paths (BDD)
- Code reviews: Required for all changes
- Static analysis: SonarLint, Checkstyle
- Documentation: Inline comments for complex logic

**Deployment:**
- Zero-downtime deployments
- Database migrations: Automated via Flyway
- Rollback capability: < 5 minutes
- Blue-green deployment (future)

**Monitoring:**
- Structured logging (JSON format)
- Error tracking and alerting
- Performance metrics (Spring Boot Actuator)
- Business metrics dashboard (bookings, GMV, errors)

**Technical Debt:**
- Refactor within 2 sprints of identification
- No known security vulnerabilities in production
- Dependency updates: Monthly review

---

### 5.7 Operational Requirements

**Support Hours:**
- Email support: 24/7 (response within 24 hours)
- Critical issues: Response within 1 hour

**Monitoring:**
- Real-time error alerts (email/Telegram)
- Daily health check reports
- Weekly analytics summary

**Backup & Recovery:**
- Database: Automated daily backups
- Code: GitHub (version control)
- Environment config: Encrypted in Railway

**SLA (Service Level Agreement):**
- API availability: 99.5%
- Payment processing: 99.9% (via Xendit)
- Support response: 24 hours (non-critical)

---

## 6. Risks & Mitigation

### 6.1 Technical Risks

#### Risk 1: Payment Gateway Downtime

**Risk Level:** HIGH  
**Impact:** Critical - Users cannot book, revenue loss  
**Probability:** Low (Xendit 99.9% uptime)

**Mitigation:**
- Use Xendit's redundant payment channels (GCash, Maya, cards)
- Implement retry logic with exponential backoff
- Display clear error messages to users
- Cache payment status for resilience
- Manual payment recording fallback (admin)

**Contingency:**
- If Xendit down > 1 hour, enable manual booking (PMO approves)
- Notify users via SMS/email of temporary issue
- Process payments retroactively when service restored

---

#### Risk 2: Database Corruption or Data Loss

**Risk Level:** HIGH  
**Impact:** Critical - Loss of bookings, payments, user data  
**Probability:** Very Low (Railway managed PostgreSQL)

**Mitigation:**
- Automated daily backups (Railway)
- Point-in-time recovery (PITR)
- Write-ahead logging (WAL)
- Soft deletes (never hard delete user data)
- Transaction audit trail

**Contingency:**
- Restore from most recent backup (< 24 hours old)
- Notify affected users
- Offer compensation for lost bookings

---

#### Risk 3: Booking Conflict (Double-Booking)

**Risk Level:** MEDIUM  
**Impact:** High - User trust erosion, operational headache  
**Probability:** Low (with proper implementation)

**Mitigation:**
- Database row-level locking (SELECT FOR UPDATE)
- Unique constraint on (slot_id, start_time, end_time)
- Pessimistic locking strategy
- Race condition testing (concurrent requests)
- Monitoring for conflict errors

**Contingency:**
- If double-booking occurs, immediately notify both parties
- PMO mediates resolution
- Full refund to affected renter
- Free booking credit as compensation

---

#### Risk 4: SMS Delivery Failure (Magic Links, Notifications)

**Risk Level:** MEDIUM  
**Impact:** Medium - Guards cannot login, users miss notifications  
**Probability:** Low-Medium (Semaphore 98% delivery rate)

**Mitigation:**
- Retry failed SMS (3 attempts)
- Fallback to email for magic links
- Allow guards to request new magic link
- In-app notifications as primary, SMS as backup

**Contingency:**
- Manual verification for guards (PMO)
- Email fallback for critical notifications
- Monitor SMS delivery rates daily

---

#### Risk 5: Virtual Threads Bugs (Java 25 Early Adoption)

**Risk Level:** LOW  
**Impact:** Medium - Performance issues, deadlocks  
**Probability:** Low (Java 25 stable, Spring Boot 3.4 optimized)

**Mitigation:**
- Avoid synchronized blocks (use ReentrantLock)
- Thorough load testing before launch
- Monitor thread metrics
- Rollback plan to traditional threads if needed

**Contingency:**
- Disable virtual threads in production
- Fall back to standard thread pool
- Minimal code changes required (configuration only)

---

### 6.2 Business Risks

#### Risk 6: Low User Adoption (Owners)

**Risk Level:** MEDIUM  
**Impact:** High - No inventory, platform fails  
**Probability:** Medium (unproven product)

**Indicators:**
- < 20 slots listed in first month
- < 5 active owners after 2 months

**Mitigation:**
- Pre-launch outreach to active Viber group owners (10-20 people)
- Simplified onboarding (max 5 minutes to list slot)
- Zero listing fees (revenue from bookings only)
- Early adopter incentives (0% platform fee for first month)
- Success stories and testimonials
- PMO endorsement and promotion

**Contingency:**
- Direct outreach to known slot owners
- Offer higher revenue share temporarily (5% vs 10%)
- Door-to-door marketing in building
- Partnership with PMO for official promotion

---

#### Risk 7: Low User Adoption (Renters)

**Risk Level:** MEDIUM  
**Impact:** High - No demand, owners leave  
**Probability:** Low-Medium (validated demand via Viber)

**Indicators:**
- < 50 registered renters in first month
- < 100 bookings in first month
- High bounce rate on landing page

**Mitigation:**
- Target existing Viber group members (immediate awareness)
- Simple, trustworthy booking flow (vs Viber chaos)
- Competitive pricing (₱20-25/hr, same as current)
- QR code convenience (vs manual coordination)
- Guest-friendly features (book on behalf)

**Contingency:**
- Aggressive social media marketing (Facebook groups)
- Referral program (₱50 credit for referrer and referee)
- Free first booking promotion
- Partnerships with building management

---

#### Risk 8: PMO Resistance or Non-Cooperation

**Risk Level:** MEDIUM  
**Impact:** High - Difficult to verify users, guards won't use app  
**Probability:** Low (PMO benefits from automation)

**Indicators:**
- PMO refuses to verify residents
- Guards continue using radio instead of app
- PMO blocks promotion in building

**Mitigation:**
- Free access for PMO (no cost)
- Demonstrate time savings (vs Google Forms)
- Built-in analytics dashboard for PMO
- Train guards during soft launch
- Official partnership agreement

**Contingency:**
- Self-verification system (user uploads utility bill)
- Gradual guard adoption (some use app, some don't)
- Guerrilla marketing (posters, flyers) if official channels blocked

---

#### Risk 9: Competitor Launch (Similar Platform)

**Risk Level:** LOW  
**Impact:** Medium - Market share dilution  
**Probability:** Low (niche market, high development cost)

**Indicators:**
- Another parking app launches at Brixton
- Existing player (e.g., national parking app) expands to condos

**Mitigation:**
- First-mover advantage (launch Feb 2026)
- Property-specific features (maps, slot numbers)
- Relationship with PMO and residents
- Fast iteration based on feedback
- Expand to 5 properties quickly (Q2 2026)

**Contingency:**
- Compete on features and UX
- Lower platform fee temporarily (5% vs 10%)
- Exclusive partnerships with properties
- Focus on underserved buildings

---

### 6.3 Operational Risks

#### Risk 10: Founder Burnout (Solo Developer)

**Risk Level:** MEDIUM  
**Impact:** High - Development stalls, launch delayed  
**Probability:** Medium (solo project, part-time development)

**Mitigation:**
- Realistic timeline (12 weeks, not 6)
- Prioritize MVP features only
- Leverage AI tools (Claude Code for coding)
- Outsource non-critical tasks (design, QA)
- Set boundaries (no weekends, 4 hours/day max)
- Take breaks every 2 weeks

**Contingency:**
- Extend timeline if needed (launch in March instead of Feb)
- Hire freelance developer for critical features
- Simplify MVP scope (cut nice-to-haves)

---

#### Risk 11: Scaling Costs Exceed Revenue

**Risk Level:** LOW  
**Impact:** Medium - Platform unsustainable  
**Probability:** Low (strong unit economics)

**Indicators:**
- Monthly costs > ₱10,000 before break-even
- Unprofitable even at 1,000 bookings/month

**Mitigation:**
- Break-even at 422 bookings/month (achievable)
- Railway auto-scales only when needed
- Owner pays payout fees (not platform)
- Monitor costs weekly

**Contingency:**
- Reduce infrastructure spend (downgrade Railway plan)
- Increase platform fee (10% → 12%)
- Negotiate lower Xendit rates (volume discount)
- Delay expansion to second property

---

#### Risk 12: Fraudulent Bookings or Abuse

**Risk Level:** LOW  
**Impact:** Medium - Revenue loss, user trust damage  
**Probability:** Low (closed community, verification required)

**Mitigation:**
- Verified residents only (both owners and renters)
- Plate number enforcement (guards check)
- Transaction audit trail
- Manual review for suspicious activity
- Rate limiting (prevent spam bookings)

**Contingency:**
- Block fraudulent users immediately
- Refund affected parties
- Improve verification process
- Report to PMO for building-level action

---

### 6.4 Risk Monitoring

**Weekly Risk Review:**
- Track key indicators for each risk
- Adjust mitigation strategies as needed
- Escalate high-probability risks to stakeholders

**Risk Dashboard:**
| Risk | Level | Status | Last Review |
|------|-------|--------|-------------|
| Payment downtime | HIGH | Monitored | Dec 30 |
| Low adoption (owners) | MEDIUM | Mitigating | Dec 30 |
| Low adoption (renters) | MEDIUM | Mitigating | Dec 30 |
| ... | ... | ... | ... |

---

## 7. Launch Plan

### 7.1 Launch Strategy

**Launch Type:** Soft Launch (Invite-Only)  
**Location:** Brixton Place, Kapitolyo, Pasig City  
**Date:** February 28, 2026  
**Duration:** 1 month (soft launch) → Full launch April 2026

**Rationale:**
- Test with friendly users before full rollout
- Gather feedback and fix bugs in controlled environment
- Build trust and testimonials
- Validate product-market fit

---

### 7.2 Pre-Launch Activities (Weeks 1-2 before launch)

#### Week -2: Preparation

**Technical:**
- [ ] Deploy to production (Railway)
- [ ] Configure domain (bxp.parkshare.com)
- [ ] SSL certificate setup
- [ ] Cloudflare DDoS protection
- [ ] Load testing (1000 concurrent users)
- [ ] Security audit completion
- [ ] Monitoring and alerting setup
- [ ] Backup verification
- [ ] Smoke tests on production

**Content:**
- [ ] Landing page copy finalized
- [ ] User guide (renter) written
- [ ] User guide (owner) written
- [ ] Guard manual created
- [ ] Admin manual created
- [ ] FAQ page completed
- [ ] Terms of Service and Privacy Policy published

**Partnerships:**
- [ ] PMO partnership agreement signed
- [ ] Guard training scheduled
- [ ] Property parking map uploaded
- [ ] Property rules configured

**Marketing:**
- [ ] Social media accounts created (Facebook, Instagram)
- [ ] Promotional materials designed (posters, flyers)
- [ ] Email templates for announcements
- [ ] SMS templates for notifications

---

#### Week -1: Seeding & Onboarding

**Owner Seeding (Target: 20 owners)**
- [ ] Identify 20 active Viber group owners
- [ ] Personal outreach (1-on-1 messages)
- [ ] Offer: 0% platform fee for first month
- [ ] Onboarding calls (10-15 min each)
- [ ] Help list slots and set availability
- [ ] Pre-verify accounts (PMO)

**Renter Seeding (Target: 50 renters)**
- [ ] Identify 50 frequent Viber renters
- [ ] Send invitation links (exclusive early access)
- [ ] Pre-verify accounts (PMO)
- [ ] Walk through booking flow (demo)

**Guard Training:**
- [ ] Schedule training session with all guards
- [ ] Hands-on demo (QR scanning, plate search)
- [ ] Provide printed quick reference guide
- [ ] Set up magic link phone numbers
- [ ] Trial run with test bookings

**PMO Onboarding:**
- [ ] Admin account setup
- [ ] Dashboard walkthrough
- [ ] User verification process training
- [ ] Analytics review
- [ ] Support escalation process

---

### 7.3 Launch Day (February 28, 2026)

**Morning (9:00 AM):**
- [ ] Final production health check
- [ ] Monitor server resources
- [ ] Founder standby for issues

**Announcement (10:00 AM):**
- [ ] Send email to all invited users (70 people)
- [ ] Post in Brixton Viber group
- [ ] Post on Brixton Facebook group
- [ ] Post flyers in elevators and bulletin boards
- [ ] Announcement: "ParkShare is now LIVE at Brixton! 🎉"

**Monitoring (All Day):**
- [ ] Monitor server errors (every 30 min)
- [ ] Track user registrations
- [ ] Track first bookings
- [ ] Respond to support requests (< 1 hour)
- [ ] Fix critical bugs immediately

**Evening Debrief (8:00 PM):**
- [ ] Review metrics (registrations, bookings, errors)
- [ ] Document issues and feedback
- [ ] Prioritize fixes for next day

---

### 7.4 Week 1: Active Support & Iteration

**Daily Activities:**
- Morning health check (errors, performance)
- Respond to support requests (< 2 hours)
- Fix bugs and deploy patches
- Reach out to inactive invitees
- Collect feedback via calls and messages

**Goals:**
- 50+ active users (owners + renters)
- 20+ slots listed
- 10+ bookings completed
- < 3 critical bugs
- Positive user sentiment

**Communication:**
- Daily Viber group updates (new features, fixes)
- Thank early adopters publicly
- Share success stories (e.g., "First booking completed!")

---

### 7.5 Week 2-4: Expansion & Optimization

**Expand Invite List:**
- Open to all verified Brixton residents (1,900 units)
- Announce in building-wide email (PMO)
- Posters in all floors

**Optimize Based on Feedback:**
- [ ] Fix reported bugs
- [ ] Improve confusing UX flows
- [ ] Add requested features (if quick wins)
- [ ] Performance tuning

**Track Metrics:**
- Daily active users (DAU)
- Booking volume (target: 100/month)
- Owner retention (% who list 2+ times)
- Renter retention (% who book 2+ times)
- NPS (Net Promoter Score) survey

**Content Marketing:**
- Post weekly tips (e.g., "How to set recurring availability")
- Share user testimonials
- Celebrate milestones (50th booking, 100th user)

---

### 7.6 Month 2: Full Launch & Growth

**Full Launch Announcement (April 1, 2026):**
- [ ] Official press release
- [ ] Open to all Brixton residents (no invite required)
- [ ] End 0% platform fee promotion (start charging 10%)
- [ ] Announce roadmap (next features)

**Growth Initiatives:**
- Referral program (₱50 credit for referrer + referee)
- Host in-person event (meet & greet, demo booth)
- Partner with building events (sponsor parking slots)

**Expansion Prep:**
- Identify 5 target properties nearby (Q2 2026)
- Reach out to PMOs for partnership
- Prepare multi-property infrastructure

---

### 7.7 Success Criteria (6 Months)

**Adoption:**
- ✅ 50+ parking owners onboarded
- ✅ 200+ residents registered
- ✅ 500+ bookings completed (cumulative)

**Engagement:**
- ✅ 70%+ booking completion rate (vs cancellation)
- ✅ 3+ bookings per owner per month (average)
- ✅ 50%+ repeat renter rate

**Financial:**
- ✅ ₱50,000+ GMV (6 months cumulative)
- ✅ ₱5,000+ monthly platform revenue (Month 6)
- ✅ Break-even (422 bookings/month by Month 6)

**Operational:**
- ✅ < 5% booking cancellation rate
- ✅ Zero manual payment interventions
- ✅ PMO satisfaction 8/10+
- ✅ 99% payment success rate

**Product:**
- ✅ <0.1% critical error rate
- ✅ P95 API response time < 500ms
- ✅ Mobile conversion rate > 60%

---

### 7.8 Post-Launch Review

**After 1 Month:**
- Conduct user interviews (10 owners, 10 renters)
- Analyze drop-off points (booking funnel)
- Review error logs and fix remaining bugs
- Assess product-market fit
- Decide: Continue at Brixton vs expand immediately

**After 3 Months:**
- Evaluate financial viability (profitability)
- Plan expansion to 5 additional properties
- Hire part-time support staff (if needed)
- Fundraising or bootstrap decision

**After 6 Months:**
- Assess market position (competitors, traction)
- Plan for 10+ properties (B2B partnerships)
- Explore additional revenue streams
  - Premium listings (featured slots)
  - Monthly subscriptions (frequent renters)
  - Insurance products (damage protection)

---

## Appendices

### A. Launch Communication Templates

#### Email: Launch Announcement (Invited Users)

**Subject:** 🎉 ParkShare is LIVE! Say goodbye to Viber parking chaos

**Body:**
```
Hi [First Name],

Great news! ParkShare is now live at Brixton Place. 

No more endless Viber threads. No more "still available?" messages. 
Just search, book, and park in seconds.

🚗 Owners: List your slot in 2 minutes
🅿️ Renters: Find parking instantly
✅ Guards: Verify guests with QR codes

Get started now: https://bxp.parkshare.com

SPECIAL LAUNCH OFFER:
📢 0% platform fee for all bookings in March!
(Regular 10% fee starts April 1)

Questions? Reply to this email or text me at 09XX-XXX-XXXX.

- [Founder Name]
```

---

#### SMS: Magic Link Example

**Template:**
```
ParkShare Guard Login:
https://bxp.parkshare.com/guard/login/verify?token=abc123

Expires in 15 minutes.
```

---

### B. Support Escalation Matrix

| Issue Type | Response Time | Channel | Owner |
|------------|---------------|---------|-------|
| Critical bug (payment failure) | 15 minutes | Phone | Founder |
| High priority (booking conflict) | 1 hour | Email/Chat | Founder |
| Medium (UX confusion) | 4 hours | Email | Founder |
| Low (feature request) | 24 hours | Email | Founder |
| PMO issues | 2 hours | Phone | Founder |
| Guard issues | 30 minutes | Phone/Viber | Founder |

---

### C. Go/No-Go Decision Checklist

**Launch Readiness (Day -1):**

**Technical:**
- [ ] All P0 bugs fixed
- [ ] Production deployment successful
- [ ] Load testing passed
- [ ] Security audit completed
- [ ] Monitoring active
- [ ] Backups configured

**Partnerships:**
- [ ] PMO agreement signed
- [ ] Guards trained
- [ ] 20+ owners seeded

**Marketing:**
- [ ] Landing page live
- [ ] User guides published
- [ ] Announcement ready

**Go Decision:** All checkboxes must be ✅ to launch

**No-Go Triggers:**
- Any P0 bug unfixed
- Payment integration not working
- < 10 owners seeded
- PMO partnership not secured

---

## End of PRD

**Complete Features Documented:**
- ✅ Product Overview
- ✅ All 4 User Types (Owner, Renter, PMO, Guard)
- ✅ All Corrections Applied
- ✅ Section 3: Technical Architecture (summary)
- ✅ Section 4: Development Roadmap
- ✅ Section 5: Non-Functional Requirements
- ✅ Section 6: Risks & Mitigation
- ✅ Section 7: Launch Plan

**Key Decisions Locked:**
- Payment release: When rental time ends
- Friday payout: Weekly batch to GCash/Maya
- Disputes: Automatic resolution, no PMO intervention
- Motorcycles: Separate rates (₱15/hr default)
- Privacy: First + last initial in listings
- Guard: Magic link login, ultra-simple app
- Plate mismatch: Hard block, no override
- Max duration: 72 hours (3 days)
- All parking: Underground/covered
- Scope removed: PMO incidents, comms, ratings (MVP)

**Document Version:** 1.0  
**Last Updated:** December 30, 2024  
**Status:** Ready for Implementation
---

**End of Document**
