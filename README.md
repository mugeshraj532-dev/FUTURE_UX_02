# FUTURE_UX_02 — PhysioCare: Physiotherapy Appointment Booking App

> **Book recovery, without the waiting room.**

A mobile app UI design for booking physiotherapy appointments, created as **Task 2** of my
UI/UX Design Internship at **Future Interns** (December 2026).


**Figma file:** https://www.figma.com/design/uf5ohNanCZNi4jXWkuPTcO
**Interactive prototype:** open [`index.html`](index.html) in any browser — it is a fully clickable,
self-contained prototype of the complete booking flow (no internet or build step needed).

---

## Overview

PhysioCare lets a patient book a physiotherapy session in **under two minutes**. Instead of asking
users to pick a medical specialisation they may not understand, the app starts from what they
actually feel — *"my back hurts"* — and guides them through four clear steps: **concern →
therapist → date & time → details**, ending in a confirmation screen that tells them exactly
where to go and how to prepare.

I designed this as a high-fidelity mobile UI (390 × 844 px frames) and also built it as a working
HTML prototype so the full flow can be tapped through end to end, not just looked at.

## The problem

Booking physiotherapy today usually means phone calls during clinic hours, unclear pricing,
and no idea whether the therapist is any good. For someone already in pain — or an older patient
recovering from surgery — that friction often means delaying treatment. I wanted to design a
booking experience that is:

- **Fast** — a confirmed session in under 2 minutes, in 4 steps.
- **Reassuring** — verified therapists, real ratings, honest prices shown up front.
- **Accessible** — large tap targets and high contrast for users in pain or older users.
- **Forgiving** — easy reschedule/cancel, so plans can change without a phone call.

## Target users

- **Working professionals (25–45)** with back, neck and posture problems from desk work, who want
  evening slots and quick booking between meetings.
- **Sports and fitness enthusiasts** recovering from sprains or ligament injuries, who care about
  the therapist's sports-rehab experience.
- **Post-surgery and older patients** (or their family members booking for them), who need large
  text, simple language, home-visit options and clear preparation guidance.

## User flow

```
Splash → Onboarding (3 slides) → Login (mobile + OTP) → Home
  → 1. Choose concern → 2. Choose therapist (list / profile)
  → 3. Select date & time → 4. Booking details → Confirmation
  → My Appointments (reschedule / cancel / rate past sessions)
```

A progress indicator on every booking step shows users exactly where they are, and the bottom
navigation (Home · Book · Appointments · Profile) keeps the main sections one tap away.

## Screens

| # | Screen | What it does |
|---|--------|--------------|
| 1 | **Splash / Welcome** | Logo, tagline, trust stats (rating, verified therapists, sessions booked), Get Started |
| 2 | **Onboarding** | 3 slides — *Expert therapists near you*, *Book in minutes*, *Track your recovery* — with Skip / Next and progress dots |
| 3 | **Login / Sign up** | Mobile number + OTP (no passwords to remember), Google/Apple options, guest mode |
| 4 | **Home** | Greeting, search, upcoming appointment card, concern categories, top-rated therapists near you |
| 5 | **Choose concern / service** | Symptom-first list with duration and starting price, e.g. *Back pain assessment — 45 min — ₹699* |
| 6 | **Therapist list** | Photo/avatar, specialisation, rating, experience, languages, distance, fee, filters (female / home visits / available today) |
| 6b | **Therapist profile** | About, speciality tags, clinic details, patient reviews, Book button |
| 7 | **Select date & time** | 7-day horizontal date picker; Morning / Afternoon / Evening slots with booked slots greyed out |
| 8 | **Booking details** | Patient name, mobile, concern note, clinic vs home visit, transparent price summary |
| 9 | **Confirmation** | Success state, full booking summary, Add to Calendar, Get Directions, preparation tips |
| 10 | **My appointments** | Upcoming / Past tabs, reschedule, cancel, book again, rate completed sessions |

### Screenshots


All 10 app screens are available in the Figma file linked above, and the interactive HTML prototype is included in this repository as `index.html`.

## Design system

| Element | Choice |
|---------|--------|
| Background | Very light blue-grey `#F6F9FB` |
| Primary | Teal `#0E7C7B` (buttons, selected states, progress) |
| Accent | Soft coral `#FF8A65` (badges, highlights — used sparingly) |
| Text | Dark slate `#1F2A33`, secondary grey `#6B7A86` |
| Typography | Inter / Poppins throughout |
| Cards | White, 20 px corner radius, soft shadows |
| Tap targets | Minimum 48 px, primary buttons 56 px |
| Frame | 390 × 844 px mobile |
| Components | Primary/ghost buttons, therapist card, concern card, time slot, date cell, input field, badge, bottom navigation, progress indicator |

The palette was chosen to feel **clinical but calm**: teal suggests health and trust without the
coldness of hospital blue, while the coral accent adds warmth and draws the eye to prices,
ratings and the final confirm action.

## Key UX decisions & rationale

1. **Concern-first browsing.** Patients think in symptoms ("neck pain"), not specialisations
   ("orthopaedic physiotherapy"). The flow starts with the concern, so users never need medical
   vocabulary to get started.
2. **Four steps with a progress indicator.** Booking is split into Concern → Therapist →
   Date & time → Details, with the current step always visible. Users in pain have low patience;
   knowing "I'm on step 3 of 4" reduces drop-off.
3. **Trust signals on every therapist card.** Verified badge, star rating with review count,
   years of experience, languages spoken and distance are visible *before* tapping — the decision
   can be made from the list, and the profile page (about, reviews, clinic) is there for those
   who want more reassurance.
4. **Prices before commitment.** Every concern and therapist shows its fee, and the details screen
   breaks the total down (session fee, home-visit travel fee, free booking). No surprise charges
   at the clinic.
5. **Large touch targets & high contrast.** Minimum 48 px targets, 56 px primary buttons and
   dark-slate text on white — designed for older users and people using the phone one-handed or
   while uncomfortable.
6. **Unavailable slots are visible but disabled.** Greyed-out, struck-through slots communicate
   "this therapist is in demand" and help users plan around busy times, instead of hiding options.
7. **Confirmation that reduces anxiety.** Beyond the success tick, the confirmation screen gives
   preparation tips (*wear comfortable clothing, carry previous reports*), directions and an
   Add-to-Calendar action — answering the "what now?" questions first-time patients always have.
8. **Easy reschedule / cancel.** Both actions live directly on the appointment card with a
   two-tap confirm for cancelling (no accidental taps, no dark patterns). Making it easy to
   reschedule should reduce no-shows for clinics too.
9. **OTP login instead of passwords.** One less thing to remember, and the phone number doubles
   as the contact for reminders and the booking confirmation.

## How to view

- **Interactive prototype:** download/clone this repository and open `index.html` in any modern
  browser. It is a single self-contained file (inline CSS/JS, no external dependencies). Use the
  screen switcher on the left to jump to any screen, or tap through the phone for the full flow:
  *Get Started → onboarding → login (any 10-digit number, OTP `1234`) → concern → therapist →
  date & time → details → confirmation*, then find your booking under **My Appointments**.
- **Figma design:** https://www.figma.com/design/uf5ohNanCZNi4jXWkuPTcO — frames at 390 × 844 px with colour/text styles
  and reusable components (button, therapist card, time slot, input).

## What I learned

- Designing for a user who is **in pain** changes your priorities: fewer steps, bigger targets,
  plainer language, and reassurance at every step matter more than visual flair.
- **Information hierarchy on cards** is where trust is built — deciding which five facts belong on
  a therapist card (and which belong on the profile) was the hardest, most valuable exercise.
- Building the design as a **working prototype** exposed gaps static frames hide: empty states,
  disabled slots, form validation, and what happens after cancelling. I now check these states
  while designing, not after.
- A small, consistent **design system** (2 colours + neutrals, one radius, one typeface) made
  10 screens feel like one product and sped up every later screen.

## About this task

- **Programme:** UI/UX Design Internship, Future Interns
- **Task:** FUTURE_UX_02 — Mobile App UI for Appointment Booking
- **Concept:** PhysioCare, a physiotherapy appointment-booking app
- **Tools:** Figma (UI design) · HTML/CSS/JavaScript (interactive prototype)
- **Author:** Mugeshraj S

---

_This is my editable draft — I will personalise the learnings and add screenshots before final submission._
