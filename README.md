# Fitness Influencer Coaching Platform — Database Design (ER Diagram)

A database schema designed for an online fitness coaching business where one or more trainers manage multiple clients, sell coaching plans, schedule sessions, run weekly check-ins, and track client progress over time.

---

## Project Overview

This is a database design task only. The goal was to model a real-world online coaching ecosystem that started as an influencer managing clients through Instagram DMs and Google Meet, and has now grown into a structured platform.

The design supports:

- Onboarding clients and assigning them to trainers
- Selling structured coaching plans with content (workouts, diet guides)
- Enrolling clients into plans with a defined start and end date
- Scheduling live sessions and consultations
- Collecting weekly client check-ins and storing trainer feedback
- Tracking body measurements and weight over time
- Managing payments and recurring subscriptions

No SQL queries, frontend, or backend were built. This submission covers **database design only**.

---

## File Structure

```
/
├── fitness_coaching_erd_part1.png    # People & programs diagram
├── fitness_coaching_erd_part2.png    # Sessions, check-ins, progress & payments
├── er_concepts_reference.html        # Interactive ER concepts explainer (open in browser)
└── README.md                         # This file
```

> The ERDs were designed and rendered using Mermaid.js. Export the diagrams as PNG from the browser for image submission, or link directly to the HTML files.

---

## How to View

1. Download the `.html` file(s) and open in any modern browser (Chrome, Firefox, Edge)
2. The diagrams render fully in-browser — no setup or install needed
3. Requires an internet connection on first load (Mermaid.js loads from CDN)

---

## Entities

The schema is split into two logical layers.

### Layer 1 — People & Programs

| Entity | Description |
|---|---|
| `USER` | Single identity table for all users. Role field distinguishes trainers from clients |
| `TRAINER_PROFILE` | Extended profile for trainer-role users — bio, specialisation, certifications |
| `CLIENT_PROFILE` | Extended profile for clients — fitness goal, health conditions, assigned trainer |
| `COACHING_PLAN` | A plan created by a trainer — type, duration, price, active status |
| `PLAN_CONTENT` | Individual content items inside a plan — workouts, diet notes, video links, by week and day |
| `ENROLLMENT` | The central record linking a client, a plan, and a trainer — start/end date and status |

### Layer 2 — Activity & Operations

| Entity | Description |
|---|---|
| `SESSION` | A scheduled live meeting between trainer and client — video call, live workout, consultation |
| `CHECK_IN` | Weekly submission by the client — weight update, sleep, adherence rating, notes, photos |
| `TRAINER_FEEDBACK` | Trainer's response to a check-in — written feedback and plan adjustments |
| `PROGRESS_LOG` | Body measurement records over time — weight, body fat %, chest, waist, hips, arms, thighs |
| `PAYMENT` | Individual payment transaction tied to an enrollment |
| `SUBSCRIPTION` | Recurring billing record — billing cycle, next billing date, renewal count |

---

## Relationships

| Relationship | Cardinality | Notes |
|---|---|---|
| USER → TRAINER_PROFILE | One to zero-or-one | Only trainer-role users have this profile |
| USER → CLIENT_PROFILE | One to zero-or-one | Only client-role users have this profile |
| TRAINER_PROFILE → CLIENT_PROFILE | One to zero-or-more | A trainer manages many clients |
| TRAINER_PROFILE → COACHING_PLAN | One to zero-or-more | A trainer creates many plans |
| COACHING_PLAN → PLAN_CONTENT | One to zero-or-more | A plan holds many content items |
| CLIENT_PROFILE → ENROLLMENT | One to zero-or-more | A client can enroll in multiple plans over time |
| COACHING_PLAN → ENROLLMENT | One to zero-or-more | The same plan can be purchased by many clients |
| ENROLLMENT → SESSION | One to zero-or-more | Sessions are scheduled under a specific enrollment |
| ENROLLMENT → CHECK_IN | One to zero-or-more | Check-ins are submitted against an enrollment |
| CHECK_IN → TRAINER_FEEDBACK | One to zero-or-one | Each check-in may receive one trainer response |
| ENROLLMENT → PROGRESS_LOG | One to zero-or-more | Measurement logs are tracked per enrollment |
| ENROLLMENT → PAYMENT | One to zero-or-more | An enrollment can have multiple payment records |
| ENROLLMENT → SUBSCRIPTION | One to zero-or-one | Recurring plans have one active subscription record |

---

## Key Design Decisions

### Single USER table with role-based profiles

One `USER` table holds identity data (name, email, password hash). `TRAINER_PROFILE` and `CLIENT_PROFILE` extend it as optional one-to-one records. This avoids duplicate columns, keeps auth logic in one place, and handles the edge case of a trainer who also wants to enroll as a client.

### ENROLLMENT is the central hub

`ENROLLMENT` ties everything together — client + plan + trainer + start date + end date + status. All operational records (sessions, check-ins, progress logs, payments, subscriptions) link to the enrollment rather than directly to the client. A client who buys two plans over time has two separate, independent enrollment histories.

### SESSION and CHECK_IN are separate entities

Sessions are trainer-initiated live events (video calls, workouts). Check-ins are client-initiated weekly reports. They happen at different times, are triggered by different people, and store different data. Merging them would create a confusing hybrid table with many null columns.

### TRAINER_FEEDBACK is its own table

Trainer responses to check-ins are stored separately from the check-in itself. This makes it easy to query all unanswered check-ins — simply look for `CHECK_IN` rows with no matching `TRAINER_FEEDBACK` record. It also cleanly separates client-submitted data from trainer-entered data.

### PLAN_CONTENT decouples content from the plan shell

Each content item stores `week_number` and `day_number`, so a trainer can build a full structured program — 12 weeks worth of workouts, diet guides, and video links — as individual rows, all linked back to a single `COACHING_PLAN`.

### SUBSCRIPTION and PAYMENT are separate

`SUBSCRIPTION` tracks the recurring billing logic (cycle frequency, next billing date, renewal count). `PAYMENT` records each individual transaction. One subscription generates many payment records over its lifetime. Keeping them separate makes it easy to audit payment history independently of subscription state.

---

## ER Concepts Reference

The included `er_concepts_reference.html` is an interactive explainer covering:

- What entities, attributes, and keys are
- The four attribute types — simple, composite, derived, multi-valued
- The three relationship types — one-to-many, many-to-many, one-to-one — with real examples
- How to read crow's foot notation (`||`, `o|`, `|{`, `o{`)

Open it in a browser as a companion reference alongside the main diagrams.

---

## Evaluation Coverage

| Criteria | How it is addressed |
|---|---|
| Business understanding | Online coaching ecosystem modelled correctly — not a gym. Trainer-client assignment, plan enrollment, sessions, check-ins, and progress tracking all present |
| Entity identification | All 12 entities present across both diagram layers |
| Relationships and cardinality | All 1:N and 1:1 relationships defined with correct crow's foot cardinality |
| Attribute quality | Attributes are realistic and separated by concern; no mixed data in one entity |
| Primary and foreign keys | Every entity has a PK; all FKs placed on the correct (many) side of each relationship |
| Clarity | Schema split into two diagrams by layer — people & programs, then activity & operations — keeping each readable |
| Thoughtfulness | ENROLLMENT as the hub, separate feedback table, subscription vs payment split, and role-based profiles all reflect real business logic |

---

## Tools Used

- **Eraser.IO** — `erDiagram` syntax for ER rendering
