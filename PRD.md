# Product Requirements Document (PRD)

## Product Name

**Trip Cost Splitter (Working name: Splitter)**

## Overview

Trip Cost Splitter is a lightweight, mobile-first web application that helps groups (friends, students, coworkers, or travelers) fairly split trip fuel costs. Users input trip distance, vehicle mileage, fuel price, and number of people, and the app instantly calculates the total fuel cost and per-person split. A copyable summary is generated for easy sharing via WhatsApp, text, or group chats.

The product prioritizes **speed, clarity, and trust**—no logins, no ads, no unnecessary complexity.

---

## Problem Statement

When people travel together by car, calculating a fair fuel split is often confusing and inconsistent. Users currently:

* Manually estimate fuel usage
* Argue about mileage, fuel price, or whether the vehicle owner should pay
* Struggle to clearly communicate the final split in group chats

This leads to friction, wasted time, and unfair cost sharing.

---

## Goals & Success Metrics

### Primary Goals

* Enable users to calculate trip fuel costs in under 30 seconds
* Provide a clear, fair, and transparent cost split
* Make sharing results frictionless

### Success Metrics

* Time-to-result < 30 seconds
* Copy Summary usage rate > 60%
* Return usage for repeat trips
* Low error/abandonment rate during calculation

---

## Target Users

### Primary Users

* College students sharing rides
* Friends on road trips
* Coworkers commuting or traveling together

### Secondary Users

* Carpool groups
* Taxi/shared vehicle drivers
* Budget-conscious travelers

---

## User Stories

* As a **passenger**, I want to know exactly how much I owe so the split feels fair
* As a **vehicle owner**, I want costs calculated transparently to avoid disputes
* As a **group member**, I want to share the breakdown easily in WhatsApp
* As a **user**, I want to adjust inputs and instantly see updated results

---

## Core Features (MVP)

### 1. Trip Input

* Distance (km)
* Vehicle mileage (km/l)
* Fuel price (₹/l)
* Number of people in vehicle

### 2. Fuel Type Selection

* Petrol
* Diesel
* Custom price input

### 3. Cost Calculation Logic

* Fuel needed = Distance ÷ Mileage
* Total fuel cost = Fuel needed × Fuel price
* Per person cost = Total cost ÷ Number of people
* Optional rounding (₹1, ₹5, ₹10)

### 4. Owner Inclusion Toggle

* Include owner in split
* Exclude owner from split (future enhancement)

### 5. Results Display

* Total fuel cost
* Cost per person
* Key inputs summary

### 6. Copyable Share Summary

Formatted text output:

```
TRIP COST SPLIT
---------------
Total Cost: ₹315
Distance: 120 km
Mileage: 40 km/l
Fuel Price: ₹105/l
People: 3

SPLIT:
Each person pays: ₹105
(3 people paying including owner)
```

One-click copy button for sharing.

---

## UX / UI Principles

* Minimal, distraction-free layout
* Clear visual hierarchy (inputs → action → results)
* Large, tappable controls for mobile users
* Instant feedback on calculation
* Friendly but neutral tone (no financial judgment)

---

## Non-Goals (For Now)

* User accounts or authentication
* Payments or money transfer
* Trip history or saving data
* Ads or monetization

---

## Technical Requirements

### Frontend

* Responsive web app (mobile-first)
* Built with modern CSS utility classes (Tailwind-style)
* Vanilla JS / React (flexible)

### Logic

* Client-side calculation only
* No backend required for MVP
* No data persistence

### Performance

* Load time < 2 seconds
* Works offline after first load (optional PWA later)

---

## Edge Cases & Validation

* Mileage cannot be zero
* People count ≥ 1
* Distance ≥ 0
* Fuel price ≥ 0
* Graceful handling of decimals

---

## Future Enhancements

* Split excluding owner
* Toll & parking cost add-ons
* Multi-currency support
* Saved trips / history
* PWA install support
* Share as image card
* Location-based fuel price fetch

---

## Risks & Assumptions

### Assumptions

* Users understand their vehicle mileage
* Equal split is acceptable in most cases

### Risks

* Incorrect mileage input leads to distrust
* Users may expect additional costs (tolls, wear & tear)

---

## Launch Strategy

* Share on student and developer communities
* Open-source on GitHub
* SEO landing page targeting "fuel split calculator"
* Lightweight social sharing

---

## Summary

Trip Cost Splitter solves a real, everyday coordination problem with a simple, elegant tool. By focusing on clarity, speed, and shareability, it becomes a go-to utility for group travel cost sharing.
