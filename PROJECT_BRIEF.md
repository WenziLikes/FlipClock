# My FlipClock Display Project Brief

## Overview

I built FlipClock Display as a polished macOS desktop product that turns a primary or secondary display into a fullscreen flip clock. The product combines a focused visual experience with live customization, optional weather, desktop automation, native App Store purchases, privacy-conscious defaults, and accessibility support.

I owned the work end to end: product definition, UX/UI, frontend architecture, Canvas rendering, native Rust and Swift integrations, Free/Pro design, StoreKit flows, release engineering, privacy, accessibility, and documentation.

## What I Delivered

### A Complete Desktop Experience

I created a dedicated settings workspace with a live preview and a separate fullscreen overlay for daily use. I added automatic idle launch, display targeting, cursor behaviour, night dimming, themes, custom colours, optional weather, and Launch at Login.

### Product and Business Thinking

I kept the core clock useful for free and made Pro value explicit. I implemented yearly and lifetime purchase options, restoration, entitlement recovery, and clear handling for cancelled, pending, delayed, timed-out, or unavailable purchase states.

### Frontend and Visual Engineering

I built the product UI with React and TypeScript. I kept the long-lived Canvas 2D clock engine outside React's frame loop so the animation and responsive layout can update smoothly while React owns composition, settings, and application state.

### Native macOS Integration

I used Tauri and Rust to coordinate windows, displays, idle state, persistence, and native commands. I used Swift bridges where Apple-native frameworks were the right boundary, including StoreKit and WeatherKit.

### Privacy and Accessibility

I made the core clock local and account-free. I do not include advertising, analytics SDKs, or behavioural tracking. I request optional weather and location only after user action. I implemented semantic controls, descriptive labels, live regions, contrast support, reduced-motion behaviour, and non-colour-only status cues.

### Release Ownership

I prepared separate App Store and direct-distribution paths and maintain validation for builds, native capabilities, signing, packaging, purchase scenarios, privacy disclosures, support material, and App Store review.

## Skills Demonstrated

| Area | Evidence from my work |
| --- | --- |
| **Product ownership** | I defined the product promise, user journey, Free/Pro boundary, recovery states, and support experience. |
| **UX/UI design** | I designed a focused fullscreen surface and a separate settings workspace with live preview and clear controls. |
| **Frontend engineering** | I built a typed React application and a responsive Canvas 2D rendering system. |
| **Desktop engineering** | I integrated window, display, idle, startup, persistence, and cursor behaviour through Tauri and Rust. |
| **Apple platform work** | I integrated StoreKit, WeatherKit, Apple geocoding, App Store capabilities, signing, and packaging. |
| **Commerce reliability** | I built purchase, restore, reconciliation, timeout, pending, cancellation, and product-unavailable handling. |
| **Privacy and accessibility** | I designed local-first data behaviour and implemented accessible controls, motion, contrast, and status treatment. |
| **Delivery discipline** | I maintain build, documentation, native-boundary, signing, packaging, purchase, and release-review checks. |

## Decisions I Can Explain in an Interview

- Why I separated the fullscreen overlay from settings and commerce.
- Why the Canvas engine owns frame-by-frame rendering while React owns composition and controls.
- How I reconcile delayed StoreKit outcomes with native entitlement state.
- How App Store and direct-distribution builds differ at the native boundary.
- How optional weather fits a local-first privacy model.
- Which desktop behaviours required Rust or Swift instead of browser APIs.
- How I designed failure and recovery states as part of the product experience.

## Resume Summary

> I designed and built a privacy-first macOS desktop product with React, TypeScript, Canvas 2D, Tauri, Rust, and Swift, including native StoreKit purchases, WeatherKit integration, display automation, accessibility support, and App Store release workflows.

## Public Package

I keep this package intentionally limited to recruiter-facing documentation and selected product screenshots. I do not publish the application source code or private release material here.

Return to the [project overview](./README.md) for screenshots and the full product story.
