# My FlipClock Display Project Brief

## Overview

I built FlipClock Display as a polished macOS desktop product that turns a primary or secondary display into a fullscreen flip clock. The product combines a focused visual experience with live customization, optional weather, desktop automation, native App Store purchases, privacy-conscious defaults, and accessibility support.

I owned the work end to end: product definition, UX/UI, frontend architecture, Canvas rendering, native Rust and Swift integrations, Free/Pro design, StoreKit flows, release engineering, privacy, accessibility, and documentation.

## Availability

FlipClock Display launched publicly on the Mac App Store on August 10, 2026. **Version 1.2.0** was released on **November 28, 2026 (UTC)** for **Apple silicon Macs running macOS 13 or later**.

[Mac App Store](https://apps.apple.com/app/flipclock-display/id6759590290) · [Product](https://vmnorth.com/flipclock) · [Support](https://vmnorth.com/flipclock/support) · [Privacy](https://vmnorth.com/flipclock/privacy) · [Terms](https://vmnorth.com/flipclock/terms)

## iPhone and iPad preview

The iOS 1.1.0 preview supports iPhone and iPad running iOS or iPadOS 18 or later. The iPad layout adapts when the window is resized. iPad supports a Home Screen widget and iPhone supports StandBy. Optional iCloud Keychain sync covers 11 preferences. The screenshots use demo data from simulators. In portrait orientation the iPad places the settings below the clock. In a wide window they can sit beside it.

[iPhone · Clock settings](screenshots/iphone-110.png) · [Mobile help](https://vmnorth.com/flipclock/support#iphone) · [Widget data and removal](https://vmnorth.com/flipclock/privacy#iphone)

[![Portrait iPad with settings below the clock](screenshots/ipad-110.png)](screenshots/ipad-110.png)

## Pro checkout · Development preview

[Plan selection and restoration](./README.md#pro-on-mac-iphone-and-ipad--development-preview) · [Mac](screenshots/pro-mac.png) · [iPhone](screenshots/pro-iphone.png) · [iPad](screenshots/pro-ipad.png). The displayed prices are test values.

## Mac 1.4.0 · Preview

I built optional two-way sync for 11 display preferences using iCloud Keychain. Sync is free and off by default. The settings window checks for changes every second while active. Delivery depends on iCloud. The scheduler preserves edits made during a read and ignores stale results after a reset.

### Expanded Pro forecast

I extended the native WeatherKit bridge to supply hourly and daily forecasts, sunrise and sunset, rainfall intensity and wind gusts. I built a movable forecast panel with keyboard controls and a landscape that changes with those conditions. The clock returns to its own background when the panel closes.

I verified wind behaviour in both unit systems, calm conditions, gusts and high winds. Rain checks cover missing rates, dry thunderstorms and visual intensity changes that leave the audio mix stable. [Development screenshots](README.md#pro--weather-over-banff) use test forecasts. The public release remains 1.2.0.

## What I Delivered

### A Complete Desktop Experience

I created a dedicated settings workspace with a live preview and a separate fullscreen overlay for daily use. I added automatic idle launch, display targeting, cursor behaviour, night dimming, themes, custom colours, optional weather, and Launch at Login.

### Product and Business Thinking

I made immediate fullscreen on the primary display available for free. I implemented a Yearly Pro subscription with a 3-day free trial for eligible new subscribers, a one-time Lifetime Pro purchase, restoration, entitlement recovery, and clear handling for cancelled, pending, delayed, timed-out, or unavailable purchase states. Apple manages eligibility and billing. The app works without a FlipClock account.

### Frontend and Visual Engineering

I built the product UI with React and TypeScript. I kept the long-lived Canvas 2D clock engine outside React's frame loop so the animation and responsive layout can update smoothly while React owns composition, settings, and application state.

### Native macOS Integration

I used Tauri and Rust to coordinate windows, displays, idle state, persistence, and native commands. I used Swift bridges where Apple-native frameworks were the right boundary, including StoreKit and WeatherKit.

### Privacy and Accessibility

I made the core clock local and account-free. The macOS app contains no analytics, tracking, or advertising SDKs. It also contains no device fingerprinting or developer-operated crash reporting. Optional weather starts only after the user enables it and saves a coarse or precise location; the selected coordinates go directly to Apple WeatherKit and Apple geocoding rather than to VM North. The shared settings exclude photos, city, coordinates, forecasts, sounds and purchases. VM North does not store a copy. I also implemented semantic controls, descriptive labels, live regions, contrast support, reduced-motion behaviour, and non-colour-only status cues.

### Release Ownership

I built separate App Store and direct-distribution paths, shipped the Mac App Store release, and maintain validation for builds, native capabilities, signing, packaging, purchases, privacy, App Review, and post-release updates. In 1.2.0, I added overnight schedules and made automatic launch wait for detected calls, playback and screen sharing to end. The idle timer then starts over so the clock stays out of the way when someone returns to work. I also added OLED protection and custom backgrounds that stay on the Mac. See the [release history](./CHANGELOG.md) for the full sequence of updates.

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

> I designed, built, and shipped a privacy-first Apple silicon macOS product with React, TypeScript, Canvas 2D, Tauri, Rust, and Swift, including native StoreKit purchases, WeatherKit integration, display automation, accessibility support, and App Store launch and update workflows.

## Public Package

I keep this package intentionally limited to recruiter-facing documentation and selected product screenshots. I do not publish the application source code or private release material here. The public texts, images, screenshots, and brand materials are proprietary; see [LICENSE.md](./LICENSE.md). No licence to the unpublished source code is granted or implied.

Return to the [project overview](./README.md) for screenshots and the full product story.
