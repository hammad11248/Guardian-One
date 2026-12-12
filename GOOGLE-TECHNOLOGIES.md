# Google Technologies in Guardian One

> **BuilderSpace Challenge ’26 — Technical & Design Integration Guide**

Guardian One is an autonomous global crisis command platform built end-to-end on the Google ecosystem. It pairs **Google Stitch** for rapid UI/UX prototyping, **Google AI (Gemini + Grounding)** for multimodal multi-agent triage, **Google Maps Platform** for photorealistic 3D command visualization and environmental telemetry, and **Google Firebase & Google Cloud** for real-time synchronization, security, and auditability.

---

## Table of Contents

- [Architecture Overview](#architecture-overview)
- [Google Stitch — Design Evidence](#google-stitch--design-evidence)
- [Google AI & Grounding](#google-ai--grounding)
  - [Gemini API (Multimodal & Multi-Agent Core)](#1-gemini-api-multimodal--multi-agent-core)
  - [Google Search Grounding](#2-google-search-grounding)
  - [Grounding with Google Maps](#3-grounding-with-google-maps)
- [Google Maps Platform & Environmental APIs](#google-maps-platform--environmental-apis)
  - [Maps JavaScript API & Photorealistic 3D Maps (`maps3d`)](#4-maps-javascript-api--photorealistic-3d-maps-maps3d)
  - [Google Weather API](#5-google-weather-api)
  - [Google Air Quality API](#6-google-air-quality-api)
- [Google Cloud & Firebase Infrastructure](#google-cloud--firebase-infrastructure)
  - [Google Firebase](#7-google-firebase)
  - [Google Cloud Platform](#8-google-cloud-platform)
- [Closed-Loop Workflow & Built-In Resilience](#closed-loop-workflow--built-in-resilience)

---

## Architecture Overview

```text
Citizen (/sos Mobile)  ──┐
Drone Video / Audio    ──┼──► Gemini Multi-Agent Pipeline
Operator Voice Command ──┘    (Coordinator → Triage / Surveillance / Logistics)
                                       │
           ┌───────────────────────────┼───────────────────────────┐
           ▼                           ▼                           ▼
Google Search & Maps         Google Weather & Air         Google Firebase
Grounding (Verification,     Quality APIs (Live Field     (Real-Time Sync, Auth &
Shelters & Hospitals)        Conditions & 15-Min Risk)    Protocol Zero Audit Log)
           │                           │                           │
           └───────────────────────────┼───────────────────────────┘
                                       ▼
          Google Maps Photorealistic 3D Globe (Command Center HUD)
          └── Automatic Failover: 3D Globe → 2D Vector Map → Tactical Sector Board
```

---

## Google Stitch — Design Evidence

We used **Google Stitch** to establish Guardian One’s dual-mode design system and iterate across every operator, field responder, and citizen workflow before and during engineering:

- **Dark Frosted-Glass Tactical HUD** for the Command Center—designed to maintain high contrast and zero visual clutter over photorealistic 3D satellite imagery.
- **High-Contrast Light Mode** for stressed citizens on mobile `/sos`, field rescue teams, operator sign-in, and printable after-action reports.

**Interactive Project Link:** [Open the Guardian One Command Center project in Google Stitch](https://stitch.google.com/projects/7772660118243616914)

### Designed Screen Inventory

- **3D Command & Control**
  - Orbital 3D Launch Screen (game-style full-screen Earth intro)
  - 3D Tactical Command HUD (floating collapsible feed, AI brief, and bottom dock)
  - Voice Command Active HUD (live transcript and intent preview)
  - Protocol Zero Approval Gate (human-in-the-loop dispatch authorization)
  - 3D Cinema Orbit Mode (unobstructed 360° site inspection)
- **Closed-Loop Citizen & Field Mobile**
  - Live SOS QR Intake Modal (instant mobile onboarding without app installation)
  - Citizen SOS Report Form (multilingual voice, text, GPS, and hazard photo upload)
  - Live Citizen SOS Rescue Tracker (4-stage live status + native survival instructions)
  - Field Responder Mobile Unit (street-level preview, cascade alerts, and navigation)
- **System Foundation & Fault Tolerance**
  - Design System & Component Tokens
  - Invite-Only Operator Sign In
  - 2D Vector Command Dashboard
  - Tactical Sector Board Fallback (resilience mode)
  - Desktop Field Responders Workspace
  - Printable Incident Summary Report (SITREP)

### Stitch Project Overview

![Guardian One Command Center project in Google Stitch with the design prompt and the full canvas of screen concepts](docs/images/stitch-project-overview.png)

### Stitch Screen Detail

![Closer view of the Stitch designs for the orbital launch, field responders, Live SOS QR, 3D tactical HUD, voice commands, and Protocol Zero approval](docs/images/stitch-screen-detail.png)

---

## Google AI & Grounding

### 1. Gemini API (Multimodal & Multi-Agent Core)

The Gemini API powers Guardian One’s server-side reasoning across **text, audio, images, and video** through four specialized agents and real-time operator tools:

- **Coordinator Agent:** Inspects incoming distress payloads (911 audio recordings, drone video feeds, text alerts, or citizen `/sos` submissions) and routes each event to the appropriate specialist pipeline with logged routing rationale.
- **Triage Agent:** Processes multilingual voice/audio calls and text reports, extracting severity, location clues, victim count, and immediate medical/rescue needs.
- **Surveillance Agent:** Performs visual forensics on uploaded hazard photos and drone footage (`.mp4`, `.mov`) to identify landmarks, assess structural or flood severity, and flag environmental hazards.
- **Logistics Agent:** Matches verified incidents to the right responder units (e.g., Water Rescue, Hazmat, Air Support) and prepares recommended dispatch plans for human review.
- **Multilingual Citizen SOS & Survival Guidance:** Transcribes and translates emergency reports submitted in languages such as Urdu, Spanish, Arabic, or French, and immediately generates step-by-step survival instructions in the citizen’s native language paired with English subtitles.
- **15-Minute Cascade Forecast:** Combines incident evidence with live weather and air-quality observations to predict how the hazard is likely to escalate over the next 15 minutes (such as rising floodwater cutting off access roads or wind pushing a vapor plume downwind).
- **Hands-Free Operator Voice Commands & SITREP Generation:** Parses natural spoken operator commands (focusing alerts, summarizing status, or approving Protocol Zero dispatches) and drafts structured, printable After-Action Mission Reports.

**Implementation:**
- [Gemini Client (`src/lib/gemini-client.ts`)](src/lib/gemini-client.ts)
- [Multi-Agent Pipeline (`src/agents`)](src/agents)
- [Multilingual SOS Intake (`src/app/api/sos/route.ts`)](src/app/api/sos/route.ts)

---

### 2. Google Search Grounding

Google Search Grounding equips the Triage, Surveillance, and Logistics agents with live public context during rapidly evolving events:

- **Landmark & Location Identification:** Helps verify real-world sites, infrastructure names, and regional context referenced in audio calls or visual footage.
- **Real-Time Corroboration:** Checks public reports for corroborating incident details without delaying initial response.
- **Decoupled Priority & Verification:** Tracks operational urgency independently from external verification status so critical distress calls are never suppressed while corroboration is still in progress.

**Implementation:**
- [Triage Agent (`src/agents/triage.ts`)](src/agents/triage.ts)
- [Surveillance Agent (`src/agents/surveillance.ts`)](src/agents/surveillance.ts)
- [Logistics Agent (`src/agents/logistics.ts`)](src/agents/logistics.ts)

---

### 3. Grounding with Google Maps

Grounding with Google Maps anchors AI recommendations to verified real-world infrastructure rather than hallucinated addresses:

- **Verified Emergency Facilities:** Queries nearby hospitals, trauma centers, and emergency shelters through Gemini and stores the returned Google Maps citations alongside the incident record.
- **Actionable Navigation for Citizens & Responders:** Citizens viewing the public Live Rescue Tracker receive direct links to the nearest cited shelter or Google Maps search, while responders in `/responder` can launch turn-by-turn navigation straight from their dispatch card.

**Implementation:**
- [Maps Grounding Service (`src/lib/maps-grounding.ts`)](src/lib/maps-grounding.ts)
- [Live Rescue Tracker (`src/components/LiveRescueTracker.tsx`)](src/components/LiveRescueTracker.tsx)

---

## Google Maps Platform & Environmental APIs

### 4. Maps JavaScript API & Photorealistic 3D Maps (`maps3d`)

The Command Center is built around an edge-to-edge **Google Photorealistic 3D Globe** (`Map3DElement`) paired with a 2D vector map for universal device compatibility:

- **Orbital 3D Launch Stage:** Opens on an interactive, full-screen 3D Earth view with live extruded urgency-coded 3D markers (`Marker3DInteractiveElement`) plotted across active crisis zones.
- **Cinematic Camera Transitions:** Uses smooth parabolic `flyCameraTo` animations to dive seamlessly from orbital space straight down into photorealistic 3D buildings whenever a simulation alert triggers, an operator selects an incident, a voice command focuses a target, or a live citizen `/sos` arrives.
- **360° Site Inspection & Hazard Visualization:** Supports `flyCameraAround` orbital sweeps around focused sites, distraction-free **Cinema Mode** (hiding HUD wings while keeping camera controls live), and translucent 450 m 3D perimeter rings (`Polygon3DElement`) illustrating immediate Cascade Risk zones.
- **2D Vector Map & Responder Links:** Provides instant toggling between `3D Globe` and `2D Map` (powered by a cloud-managed Vector Map ID) plus one-click Google Maps pin and route links in the Field Responder workspace.

**Implementation:**
- [Photorealistic 3D Globe (`src/components/PhotorealisticGlobe.tsx`)](src/components/PhotorealisticGlobe.tsx)
- [Tactical Map & Fallbacks (`src/components/TacticalMap.tsx`)](src/components/TacticalMap.tsx)
- [Responder Workspace (`src/app/responder/page.tsx`)](src/app/responder/page.tsx)

---

### 5. Google Weather API

The Google Weather API delivers localized meteorological telemetry for every active incident coordinate:

- **Live Field Conditions:** Retrieves current temperature, wind speed and direction, and precipitation levels to display in the Command Center AI Brief and Field Responder cards.
- **Cascade Risk Context:** Feeds real-time wind and rainfall data directly into Gemini’s **15-Minute Cascade Forecast** to anticipate flood surges, wildfire spread, or hazardous plume drift.

**Implementation:**
- [Field Conditions Service (`src/lib/environment.ts`)](src/lib/environment.ts)

---

### 6. Google Air Quality API

The Google Air Quality API adds real-time atmospheric safety monitoring to tactical triage:

- **Hazard & Smoke Assessment:** Fetches the local Air Quality Index (AQI) and available pollutant metrics for fires, industrial leaks, and urban emergencies.
- **Independent Failover:** Weather and Air Quality requests fail over independently to Open-Meteo if either endpoint is temporarily unreachable, preserving live telemetry during degraded conditions.

**Implementation:**
- [Field Conditions Service (`src/lib/environment.ts`)](src/lib/environment.ts)

---

## Google Cloud & Firebase Infrastructure

### 7. Google Firebase

Google Firebase serves as the real-time operational backbone connecting citizens, dispatch operators, and field units:

- **Persistent Incident Store:** Stores structured incident records, multimodal AI analyses, grounded Maps citations, environmental telemetry, and responder assignments.
- **Closed-Loop Real-Time Sync:** Pushes live state changes across all connected clients without manual refreshes:
  - A new citizen `/sos` report immediately alerts the Command Center, exits the Orbital Intro, and triggers a 3D camera fly-in.
  - Operator approvals and responder status updates (**Received → AI Triaged → Dispatched → En Route**) stream straight back to the citizen’s phone tracker in real time.
- **Invite-Only Operator Authentication:** Protects the Command Center (`/`) and Field Responder workspace (`/responder`) while keeping citizen `/sos` intake accessible via private token-scoped trackers.
- **Immutable Protocol Zero Audit Trail:** Logs every high-risk dispatch recommendation alongside the operator’s explicit approval or decline decision for post-incident accountability.

---

### 8. Google Cloud Platform

Google Cloud Platform unifies API governance, credentials, and map configuration across the entire stack:

- **Centralized API & Quota Management:** Manages access across Maps JavaScript API, Photorealistic 3D Maps, Weather API, Air Quality API, Places/Grounding services, and Gemini endpoints within a single billing-enabled cloud project.
- **Google Maps Platform — Map Management:** Hosts the custom JavaScript **Vector Map ID** (`guardian-one-map`) enabling tilt, rotation, and tailored styling for the 2D tactical map layer.

---

## Closed-Loop Workflow & Built-In Resilience

Every Google service in Guardian One is orchestrated around **human accountability** and **disaster-grade fault tolerance**:

1. **Multilingual Intake:** A citizen scans the Live SOS QR code and submits a voice, text, or photo report in their native language—immediately receiving Gemini-generated survival steps and a Google Maps shelter link.
2. **Autonomous Triage & 3D Fly-In:** Firebase syncs the alert to the Command Center; Gemini runs multimodal triage, Search/Maps grounding, and Weather/AQI cascade forecasting while the 3D Globe swoops straight into the incident site.
3. **Protocol Zero Human Gate:** High-risk and heavy-asset dispatches pause for explicit human operator approval (via UI or hands-free Voice Command), logged permanently in Firebase.
4. **Live Field Coordination:** Responders view the brief, cascade warning, and Google Maps route, then mark themselves **En Route**—closing the loop live on the citizen’s phone.
5. **Graceful Degradation:**
   - **Mapping Failover:** `Photorealistic 3D Globe` → `2D Vector Google Map` → `Local Tactical Sector Board` (interactive coordinate grid with 2G/SMS brief export).
   - **Telemetry Failover:** `Google Weather & Air Quality APIs` → `Open-Meteo`.

See the [technical README](README.md) for local setup instructions, environment configuration, and the full live demo walkthrough.