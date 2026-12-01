# Student Mental Health Referral Management v2 (Interactive Prototype)

An interactive Product Management and QA prototype built by **Rita Louro Carvalho** to model a two-sided K-12 behavioral health referral workflow connecting **School Counselors, Families, and Clinical Intake Teams** with clear privacy boundaries, guardian consent gating, and real-time care timelines.

> **Live Demo:** https://www.google.com/search?q=https://student-referral-intake-demo.ritasslouro.workers.dev

## The Operational Problem

K-12 behavioral health referrals commonly stall between school identification and clinical intake for three reasons:

* **Guardian consent drop-off:** Schools submit referrals, but routine therapy cannot begin until consent is formally logged, creating silent delays when outreach relies on manual phone calls and emails
* **Lack of status visibility:** Counselors rarely see where a student sits in the clinical intake queue without emailing or calling coordinators
* **Privacy boundary risks:** School staff need operational status updates, while clinical intake assessments and session notes must remain restricted to authorized care teams (FERPA / HIPAA minimum-necessary principle)

## What This Prototype Demonstrates

Open `index.html` (or the live Cloudflare Workers URL) to test the workflow:

* **Role-Based View Switcher:** Toggle between **School Counselor View** (operational milestones and consent outreach only; clinical notes restricted) and **Clinical Intake View** (full triage notes, consent verification, and clinician matching)
* **5-Step Real-Time Care Timeline:** Track every de-identified referral across `Submitted → Consent Logged → Clinical Triage → Clinician Matched → Session Scheduled`
* **Compliance & Safety Guardrails:** Standard and Priority referrals block clinician matching until guardian consent is verified, while **Urgent Safety / BTAM** referrals auto-route directly to Clinical Triage with an explicit amber `Consent Pending` indicator and crisis override path
* **Live Referral Creation & Audit Trail:** Submit a new de-identified student referral via the modal, send 1-click consent reminders, log guardian consent, match a clinician, and inspect the timestamped compliance audit trail
* **Built-In User Stories & QA Rules:** Open **User Stories & QA Rules** in the header to review the acceptance criteria governing every state transition

## Product Spec & Acceptance Criteria Summary

| Story | Core Requirement | Key QA Guardrail |
| :--- | :--- | :--- |
| **1. Referral Intake & Safety Routing** | Counselors submit de-identified student referrals by pathway and urgency | `Urgent Safety` auto-escalates to Clinical Triage and logs an immediate audit event |
| **2. Guardian Consent Gate** | Track and log digital e-Sign or verbal consent with 1-click reminders | Non-urgent referrals cannot advance to `Clinician Matched` until consent is verified |
| **3. Role-Based Privacy Boundary** | Give school staff live status visibility without exposing clinical notes | Clinical notes render only in `Clinical Intake View` |

## Tech Stack & Zero-Build Deployment

Built as a single self-contained static web app (`index.html`) using HTML5, Tailwind CSS (CDN), Lucide Icons (CDN), and vanilla JavaScript with client-side state.

* **Run locally:** Download `index.html` and open it in any modern browser
* **Deploy on Cloudflare Workers:** Push `index.html`, `README.md`, and `wrangler.jsonc` to GitHub, connect the repo in Cloudflare Workers & Pages, and set the deploy command to `npx wrangler deploy --assets .`

## About the Author

**Rita Louro Carvalho** is a certified Digital Product Owner (PSPO I) and Senior Business Analyst based in Easton, Massachusetts, with 13 years of experience across **Fidelidade (Multicare Health Insurance)**, **Leroy Merlin (ADEO Group)**, **Devoteam Creative Tech (NetJets)**, and **MSC Mediterranean Shipping Company**. She holds an MSc in Industrial Engineering & Management (FCT) and a BSc in Information Systems & Computer Engineering (IST).

* **LinkedIn:** [linkedin.com/in/ritasemedolouro](https://www.linkedin.com/in/ritasemedolouro)