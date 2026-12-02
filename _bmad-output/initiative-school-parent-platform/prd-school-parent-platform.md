---
title: "Sutradhar School Platform — Parent Experience PRD"
template: prd
label: "Initiative PRD"
version: 1.5.0
status: final
created: "2026-12-01"
updated: "2026-12-02"
sources:
  - "Product brief: conversation with Vikrant Sharma, 2026-12-01"
  - "Admin capability requirements (enrolment, structure, circulars, facilities, live-stream), 2026-12-01"
---

# Sutradhar School Platform — Parent Experience PRD

## Table of Contents

- [Problem and users](#problem-and-users)
- [OKRs](#okrs)
- [Scope and non-goals](#scope-and-non-goals)
- [Invariants](#invariants)
- [Shared nouns and seams](#shared-nouns-and-seams)
- [Journeys](#journeys)
- [Epic map](#epic-map)
- [Deferred decisions and risks](#deferred-decisions-and-risks)

---

## Problem and users

**Context.** No existing app. Parents of school-age children in India have no self-service channel for the information they need most — fee balances and due dates, attendance records, homework assignments, and school communications. Every query requires a call or visit to the teacher or school office. School staff handle routine information requests that a self-service app would eliminate.

**What this is.** A multi-tenant school platform, beginning with the parent-facing experience: a mobile-first responsive web app, installable as a PWA, that gives parents instant visibility into their child's school life and lets them act on it — pay fees, track attendance, see homework — without picking up the phone.

**Why now.** Schools are ready to digitise routine communication. Starting with the parent experience positions this as a parent-first product that schools adopt to serve their communities, not an administrative tool that happens to have a parent view.

**Users.**

| Role | Who they are | What they need from this initiative |
|------|-------------|-------------------------------------|
| **Parent** (primary) | Guardian of one or more students; may have children at different branches or schools; mobile-first; low tolerance for complexity | Self-service access to fees, attendance, homework, notices; fee payment; push alerts |
| **Admin** (school or branch scope) | One role, two scopes. School-scope: access to all branches under the school; manages branding, Razorpay config, module toggles, all parent–student links. Branch-scope: access to one branch only; manages that branch's parents, students, and staff. Same role, assigned scope at account setup. | Configure their scope's presence; manage parent–student links within scope; enable/disable modules (school-scope only). **Build the school's academic structure:** enrol students, register classes and sections, register subjects per class (each with a primary teacher at section level), assign a single class-teacher per class, register teachers and school-wide (non-teaching) faculty, create custom groups (class/teacher/mixed student+teacher) for targeted communication, post circulars to any audience (school/class/section/custom group) under a document-category type, manage document-category types, register school facilities with photos, and configure per-section live-stream camera links |
| **Teacher / staff** | School staff assigned to one or more class/sections within a branch; marks attendance, posts homework, sends notices. A teacher may be a class-teacher (one per class) and/or a subject's primary teacher at section level, and may belong to admin-created custom groups | In-app tools to mark attendance, post homework (with attachments), and publish class/section notices and circulars for their assigned class/sections and custom groups; all scoped to their branch and academic year |
| **Platform operator** (Sutradhar ops team) | The Sutradhar team itself. Provisions new school tenants, creates initial admin accounts, monitors tenant isolation, handles escalated support, and manages infrastructure and deployments. The only role that can legitimately cross tenant boundaries — every such access is logged (INV-7). In Phase 1 this is a manual ops process; a Sutradhar internal ops portal is a later-phase dependency. | Not a user-facing role; not a school's IT person or external developer. |

**Non-users.** Students are not actors in this initiative. The platform does not expose a student login for this phase.

---

## OKRs

> Measurement baselines are unknown at the time of writing; Passable bands are set relative to current state (zero), not absolute benchmarks. These are proposals for the product owner to sharpen.

### OKR-1 — Parents self-serve without calling the school

| KR | Measure | Today | Passable | Good | Excellent | How measured | Read when |
|----|---------|-------|----------|------|-----------|--------------|-----------|
| **KR-1a — Fee self-service rate** | % of fee payments initiated by parents in-app vs. by office | 0% | 40% | 65% | 85% | Payment gateway logs | 60 days post-launch per school |
| **KR-1b — Inbound call drop** | School-reported reduction in routine parent queries (fees, attendance, homework) | Baseline survey at onboarding | 20% drop | 40% drop | 60% drop | School admin self-report (quarterly check-in) | 90 days post-launch per school |

**Counter-metric:** App-triggered confusion calls (calls where the parent's stated reason references the app or data shown in it) must not rise above 5% of total inbound calls.

### OKR-2 — Parents adopt and return

| KR | Measure | Today | Passable | Good | Excellent | How measured | Read when |
|----|---------|-------|----------|------|-----------|--------------|-----------|
| **KR-2a — Week-1 retention** | % of activated parents who open the app again in week 1 | 0% | 50% | 65% | 80% | Privacy-safe session events (no PII in event payload) | Per school, 7 days after first login wave |
| **KR-2b — Monthly active parents** | % of linked parents with ≥1 session in a rolling 30-day window | 0% | 45% | 60% | 75% | Session events | 90 days post-launch per school |

**Counter-metric:** Uninstall / remove-from-home-screen rate within 7 days of install must stay below 15%.

### OKR-3 — Schools can go live without developer involvement

| KR | Measure | Today | Passable | Good | Excellent | How measured | Read when |
|----|---------|-------|----------|------|-----------|--------------|-----------|
| **KR-3a — Time to first live school** | Days from school onboarding start to first active parent session | N/A | ≤14 days | ≤7 days | ≤3 days | Onboarding log timestamps | Per school |
| **KR-3b — Zero-dev school setup** | % of schools that go live with no code changes or platform-team intervention | 0% | 80% | 95% | 100% | Support ticket log | Per school |

---

## Scope and non-goals

### In — MVP

#### Parent

- **Child/school context switcher:** a parent selects one active child at a time; all subsequent views are scoped to that child's school, branch, class, and academic year. The switcher UI is shown only when a parent has 2 or more confirmed child links — parents with a single child go directly into that child's context with no switcher visible.
- **Parent Home:** simplified dashboard — active child identity, one urgent fee card, today's attendance status, next homework item due. Navigation to all other sections.
- **Fees:** balance summary, fee breakdown by type, due dates, payment history, Razorpay-initiated payment, payment confirmation and receipt view.
- **Attendance:** today's status, monthly/term summary, attendance history.
- **Homework:** list by subject, due dates, submission status (as reported by school system).
- **School updates and notices:** receive and view notices and circulars pushed by school admin or teachers. A parent sees only circulars whose audience includes their active child — school-wide, their class, their section, or a custom group that child belongs to — and each is labelled with its document-category type.
- **Activities:** media-first feed of activity updates (dance class, piano, swimming, sports, etc.) posted by teachers or admins. A parent sees only activity posts scoped to their active child's class, section, or a custom group that child belongs to. Photos only in MVP; short video deferred to Phase 2.
- **Live-stream:** read-only access to the live-stream camera for the active child's section, where the admin has configured a link and the module is enabled. *(Phase 2 — pending OQ-12)*
- **Timetable:** read-only display of the class timetable for the active child.
- **Academic calendar:** read-only display of school/branch events and term dates.
- **PWA install:** the app is installable from a browser; push notifications via Web Push where supported.

#### Teacher / staff

- **Attendance marking:** mark day-level present/absent/late/excused for students in the teacher's assigned class/section; this is the source for the parent-facing attendance views.
- **Homework posting:** create homework items for a class/section with title, subject, due date, description, and file attachments (worksheets/images); these surface in the parent Homework and Home screens.
- **Notice and circular posting:** publish class- or section-scoped notices and circulars to linked parents, including the emergency/priority flag treatment and a document-category type; a teacher may target their assigned class/section or a custom group they belong to.
- **Activity posting:** post activity updates (title, description, one or more photos) to their assigned class/section or a custom group they belong to; these surface in the parent-facing Activities feed scoped to the active child. Photos only in MVP.
- **Scope enforcement:** a teacher can only read and write records for the class/section(s) they are assigned (as class-teacher or section-level subject primary teacher) and the custom groups they belong to, within their branch and academic year — same tenant isolation that governs every other actor.

#### Admin (school-scope / branch-scope)

- **School branding:** school name, logo, icon, theme color applied at runtime; platform defaults used when any element is unset. Branch-scope admins may set their own branch name and location label but cannot override school logo or theme.
- **Parent–student link management:** configure and confirm the admin-confirmed parent–student links that gate parent access.
- **Module toggles:** enable/disable modules for the school (school-scope only); navigation and feature screens follow this configuration.
- **Student enrolment:** enrol students into a class/section for the active academic year (direct entry or CSV upload, per OQ-2). Enrolment creates the `Student` records that parent–student links then attach to.
- **Class and section registration:** create the classes and sections that make up the branch's academic structure for the academic year.
- **Class-teacher assignment:** assign exactly one class-teacher per class (INV-9).
- **Subject registration:** register the subjects taught in a class; each subject has a dedicated primary teacher assigned at section level.
- **Teacher and faculty registration:** register teachers (assignable as class-teacher or a subject's section-level primary teacher) and register school-wide, non-teaching faculty (e.g. principal, counsellor, admin staff) who are not tied to a class.
- **Custom groups:** create named groups whose members are a set of students and/or teachers — at class level, teacher level, or any ad-hoc mix — to use as a circular audience.
- **Circulars:** compose and post circulars targeted at a chosen audience — school-wide, class-wide, section-wide, or a custom group — each filed under a document-category type. Circulars reach the linked parents (and teacher members) of the targeted audience through the same notice surface parents already use.
- **Document-category types:** create and manage the set of document-category types; every circular is filed under exactly one.
- **Activity posting:** post activity updates (title, description, photos) targeted at school-wide, class, section, or custom group audiences; these surface in the parent-facing Activities feed for linked parents of the targeted audience.
- **Live-stream camera links:** configure a live-stream camera link per section, surfaced read-only to the linked parents of that section. *(Phase 2 — pending OQ-12)*

#### Platform (cross-cutting)

- **Multi-tenancy:** hard tenant isolation enforced at the data layer; no cross-school or cross-branch data accessible.

### Later — not in this release

| Feature | What would bring it in |
|---------|------------------------|
| Transport / bus tracking | GPS integration and real-time feed agreed |
| Live-stream (per-section camera feed) | OQ-12 (stream format, access auth, consent policy) resolved; school has camera hardware installed |
| Parent–teacher messaging / chat | Moderation policy, storage and notification design agreed |
| Report cards | Grade/mark data model agreed with school admins |
| Detailed analytics dashboard (parent) | Phase 2 data model and privacy policy confirmed |
| Student login | Separate initiative with age-appropriate access design |
| Payment refunds / disputes | Razorpay refund flow and school policy agreed |

### Never

- This platform does not replace a school's academic management system (SIS/ERP). It is a communication and payment layer, not a system of record for grades, admissions, or HR.
- This platform does not expose any student's data to parents outside their confirmed parent–student link.

### Scope tension to watch

The MVP covers seven capability areas. That is ambitious for a first release. If timeline pressure mounts, the recommended first cut is: child switcher + Home + Fees + Attendance. Homework, notices, timetable, and calendar can follow in a fast follow-on release. The call is Vikrant's.

---

## Invariants

These rules hold across every epic. No epic may trade them off.

- **INV-1 — Tenant isolation:** Every data read and write is scoped to a resolved (school\_id, branch\_id, academic\_year\_id, student\_id) context. No query may return data for a school or branch other than the one resolved for the active session. *Pass or fail — no partial credit.*

- **INV-2 — Context flush on child switch:** When a parent switches their active child, all tenant-scoped state (cached data, in-flight requests, session context) is fully flushed before the new child's context is loaded. No data from the prior child may appear in the new child's view.

- **INV-3 — Parent–student link integrity:** A parent may only access a student's data if an explicit, administrator-confirmed parent–student link exists for that student in the platform. Self-claimed links must be confirmed by an Admin (school-scope or branch-scope) before granting access.

- **INV-4 — Module visibility follows configuration:** Navigation items and feature screens appear only when the corresponding module is enabled for the active school. A school's module configuration is authoritative; the app does not show disabled modules regardless of data availability.

- **INV-5 — No PII in analytics events:** Telemetry events must not include student name, parent name, fee amounts, attendance records, or any personally identifiable field. Events are school-scoped and time-bucketed only.

- **INV-6 — Branding is school-scoped:** At runtime, school branding (name, logo, icon, theme colors) is loaded from the active school's configuration. Platform defaults are substituted for any unset element. No school's branding is visible in another school's context. Branches may display their own name and location label; they may not override school logo or theme colors (OQ-4 resolved).

- **INV-7 — Audit trail:** All data access events (reads and writes) for tenant-scoped records must be logged with school\_id, branch\_id, actor role, timestamp, and action type. Retention: 1 year. School admins have read-only visibility into their own tenant's logs; platform operator has full access (OQ-5 resolved). Pass: logs are queryable and complete for the retention window. Fail: any gap in coverage or retention below 1 year.

- **INV-8 — Payment data not stored on platform:** Raw card, UPI, or bank credentials must not be stored by the platform. Payment is initiated via the Razorpay SDK; the platform stores only the transaction reference, status, and amount for display. *(Assumed; to be confirmed with payment implementation.)*

- **INV-9 — One class-teacher per class; one primary teacher per subject-section:** A class has at most one class-teacher assigned at a time, and each subject within a class has exactly one primary teacher resolved at the section level. The data model and assignment flows enforce this uniqueness; reassignment replaces the prior holder rather than adding a second.

- **INV-10 — Circular audience scoping:** A parent sees a circular only when the active child falls within its resolved audience — school-wide, the child's class, the child's section, or a custom group that includes the child. A teacher sees and may post to a circular audience only within their assigned class/section(s) or a custom group they belong to. No circular is ever visible to a parent or teacher outside its audience, and audience resolution is subject to tenant isolation (INV-1) and parent–student link integrity (INV-3).

---

## Shared nouns and seams

### Core nouns

| Noun | What it is | Major states | System of record |
|------|-----------|--------------|------------------|
| **School** | A tenant entity representing one educational institution | Active, Suspended | Platform |
| **Branch** | A sub-unit of a school at a physical location; inherits school branding by default | Active, Inactive | Platform |
| **Academic Year** | A named calendar period (e.g. "2025–26") scoped to a school | Active, Closed | Platform (authoritative); School SIS (source — see OQ-2) |
| **Class / Section** | A named teaching group within a branch and academic year; a class holds one or more sections and has at most one class-teacher (INV-9) | Active | School SIS / Platform |
| **Subject** | A subject taught within a class; each subject has one primary teacher resolved per section (INV-9) | Active, Inactive | Platform |
| **Student** | An individual enrolled in a class/section for an academic year | Enrolled, Transferred, Graduated | School SIS / Platform |
| **Staff / Faculty** | A school staff account: a teacher (assignable as class-teacher or a subject's section-level primary teacher) or a school-wide non-teaching faculty member not tied to a class | Active, Suspended | Platform |
| **Teaching Assignment** | The binding of a teacher to a role — class-teacher of a class, or primary teacher of a (subject, section) — within a branch and academic year | Active, Ended | Platform |
| **Custom Group** | A named, admin-created group whose members are a set of students and/or teachers (class-level, teacher-level, or ad-hoc mix), usable as a circular audience | Active, Archived | Platform |
| **Parent** | A platform user account linked to one or more students | Active, Suspended | Platform |
| **Parent–Student Link** | The confirmed relationship between a parent account and a student | Pending, Confirmed, Revoked | Platform |
| **Fee Record** | A named charge owed by a student for a period | Unpaid, Partially Paid, Paid, Overdue, Waived | School SIS / Platform |
| **Payment** | A transaction initiated by a parent via Razorpay against a fee record | Initiated, Pending, Success, Failed, Refunded | Razorpay + Platform (reference copy) |
| **Attendance Record** | A day-level present/absent/late record for a student | Present, Absent, Late, Excused | School SIS / Platform |
| **Homework Item** | An assignment posted for a class/section with a due date | Active, Past Due | School SIS / Platform |
| **Notice** | A school- or branch-scoped communication pushed to linked parents | Published, Archived | Platform |
| **Circular** | An admin- or teacher-posted communication targeted at a resolved audience (school / class / section / custom group), filed under one document-category type; shares the parent notice surface | Draft, Published, Archived | Platform |
| **Document Category** | An admin-managed type under which every circular is filed (e.g. Fee Circular, Event, Policy) | Active, Archived | Platform |
| **Activity Post** | An admin- or teacher-posted media update (title, description, photos) targeting a class, section, or custom group audience; surfaced in the parent Activities feed for linked parents whose active child falls within the audience | Published, Archived | Platform |
| **Live-stream Link** | A camera stream URL configured per section, shown read-only to that section's linked parents *(Phase 2)* | Configured, Unconfigured, Disabled | Platform |
| **School Branding** | The visual identity config for a school (name, logo, icon, colors) | Configured, Partial (defaults apply), Unconfigured | Platform |

**Diagram 1 — Tenant hierarchy** (the structural spine every epic resolves against)

```mermaid
erDiagram
    School ||--o{ Branch : "has"
    Branch ||--o{ AcademicYear : "runs"
    AcademicYear ||--o{ ClassSection : "contains"
    ClassSection ||--o{ Student : "enrolls"
    Student ||--o{ ParentStudentLink : "linked via"
    ParentStudentLink }o--|| Parent : "grants access to"
```

**Diagram 2 — Content and communication flows** (how data moves from staff to parent views)

```mermaid
erDiagram
    Student ||--o{ FeeRecord : "owes"
    FeeRecord ||--o{ Payment : "settled by"
    Student ||--o{ AttendanceRecord : "has"
    ClassSection ||--o{ HomeworkItem : "receives"
    School ||--o{ Notice : "publishes"
    Branch ||--o{ Notice : "publishes"
    ClassSection ||--o{ Notice : "publishes"
    ClassSection ||--o{ ActivityPost : "scoped to"
    CustomGroup ||--o{ ActivityPost : "scoped to"
    CustomGroup ||--o{ Circular : "targeted by"
    ClassSection ||--o{ Circular : "targeted by"
```

### External seams

| System | What crosses | Owner |
|--------|-------------|-------|
| **School SIS / ERP** | Fee records, class/section enrolment, academic year data — read by this platform. Attendance and homework may originate here (CSV upload) **or** be entered directly in-platform by teachers (E09), in which case the platform is the system of record | Each school (integration method: OQ-2) |
| **Razorpay** | Payment initiation (SDK), transaction status webhooks, receipt data | Platform + each school's Razorpay account (or platform aggregated — OQ-3) |
| **Push notification service** | Web Push for notices and fee alerts to parent devices | Platform (provider TBD) |
| **School admin portal** | Branding config, module toggles, parent–student link management, student enrolment, class/section/subject registration, teacher and faculty registration, teaching assignments (class-teacher, subject-section primary), custom groups, circulars and document categories, activity posts, and per-section live-stream links (Phase 2) | Platform (admin portal is a dependency, not in this initiative's scope — but the entities it manages are platform-owned and defined here) |
| **Live-stream camera source** | A per-section camera stream (RTSP/HLS/vendor URL) whose link the admin configures; the platform stores and surfaces the link but does not host or transcode the video | Each school / its camera vendor |

---

## Journeys

### UJ-1 — First-time parent onboarding

**Jyoti** downloads or opens the app after receiving a link from the school. She enters her mobile number, verifies via OTP, and sees her child's name already linked by the school admin. She lands on Parent Home showing her child's school, branch, and class. She sees a fee alert and taps through to pay. *(E01 — Auth & onboarding, E02 — Child switcher & context, E03 — Parent Home, E04 — Fees)*

### UJ-2 — Multi-child parent daily check

**Rajan** has two children at different branches of the same school. He opens the app each morning, checks his elder child's attendance and homework, then taps the child switcher to check the younger child. He sees different fee balances and timetables for each. *(E02 — Child switcher & context, E03 — Parent Home, E05 — Attendance, E06 — Homework)*

### UJ-3 — Fee payment

**Priya** receives a push notification that her child's term fee is overdue. She opens the app, sees the fee breakdown, and initiates payment via UPI through Razorpay. She receives a payment confirmation in-app and a receipt. *(E04 — Fees & payments)*

### UJ-4 — Homework and timetable check

**Amit** helps his child with homework each evening. He opens the app to see what is due tomorrow, checks the subject, and also glances at tomorrow's timetable. *(E06 — Homework, E07 — Timetable & calendar)*

### UJ-5 — School notice received

**Sunita** receives a push notification about a school holiday. She opens the notification, reads the notice, and checks the academic calendar to see the updated date. *(E08 — Notices & updates, E07 — Timetable & calendar)*

### UJ-5b — Parent reads a targeted circular

**Sunita** gets a push alert for a circular filed under "Event". Because the circular was posted to a custom group her child belongs to (the school choir), it appears in her notices list with the "Event" category label; another parent whose child is not in the choir never sees it. She also taps into Facilities to see photos of the auditorium where the event will be held. *(E08 — Notices & updates, E10 — Facilities & live-stream)*

### UJ-5c — Parent watches the section live-stream *(Phase 2)*

**Rajan** opens his younger child's section and taps the live-stream tile the admin configured for that section, watching the classroom feed for a few minutes. The tile is absent for his elder child's section, where no camera link is set. *(E10 — Facilities & live-stream, Phase 2)*

### UJ-6 — Teacher marks morning attendance

**Meena** teaches Class 4-B at the Andheri branch. At the start of the school day she opens the app, verifies via OTP, and sees only her assigned class/section for the current academic year. She opens today's attendance roster, marks each student present, absent, late, or excused, and submits. The records save against the branch and academic year, are audit-logged, and immediately become the source for the attendance views Rajan and other parents of 4-B students see on their Home and Attendance screens. *(E09 — Teacher posting, E05 — Attendance)*

### UJ-7 — Teacher posts homework

**Meena** finishes her Class 4-B maths lesson and opens the app to assign homework. Scoped to her assigned class/section, she creates a homework item — title, subject, due date, and description — and attaches the worksheet image. She publishes it. The item is audit-logged and immediately appears, grouped by subject with its due date, on the Homework and Home screens of 4-B parents like Amit, who sees it that evening when helping his child. *(E09 — Teacher posting, E06 — Homework)*

### UJ-8 — Teacher posts a notice

**Meena** needs to tell her Class 4-B parents that tomorrow's class picnic requires a packed lunch. Scoped to her assigned class/section, she composes a notice with a title and message, leaves the emergency flag off for this routine update, and publishes it. The notice is audit-logged and pushed to the linked parents of 4-B students, who receive a Web Push alert and can read it in-app with read/unread state — the same notice surface used for school- and branch-wide notices. *(E09 — Teacher posting, E08 — Notices & updates)*

### UJ-9 — Admin builds the academic structure

**Deepak**, the school-scope admin at the start of the academic year, registers the branch's classes and their sections, then registers the subjects for each class. For each class he assigns a single class-teacher, and for each (subject, section) he assigns a primary teacher from the teachers he has registered. He also registers two school-wide faculty — the principal and a counsellor — who are not tied to any class. He enrols students into their sections by CSV upload. Every entity is created against the branch and academic year and audit-logged. This structure is what parent–student links, attendance, homework, and circular audiences all resolve against. *(E11 — Admin structure & enrolment)*

### UJ-10 — Admin posts a circular to a custom group

**Deepak** creates a custom group — "School Choir" — adding a set of students across several sections plus the two teachers who run it. He composes a circular announcing a rehearsal, files it under the "Event" document-category type he created earlier, targets the School Choir group, and publishes. The platform resolves the audience and pushes the circular only to the linked parents of those students and to the teacher members; it is audit-logged. Parents outside the group never see it (INV-10). *(E11 — Admin structure & enrolment, E08 — Notices & updates)*

### UJ-11a — Teacher posts an activity update

**Meena** finishes the afternoon dance class for her Class 4-B students and takes a few photos. She opens the app, creates an activity post — title "Dance Practice", a short description, and three photos — targeted at her assigned Class 4-B section. She publishes. The post appears in the Activities feed of all Class 4-B parents including Rajan, scoped to his active child. Parents of other sections never see it. *(E09 — Teacher posting, E10 — Activities)*

### UJ-11b — Admin posts an activity update

**Deepak** photographs the school's annual swimming competition and opens the app. He creates an activity post — title "Swimming Competition 2026", a short description, and uploads five photos. He targets it at the "Sports" custom group he created earlier (students across several sections who participate in the swimming programme). He publishes. The platform resolves the audience and the activity appears in the Activities feed of linked parents whose active child is in the Sports group — other parents never see it. *(E10 — Activities, E11 — Admin structure & enrolment)*

**Diagram 3 — Parent journey flow** (how a parent navigates the app)

```mermaid
flowchart LR
    A[Parent opens app] --> B{First time?}
    B -- Yes --> C[Auth & OTP\nE01]
    B -- No --> D[Child context\nE02]
    C --> D
    D --> E[Parent Home\nE03]
    E --> F[Fees & payment\nE04]
    E --> G[Attendance\nE05]
    E --> H[Homework\nE06]
    E --> I[Timetable & Calendar\nE07]
    E --> J[Notices & circulars\nE08]
    E --> K[Activities\nE10]
```

**Diagram 4 — Staff and admin data flow** (how content reaches parent views)

```mermaid
flowchart LR
    AD[Admin\nE11] -->|builds structure| S[Classes · Sections\nStudents · Teachers]
    AD -->|posts| AC[Activities\nCirculars]
    T[Teacher\nE09] -->|marks| AT[Attendance]
    T -->|posts| HW[Homework]
    T -->|posts| NC[Notices\nActivities]
    S -. scopes .-> AT
    S -. scopes .-> HW
    S -. scopes .-> NC
    S -. scopes .-> AC
    AT -. parent sees .-> PA[Attendance\nscreen]
    HW -. parent sees .-> PH[Homework\nscreen]
    NC -. parent sees .-> PN[Notices\nscreen]
    AC -. parent sees .-> PAC[Activities\nfeed]
```

---

## Epic map

### E01 — Auth and onboarding

Mobile number + OTP authentication. First-time parent login, link validation (admin-confirmed parent–student link must already exist), device registration for push. Account management (number change, logout). Moves **KR-3a** (time to first live school). Needs: parent–student link confirmed by school admin before first login.

`Saved for this epic:` Link created by school admin, not by parent self-registration (admin flow is a dependency). Offline/no-network state on the login screen. Resend OTP with rate-limiting.

---

### E02 — Child switcher and context

Active child selection; display of school name, branch, class/section, academic year on all subsequent screens. Multi-child, multi-school, multi-branch support. Switcher UI shown only when parent has 2+ confirmed child links — single-child parents go directly into context with no switcher visible. Context flush on switch (INV-2). School branding applied at context load (INV-6). Module visibility enforced (INV-4). Moves **KR-2a**, **KR-2b**. Needs: E01 (auth).

`Saved for this epic:` Switcher UI: drawer or bottom sheet on mobile. Context header visible on Home and all section screens. Academic year switcher (view prior years — later phase or low priority in MVP). Branding fallback: show platform defaults when school has not configured logo or colors.

---

### E03 — Parent Home

Simplified home screen: active child identity block (name, school, branch, class), one urgent fee card (overdue or due-soon; hidden when nothing is due), today's attendance status, next homework item, navigation to all sections. Empty, loading, error, and offline states. Moves **KR-2a**, **KR-2b**, **KR-1b**. Needs: E02 (context).

`Saved for this epic:` Home does not show timetable, transport, messages, or report cards — those are section-only. Fee card shows amount and due date only; tap goes to Fees. Attendance card shows today only; tap goes to Attendance. Homework card shows next due item only; tap goes to Homework.

---

### E04 — Fees and payments

A parent can see their child's fee balance, breakdown, and history, and complete a Razorpay payment in-app, ending on a confirmed receipt. Push alerts for overdue and due-soon fees. Outcome: a parent pays a fee without calling the school. Moves **KR-1a**, **KR-1b**. Needs: E02 (context), Razorpay integration (OQ-3), school SIS fee data feed (OQ-2).

`Saved for this epic:` Payment status states (pending/success/failed) and receipt detail. Partial payments (OQ-6). Receipt download/share. Refund flow: later phase. No raw payment credentials stored on platform (INV-8). Empty and error states: defined in epic per screen.

---

### E05 — Attendance

Today's status, monthly summary (calendar view with present/absent/late), term summary (percentage and counts), attendance history. Empty state when no records yet. Moves **KR-1b**, **KR-2b**. Needs: E02 (context), attendance data from CSV upload (OQ-2) or teacher in-app marking (E09).

`Saved for this epic:` Excused absences: display as a separate status if the source supports it. No parent can edit or dispute attendance through this app in MVP — that remains a school-side action.

---

### E06 — Homework

Homework list grouped by subject, due dates, submission status (as reported by school). Overdue items surfaced. Next-item surface on Home (E03). Moves **KR-1b**, **KR-2b**. Needs: E02 (context), homework data from CSV upload (OQ-2) or teacher in-app posting (E09).

`Saved for this epic:` Homework detail view (description, attachments): depends on SIS data richness — open question (OQ-7). Parent cannot submit homework through this app in MVP.

---

### E07 — Timetable and academic calendar

Read-only timetable (class-level, per academic year). Academic calendar (school/branch events, term dates, holidays). Offline caching of static data desirable. Moves **KR-2b**. Needs: E02 (context), school SIS timetable and calendar feed.

`Saved for this epic:` Timetable changes (substitutions, cancellations): later phase. iCal export of academic calendar: nice to have.

---

### E08 — Notices, circulars and updates

A parent receives push alerts and can read school, branch, class, section, and custom-group communications in-app, with read/unread state. Notices and circulars share one surface; circulars additionally carry a document-category label and a resolved audience, and a parent sees only those whose audience includes the active child (INV-10). Outcome: parents learn about school events, closures, and targeted announcements without a phone call. Moves **KR-1b**, **KR-2a**, **KR-2b**. Needs: E02 (context), push notification service, notices/circulars posted by admin (E11) or teacher (E09), audience resolution over classes/sections/custom groups (E11).

`Saved for this epic:` Category-based filtering in the parent list (display the category label in MVP; filter UI may follow). Attachments and size limits. Emergency alert UX treatment (OQ-8). Audience resolution reads the structure E11 owns — this epic consumes it, it does not define groups.

---

### E09 — Teacher posting

Teacher-facing tools to produce the attendance, homework, notice, and activity data that the parent experience consumes, for schools without a usable SIS feed. Teacher auth (mobile + OTP, same mechanism as E01), assignment to class/section(s) within a branch and academic year, and scope-enforced read/write (a teacher touches only their assigned class/sections — INV-1). Mark day-level attendance (present/absent/late/excused); post homework items (title, subject, due date, description, file attachments per OQ-7); publish class/section notices including the emergency flag (OQ-8); post activity updates (title, description, photos) targeted at their assigned class/section or a custom group they belong to. All writes audit-logged (INV-7). Moves **KR-1b**, **KR-2b**. Needs: E01 mechanism (auth), teacher–class assignment (E11), file storage for attachments and activity photos.

`Saved for this epic:` Bulk/roster attendance marking UX. Draft vs. published state for homework, notices, and activities. Edit/retract window after posting. Short video for activities: Phase 2. Teacher accounts and class/section assignments are created in E11, not here.

---

### E10 — Activities *(MVP)* and live-stream *(Phase 2)*

**Activities (MVP):** Parent-facing media-first feed of activity updates posted by teachers or admins (dance class, piano, swimming, sports, etc.). A parent sees only activity posts scoped to their active child's class, section, or a custom group that child belongs to (INV-1, INV-3, INV-10). Each post shows title, description, and photos. Outcome: parents see their child's school life beyond academics without a phone call or WhatsApp group. Moves **KR-2b**. Needs: E02 (context), activity posts from E09 (teachers) and E11 (admins), media/file storage for photos.

**Live-stream (Phase 2):** Per-section camera feed tile, shown only where the admin has configured a link and the module is enabled (INV-4), scoped to the active child's section. Deferred until OQ-12 (stream format, access auth, consent policy) is resolved and the pilot school has camera hardware installed. Live-stream is display-only — the platform stores the link and does not host or transcode video.

`Saved for this epic:` Photo size limits and supported formats. Short video for activity posts: Phase 2. Live-stream auth/token model and stream-format support (OQ-12). Recording or playback history: later phase.

---

### E11 — Admin structure and enrolment

Admin-facing tools to build and maintain the school's academic structure that every other epic resolves against: register classes and sections; register subjects per class; register teachers and school-wide (non-teaching) faculty; assign one class-teacher per class and one primary teacher per (subject, section) — enforcing INV-9; enrol students (direct entry or CSV per OQ-2); create custom groups (student and/or teacher members) for use as circular and activity audiences; manage document-category types; compose and post circulars targeted at school/class/section/custom-group audiences under a category (audience resolution per INV-10); post activity updates (title, description, photos) to any audience; and configure per-section live-stream links (Phase 2). All writes are tenant-scoped (INV-1) and audit-logged (INV-7). Moves **KR-3a**, **KR-3b** (schools go live without developer involvement). Needs: E01 mechanism (admin auth), tenant context, file/media storage for activity photos and circular attachments.

`Saved for this epic:` Bulk enrolment and bulk teacher import UX. Reassignment/transfer flows (student section change, class-teacher handover). Edit/archive of custom groups and categories. The admin portal surface itself remains a dependency per the External seams note — this epic defines the platform-owned entities and the rules (INV-9, INV-10) that govern them regardless of which admin UI creates them.

---

**Start with:** **E01 (Auth)** then **E02 (Child switcher and context)** — every other parent epic depends on them. The two together are the foundation the rest builds on and can be validated with a small pilot school before the full surface is live.

**Structure dependency:** E11 (Admin structure and enrolment) defines the classes, sections, subjects, teacher assignments, students, custom groups, and document categories that E05, E06, E08, E09, and E10 all resolve against. The parent–student links E01/E02 depend on attach to students E11 enrols, and the teacher assignments E09 enforces are created in E11. Sequence E11 early — alongside E01/E02 — at any school where Sutradhar is the system of record (no SIS feed); where a SIS or CSV already supplies this structure, E11's enrolment and class/subject registration may be thinner, but custom groups, document categories, facilities, and live-stream links remain platform-owned and are needed before E08/E10 can show them.

**Teacher dependency:** E09 (Teacher posting) is the upstream source for E05 (Attendance) and E06 (Homework) at any pilot school that lacks a usable SIS feed and will not use CSV upload. For such a school, sequence E09 alongside E05/E06 rather than after them, so parent-facing data exists to display.

**Least certain:** E04 (Fees and payments) — Razorpay account model (OQ-3) and SIS fee data integration (OQ-2) are the highest-risk unknowns. Begin integration discovery in parallel with E01/E02.

---

## Deferred decisions and risks

### Open questions

| ID | Question | Options | Owner | Needed by |
|----|---------|---------|-------|-----------|
| **OQ-1 — App store distribution** ✅ | **Resolved:** PWA-first for Phase 1 — schools share a direct link, parents install to home screen via browser prompt. Capacitor (Android + iOS) as the upgrade path once the product is validated and store investment is justified. TWA as an optional Android stepping stone if Play Store listing is needed before full Capacitor build. | — | Vikrant | Resolved 2026-12-01 |
| **OQ-2 — SIS / ERP integration method** ✅ | **Resolved:** CSV upload as the Phase 1 integration method. Platform also provides direct data entry for schools with no existing system (pilot school has manual records — Sutradhar becomes the system of record). REST API / SIS adapter support deferred to Phase 2 when schools with existing ERPs onboard. | — | Vikrant + lead architect | Resolved 2026-12-01 |
| **OQ-3 — Razorpay account model** ✅ | **Resolved:** Per-school Razorpay accounts. Each school creates and owns its own Razorpay account; Sutradhar initiates payments using the school's credentials and never handles settlement. Platform onboarding flow guides school admin through Razorpay setup. Aggregation deferred — requires RBI Payment Aggregator licence (regulated activity). | — | Vikrant + legal/finance | Resolved 2026-12-01 |
| **OQ-4 — Branch branding override** ✅ | **Resolved:** Branches may set their own name and location label (e.g. "Andheri Branch") but cannot override school logo or theme colors. School-level branding is authoritative for all visual identity elements. | — | Vikrant | Resolved 2026-12-01 |
| **OQ-5 — Audit log retention and visibility** ✅ | **Resolved:** Audit logs retained for 1 year. School admins have read-only visibility into their own tenant's access history. Platform operator retains full access. | — | Vikrant + legal | Resolved 2026-12-01 |
| **OQ-6 — Partial fee payments** ✅ | **Resolved:** In-app payments are full payment only. Schools can upload offline payment records (cash, bank transfer, cheque) against a fee item — these appear in the parent's payment history with a "paid offline" indicator. Parent sees a complete payment picture regardless of payment method. | — | Vikrant | Resolved 2026-12-01 |
| **OQ-7 — Homework detail richness** ✅ | **Resolved:** Homework items carry title, due date, subject, description, and file attachments. Teachers upload worksheets or images directly into Sutradhar. File storage required — size limits and supported formats to be defined in E06. | — | Platform + school pilot | Resolved 2026-12-01 |
| **OQ-8 — Emergency notice UX** ✅ | **Resolved:** Emergency notices get a priority flag and distinct visual treatment in-app (urgent badge, differentiated styling in notice list). Critical alerts also trigger an SMS to the parent's registered mobile number as a guaranteed delivery channel. SMS provider to be selected during E08. | — | Vikrant | Resolved 2026-12-01 |
| **OQ-9 — Academic year switcher** ✅ | **Resolved:** Current academic year only in MVP. Prior year data not surfaced to parents. Data model must support multi-year records to enable this in a later phase without migration. | — | Vikrant | Resolved 2026-12-01 |
| **OQ-10 — WCAG conformance target** ✅ | **Resolved:** WCAG 2.1 AA confirmed across all screens. Removes assumed status — this is a confirmed requirement. | — | Vikrant | Resolved 2026-12-01 |
| **OQ-11 — Circular authoring scope split** | Admin and teacher can both post circulars. Open: can a teacher create ad-hoc custom groups, or only post to admin-created groups and their own class/section? Does a circular support file attachments in MVP, and under what size/format limits? | (a) teachers post to existing audiences only; (b) teachers may create groups; attachments defined per E08 | Vikrant + lead architect | Before E08/E11 build |
| **OQ-12 — Live-stream privacy, auth, and format** | Per-section camera links raise consent and access questions: which stream formats (HLS/RTSP/vendor-embed) must the player support, how is access authorised so only that section's linked parents can view, is the link time-limited/tokenised, and is per-school/parent consent required to surface a classroom feed? | Resolve stream-format support, access-token model, and consent policy | Vikrant + legal + school pilot | Before E10 build |
| **OQ-13 — App icon and PWA identity model** | The child switcher spans schools (a parent may have children at different schools). Delivering per-school branding on the homescreen conflicts with maintaining a single unified PWA. Options: **(a) Common platform icon** — one PWA, one Sutradhar icon and name; school branding lives inside the app only. Simplest; unified switcher intact. Schools may resist. **(b) Per-school subdomain + dynamic manifest** — `school-slug.sutradhar.app` serves a school-branded manifest; school gets their icon and name on homescreen. Requires subdomain routing and wildcard SSL. Each subdomain is a separate PWA install — multi-school parent loses the unified switcher. **(c) Path-based routing** — `sutradhar.app/s/st-marys/`; single origin, single SSL cert, unified switcher intact. PWA manifest is still origin-scoped — homescreen icon remains platform-level. Cleaner URLs but no homescreen branding win. **(d) Dynamic manifest (same origin)** — serve `/manifest.json` dynamically based on the school context set during onboarding via invite link. School name and icon reflected on homescreen at install time. Unified switcher intact. Manifest is read once at install and cached aggressively — does not update if the parent later adds a second school's child. **(e) White-label Capacitor build per school** — separate native build per school with their own icon, store listing, and app ID. Full school branding; works for store distribution. Breaks unified switcher entirely; build and maintenance multiply per school. Phase 2+ only. **(f) Themed splash + onboarding screen** — one app, one icon, but first screen after install shows school logo, name, and colors prominently. Zero infrastructure complexity; works today. Homescreen icon stays generic. Recommended for Phase 1: **(a)** or **(d) + (f)** combined (dynamic manifest at install + branded splash); design for **(b)** or **(e)** architecturally as a Phase 2 capability when schools request store presence. | Vikrant | Before launch strategy and onboarding flow are finalised (E01) |

### Risks

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| **SIS integration complexity** — each school has a different ERP/SIS; integration may require custom adapters per vendor | High | High | Pilot with one school that has a well-documented API; design a generic adapter interface early |
| **PWA distribution gap** — parents don't find the app without an App Store listing (OQ-1 unresolved) | High | High | Resolve OQ-1 before launch strategy is finalised; TWA wrapper is low effort for Android |
| **Push notification reliability on iOS** — Web Push on iOS (Safari) has historically been less reliable than Android/Chrome | Medium | Medium | Test on iOS Safari early; fall back to in-app notification badge for critical alerts |
| **Razorpay account model delays launch** (OQ-3) | Medium | High | Start Razorpay commercial discussion in parallel with E01/E02 |
| **School data quality** — attendance and fee data may be incomplete, stale, or incorrectly formatted from the SIS | High | Medium | Require well-defined empty and error states in every data-dependent screen (each epic's responsibility); communicate data freshness timestamp to parent |
| **Parent adoption without App Store** — URL-only distribution reduces discoverability, especially for less tech-savvy parents | Medium | High | School admin sends invite link; onboarding flow must work in one tap from that link |
| **Live-stream privacy and consent** — surfacing classroom camera feeds to parents raises child-privacy, consent, and misuse risks, and camera-vendor stream formats/auth vary widely (OQ-12) | Medium | High | Treat live-stream as opt-in per school with a consent policy; strict section-scoped access (INV-1, INV-3); store only the link, never host video; resolve OQ-12 before E10 build |
| **Circular audience mis-resolution** — a circular leaking to parents outside its intended class/section/custom group would breach INV-10 and expose which students belong to a group | Low | High | Resolve audience server-side against the tenant tuple; test custom-group membership edge cases; audit-log every circular's resolved audience |
