# FlipClock Display

<p align="center">
  <img src="./screenshots/app-icon.png" alt="FlipClock Display app icon" width="128">
</p>

**I designed and built a privacy-first fullscreen clock for macOS as a complete desktop product.**

[Mac App Store](https://apps.apple.com/app/flipclock-display/id6759590290) · [Product](https://vmnorth.com/flipclock) · [Support](https://vmnorth.com/flipclock/support) · [Privacy](https://vmnorth.com/flipclock/privacy) · [Terms](https://vmnorth.com/flipclock/terms)

![FlipClock Display fullscreen product view](./screenshots/product-hero.png)

## Project Snapshot

| | |
| --- | --- |
| **Product** | I built a macOS desktop fullscreen flip clock with live customization, optional weather, automation, and multi-display support. |
| **Availability** | Version 1.0.4 is available on the Mac App Store. It was released on August 30, 2026, following the product's public launch on August 10, 2026. |
| **Platform** | I support Apple silicon Macs running macOS 13 or later. |
| **My role** | I owned product definition, UX/UI, frontend, native integration, monetization, privacy, accessibility, release engineering, and documentation. |
| **Core stack** | I used React, TypeScript, Canvas 2D, Tauri, Rust, and Swift. |
| **Native services** | I integrated StoreKit, Apple WeatherKit, Apple geocoding, display and idle APIs, and Launch at Login. |
| **Business model** | I designed a useful Free experience with optional Yearly Pro and Lifetime Pro purchases. The Yearly option includes a 3-day free trial for eligible new subscribers. |

## Available on the Mac App Store

FlipClock Display launched publicly on the Mac App Store on August 10, 2026. The current release is **version 1.0.4**, released on **August 30, 2026**, for **Apple silicon Macs running macOS 13 or later**.

It is a free download with an optional Yearly Pro subscription, including a 3-day free trial for eligible new subscribers, or a one-time Lifetime Pro purchase.

- **Free:** the complete primary-display clock experience, including live preview, sound, layout, time format, and custom colour controls.
- **Yearly Pro:** an auto-renewable subscription with a 3-day free trial for eligible new subscribers.
- **Lifetime Pro:** a one-time purchase that unlocks the same Pro feature set without a subscription.
- **Restore Purchases:** available from the settings window for purchases associated with the user's Apple Account.

Apple manages trial eligibility, billing, subscription renewal, purchase history, and refunds. The subscription configuration includes a 16-day Billing Grace Period for eligible renewal issues. No account with FlipClock or VM North is required.

See the public [version history](./CHANGELOG.md) for release details.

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
- **Delivery:** I built separate App Store and direct-distribution paths and shipped the Mac App Store release, supported by signing and packaging checks, review material, privacy documentation, support documentation, and post-launch updates.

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

## Version 1.0.4

Version 1.0.4 focused on StoreKit reliability and accessible purchase recovery:

- improved recognition and restoration of existing Pro purchases after reinstalling or reopening the app;
- prevented checkout while the App Store is still verifying existing Yearly or Lifetime access;
- prevented a second checkout while an App Store transaction is pending;
- activated Pro automatically when a later verified transaction update arrives;
- preserved Pro access during Apple's Billing Grace Period and transient StoreKit failures;
- improved keyboard focus and screen-reader status announcements in purchase and reset dialogs; and
- restricted StoreKit purchase commands to the Mac App Store build.

This update did not change the Free/Pro feature model, privacy behaviour, or minimum macOS version. Full public notes are in the [changelog](./CHANGELOG.md).

## Privacy and Accessibility

I designed privacy into the product rather than treating it as a release-only document:

- I do not require a FlipClock account.
- The macOS app contains no analytics, tracking, or advertising SDKs. It also contains no device fingerprinting or developer-operated crash reporting.
- The core clock works locally and does not make weather or location requests.
- Optional weather starts only after the user enables it and saves a coarse or precise location. The selected coordinates are sent directly to Apple WeatherKit and Apple geocoding, not to VM North or a developer-owned weather proxy.
- Settings, selected coordinates, cached Apple Weather responses, and the StoreKit entitlement result are stored locally in the app sandbox. They are not synced to a FlipClock account or stored in a developer database.
- Apple processes App Store purchases. FlipClock receives the entitlement result needed to unlock Pro and does not receive payment-card details.

The complete disclosure, including how to disable weather and remove locally stored coordinates and caches, is available in the [Privacy Policy](https://vmnorth.com/flipclock/privacy).

I implemented accessibility support through semantic controls, descriptive labels and live regions, keyboard-friendly interactions, increased-contrast styling, reduced-motion behaviour, and status cues that do not depend on colour alone.

## Quality and Delivery

I maintain a private engineering workspace with checks for linting, TypeScript and production builds, documentation consistency, native capability boundaries, signing, packaging, and deterministic purchase scenarios. I also maintain App Store review notes, privacy disclosures, accessibility decisions, sandbox purchase scenarios, and release verification material. FlipClock Display launched on the Mac App Store on August 10, 2026, and I delivered version 1.0.4 on August 30, 2026.

This work demonstrates that I can carry a desktop product from product definition through native implementation, monetization, validation, App Store submission, public launch, and post-release maintenance.

## Recruiter Review

For a short hiring-focused summary, read [My Project Brief](./PROJECT_BRIEF.md). It covers the product, my ownership, the main engineering challenges, and the skills demonstrated by the work.

## Repository Scope

I keep this repository intentionally presentation-only. I include selected screenshots and hiring documentation, but I do not publish application source code, build configuration, credentials, certificates, provisioning profiles, logs, databases, user data, or private release evidence. These materials are proprietary and provided under the terms in [LICENSE.md](./LICENSE.md); no source-code licence is granted or implied.
