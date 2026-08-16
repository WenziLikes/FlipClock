# FlipClock Display

<p align="center">
  <img src="./screenshots/app-icon.png" alt="FlipClock Display app icon" width="128">
</p>

**I designed and built a privacy-first fullscreen clock for macOS as a complete desktop product.**

[Product page](https://vmnorth.com/flipclock) · [Support](https://vmnorth.com/flipclock/support) · [Privacy](https://vmnorth.com/flipclock/privacy)

![FlipClock Display fullscreen product view](./screenshots/product-hero.png)

## Project Snapshot

| | |
| --- | --- |
| **Product** | I built a macOS desktop fullscreen flip clock with live customization, optional weather, automation, and multi-display support. |
| **Platform** | I target macOS 13 and later. |
| **My role** | I owned product definition, UX/UI, frontend, native integration, monetization, privacy, accessibility, release engineering, and documentation. |
| **Core stack** | I used React, TypeScript, Canvas 2D, Tauri, Rust, and Swift. |
| **Native services** | I integrated StoreKit, Apple WeatherKit, Apple geocoding, display and idle APIs, and Launch at Login. |
| **Business model** | I designed a useful Free experience with optional yearly and lifetime Pro purchases. |

## Why I Built It

I wanted a Mac or secondary display to become a calm, legible clock without turning the product into a conventional screensaver or a browser tab. I built a dedicated settings workspace for configuration and a separate fullscreen overlay for the clock itself. This separation keeps the presentation focused while purchases, restore actions, previews, and detailed controls remain in a normal desktop window.

The core clock works locally without an account or internet connection. Weather is optional and begins only after the user enables it.

## Product Experience

- I made the primary-display clock, live preview, sound, layout, time format, and custom colour controls useful in the Free experience.
- I added a live preview so changes can be reviewed before opening the fullscreen overlay.
- I built premium themes, optional weather, Launch at Login, automatic night dimming, precise idle timing, manual fullscreen opening, and secondary-display targeting as Pro capabilities.
- I added yearly and lifetime StoreKit purchase options, purchase restoration, and entitlement recovery.
- I handle cancelled, pending, delayed, unavailable, and timed-out purchase states instead of assuming every StoreKit request succeeds immediately.
- I added automatic idle launch, cursor management, display selection, and window behaviour that feel native to macOS.
- I made the product a regular macOS application with an idle-triggered overlay; it is not a `.saver` module.

## Selected Screenshots

<table>
  <tr>
    <td width="50%">
      <strong>High-contrast customization</strong><br><br>
      <img src="./screenshots/theme-contrast.png" alt="FlipClock Display with a high-contrast custom accent theme">
    </td>
    <td width="50%">
      <strong>Light theme</strong><br><br>
      <img src="./screenshots/theme-mint.png" alt="FlipClock Display using a light mint theme">
    </td>
  </tr>
  <tr>
    <td colspan="2">
      <strong>Colour controls with a live clock preview</strong><br><br>
      <img src="./screenshots/customization-workspace.png" alt="FlipClock Display colour controls beside a live clock preview">
    </td>
  </tr>
</table>

The screenshots in this public package use demonstration content and do not expose user location data.

## What I Owned

- **Product and UX:** I defined the product scope, Free/Pro boundaries, settings structure, error states, privacy model, and support path.
- **Frontend:** I built the React and TypeScript application, responsive layouts, live preview, settings UI, and Canvas-based clock presentation.
- **Desktop architecture:** I separated the fullscreen overlay from the settings and commerce window, then coordinated both through Tauri.
- **Native integration:** I implemented Rust and Swift paths for window behaviour, display targeting, idle detection, StoreKit, WeatherKit, geocoding, and Launch at Login.
- **Commerce:** I designed purchase, restore, entitlement reconciliation, and recovery flows for yearly and lifetime products.
- **Delivery:** I prepared separate App Store and direct-distribution build paths, signing and packaging checks, review material, privacy documentation, and support documentation.

## How I Structured the Product

I use React for product composition and the settings experience. A long-lived Canvas 2D rendering engine owns the clock animation and responsive visual layout. Tauri provides the controlled boundary between the web UI and native Rust and Swift services.

I divided the application into two desktop surfaces:

1. The **fullscreen overlay** renders the clock, optional weather, themes, night dimming, and display-specific presentation.
2. The **settings window** hosts the live preview, configuration, Pro upgrade, purchase restoration, privacy information, and support links.

This design keeps commerce and configuration out of the fullscreen experience while allowing both windows to share consistent product state.

## Engineering Highlights

- I kept frame-by-frame Canvas rendering outside React's render cycle while React manages application composition and controls.
- I reconcile StoreKit results with native entitlement state so delayed callbacks and timeouts do not leave the interface in an incorrect state.
- I use read-after-write verification for native settings such as Launch at Login instead of trusting an optimistic toggle.
- I maintain build-aware native capabilities for App Store and direct distribution.
- In the App Store build, optional weather uses Apple WeatherKit and Apple geocoding. Explicitly enabled non-App-Store diagnostic builds can use an Open-Meteo fallback.
- I persist settings, cached weather, and entitlement state locally so the main experience remains local-first.

## Privacy and Accessibility

I designed privacy into the product rather than treating it as a release-only document:

- I do not require a FlipClock account.
- I do not include advertising, behavioural tracking, or analytics SDKs.
- I do not operate a developer-owned weather proxy or user database.
- I request weather and location only after the user enables the feature.
- I keep application settings and cached state on the device.

I implemented accessibility support through semantic controls, descriptive labels and live regions, keyboard-friendly interactions, increased-contrast styling, reduced-motion behaviour, and status cues that do not depend on colour alone.

## Quality and Delivery

I maintain a private engineering workspace with checks for linting, TypeScript and production builds, documentation consistency, native capability boundaries, signing, packaging, and deterministic purchase scenarios. I also maintain App Store review notes, privacy disclosures, accessibility decisions, sandbox purchase scenarios, and release verification material.

This work demonstrates that I can carry a desktop product from product definition through native implementation, monetization, validation, packaging, and release preparation.

## Recruiter Review

For a short hiring-focused summary, read [My Project Brief](./PROJECT_BRIEF.md). It covers the product, my ownership, the main engineering challenges, and the skills demonstrated by the work.

## Repository Scope

I keep this repository intentionally presentation-only. I include selected screenshots and hiring documentation, but I do not publish application source code, build configuration, credentials, certificates, provisioning profiles, logs, databases, user data, or private release evidence.
