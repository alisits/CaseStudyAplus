# Telecom Sign-Up Flow Prototypes

This repository contains a lightweight, single-file HTML prototype exploring alternative sign-up flows for a telecom website.  
The goal is to quickly validate product hypotheses around funnel conversion, cognitive load, and execution complexity.

The prototype is intentionally simple and self-contained to enable fast iteration and easy sharing.

---

## What’s included

- `index.html`  
  A single static HTML file with embedded CSS and vanilla JavaScript.  
  No build step, no external dependencies.

The prototype demonstrates two alternative approaches to improving sign-up conversion:

### Option A — Guided tariff selection
- Users are guided through a small set of questions
- A recommended plan is shown first
- Manual comparison is optional, not mandatory

### Option B — Simplified execution flow
- Previous provider data is removed from the sign-up flow
- Provider information is simulated as being detected automatically
- Missing details are requested only after contract signature if needed

A toggle at the top of the prototype allows switching between both flows.

---

## How to run

Simply open `index.html` in any modern web browser.

No server, build tools, or installation required.

---

## Notes

- All data is mocked and simulated
- No real APIs are called
- The prototype focuses on flow, structure, and interaction rather than visual branding
- Designed to be mobile-first but works on desktop

---

## Purpose

This prototype is meant for rapid product exploration and discussion, not production use.
The goal is to be shown together with a Case Study presentation not stored in Github
