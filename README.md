# FlipClock Display

<p align="center">
  <img src="./screenshots/app-icon.png" alt="FlipClock Display app icon" width="128">
</p>

**I designed and built a privacy-first fullscreen clock for macOS as a complete desktop product.**

[Mac App Store](https://apps.apple.com/app/flipclock-display/id6759590290) · [Studio overview](https://vmnorth.com/flipclock) · [How I built FlipClock](https://viacheslavmurakhin.com/flipclock#developer-notes) · [Support](https://vmnorth.com/flipclock/support) · [Privacy](https://vmnorth.com/flipclock/privacy) · [Terms](https://vmnorth.com/flipclock/terms)

**macOS 1.4.0 Preview** · [Clock, schedule and background](#mac-140-gallery) · Mac App Store release 1.2.0

![FlipClock Display 1.4.0 preview in fullscreen mode](./screenshots/product-hero.png)

## Project Snapshot

| | |
| --- | --- |
| **Product** | I built a macOS desktop fullscreen flip clock with live customization, optional weather, automation, and multi-display support. |
| **Availability** | Version 1.2.0 is available on the Mac App Store. |
| **Platform** | I support Apple silicon Macs running macOS 13 or later. |
| **My role** | I owned product definition, UX/UI, frontend, native integration, monetization, privacy, accessibility, release engineering, and documentation. |
| **Core stack** | I used React, TypeScript, Canvas 2D, Tauri, Rust, and Swift. |
| **Native services** | I integrated StoreKit, Apple WeatherKit, Apple geocoding, display and idle APIs, and Launch at Login. |
| **Business model** | I designed a useful Free experience with optional Yearly Pro and Lifetime Pro purchases. The Yearly option includes a 3-day free trial for eligible new subscribers. |

## Available on the Mac App Store

FlipClock Display launched publicly on the Mac App Store on August 10, 2026. **Version 1.2.0** was released on **November 28, 2026 (UTC)** for **Apple silicon Macs running macOS 13 or later**.

It is a free download with an optional Yearly Pro subscription, including a 3-day free trial for eligible new subscribers, or a one-time Lifetime Pro purchase.

- **Free:** open fullscreen on the primary display from Settings and press Esc to return. Includes three free themes, live preview, sound, layout, time format, and custom colour controls.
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
- I built premium themes, optional weather, Launch at Login, automatic night dimming, precise idle timing, and secondary-display selection as Pro capabilities.
- I added yearly and lifetime StoreKit purchase options, purchase restoration, and entitlement recovery.
- I handle cancelled, pending, delayed, unavailable, and timed-out purchase states instead of assuming every StoreKit request succeeds immediately.
- I added automatic idle launch, cursor management, display selection, and window behaviour that feel native to macOS.
- I made the product a regular macOS application with an idle-triggered overlay; it is not a `.saver` module.

## Mac 1.4.0 gallery

[Watch the 20-second preview](screenshots/preview-140.mp4) · [Video cover](screenshots/poster-140.png). Recorded from the 1.4.0 development interface with simulated Mac capabilities.

[Clock](screenshots/product-hero.png), Schedule and Background · Pro show the 1.4.0 development interface. The captures use a fixed example time, simulated macOS capabilities and a test Pro entitlement. The [studio](https://vmnorth.com/flipclock) and [portfolio](https://viacheslavmurakhin.com/flipclock) use the same three images.

| Launch schedule | Custom background · Pro |
| --- | --- |
| [![Schedule an overnight window and require an external display](screenshots/schedule.png)](screenshots/schedule.png) | [![Choose a gradient for the fullscreen clock](screenshots/background.png)](screenshots/background.png) |

## Screenshots from version 1.2.0

These two settings screens show the November 28 Mac App Store release.

| OLED protection | Smart exclusions |
| --- | --- |
| [![Configure pixel shifting and a pure black background](screenshots/oled.png)](screenshots/oled.png) | [![Choose when to delay automatic launch](screenshots/exclusions.png)](screenshots/exclusions.png) |

## iPhone and iPad preview

The iOS 1.1.0 preview supports iPhone and iPad running iOS or iPadOS 18 or later. The iPad layout adapts when the window is resized. iPad supports a Home Screen widget and iPhone supports StandBy. Optional iCloud Keychain sync covers 11 preferences. The screenshots use demo data from simulators. In portrait orientation the iPad places the settings below the clock. In a wide window they can sit beside it.

**iPhone · Clock settings**

<a href="screenshots/iphone-110.png"><img src="screenshots/iphone-110.png" width="300" alt="FlipClock clock elements, time format and live preview on iPhone"></a>

**iPad · Portrait layout**

[![Portrait iPad with settings below the clock](screenshots/ipad-110.png)](screenshots/ipad-110.png)

## Pro on Mac, iPhone and iPad · Development preview

Choose Yearly or Lifetime, check the price and confirm the selected plan. StoreKit determines whether the three-day trial appears. The annual plan renews until cancelled. Lifetime is a single purchase. The preview is designed to recognise Pro on supported devices using the same Apple Account. If access is missing, open General and use Restore Purchases. Display sync through iCloud Keychain does not transfer purchases.

| Mac · Yearly | iPad · Yearly | iPhone · Yearly |
| --- | --- | --- |
| [![Mac plan selection](screenshots/pro-mac.png)](screenshots/pro-mac.png) | [![iPad plan selection](screenshots/pro-ipad.png)](screenshots/pro-ipad.png) | <a href="screenshots/pro-iphone.png"><img src="screenshots/pro-iphone.png" width="140" alt="iPhone trial and renewal price"></a> |

[iPhone · Lifetime](screenshots/pro-iphone-lifetime.png) · [Landscape](screenshots/pro-iphone-landscape.png) · [Restore help](https://vmnorth.com/flipclock/support#pro-preview)

December 27 development captures with sample prices. The mobile examples use Russian. Local StoreKit tests passed separately on iPhone and iPad simulators. Restoring the same purchase across three physical devices still needs a shared Sandbox account. These screens postdate Mac build 21 and mobile build 14.

### Free and active Pro on iPhone and iPad

The current mobile preview is **1.1.0 (15)**. Paid options show a PRO badge until you unlock Pro or restore access. These simulator captures from December 28 show the same settings in both states.

| Device | Free | Pro active |
| --- | --- | --- |
| iPhone | <img src="screenshots/flipclock-iphone-free-110-b15.webp" alt="iPhone themes with Pro badges" width="165"> | <img src="screenshots/flipclock-iphone-active-110-b15.webp" alt="Unlocked themes on iPhone" width="165"> |
| iPad | <img src="screenshots/flipclock-ipad-free-110-b15.webp" alt="iPad themes with Pro badges" width="280"> | <img src="screenshots/flipclock-ipad-active-110-b15.webp" alt="Unlocked themes on iPad" width="280"> |

[Studio comparison](https://vmnorth.com/flipclock#pro-themes) · [Portfolio comparison](https://viacheslavmurakhin.com/flipclock#pro-themes)

## Mac 1.4.0 preview

The Mac App Store offers 1.2.0. The 1.4.0 preview below uses the updated settings label from development after build 21. The screenshot shows a simulated connection.

### Free · Optional iCloud sync

![Updated Mac iCloud setting with simulated sync](screenshots/icloud-setting.png)

Start on the device with the settings you want to keep. Open **Settings → General** on Mac or **General → Controls** on iPhone or iPad. Turn on **iCloud · Mac, iPhone, iPad**. On Mac build 21, the same control reads **iCloud · Mac + iPhone**. Enable it on the second compatible device using the same Apple Account with iCloud Keychain enabled. The redesigned settings panel lets you preview the clock and weather, adjust glass tint and collapse the controls.

The 11 shared preferences cover the clock, date, theme, OLED pixel shift, temperature unit and coloured weather icons. Photos, city, coordinates, forecasts, sounds and purchases stay outside the shared record. Switching sync off clears the local comparison snapshot and leaves the shared item in Keychain.

[![The iCloud row selected in General using a simulated connection](screenshots/icloud-140.jpg)](screenshots/icloud-140.jpg)

### Pro · Weather over Banff

I built an interactive WeatherKit forecast that changes the scene around the clock. These screenshots use demonstration data from a development build. **The expanded view is not included in Mac App Store version 1.2.0.**

[![A movable forecast panel over a rainy mountain lake in Banff](screenshots/banff-rain.jpg)](screenshots/banff-rain.jpg)

| Sunset | Snow |
| --- | --- |
| [![Warm light over the mountains at sunset](screenshots/banff-dusk.jpg)](screenshots/banff-dusk.jpg) | [![Snow falling above the lake](screenshots/banff-snow.jpg)](screenshots/banff-snow.jpg) |

- **Forecast panel.** Double-click the weather widget to expand it. Switch between current conditions, hourly forecasts and the next five days. Double-click the small clock to return.
- **Position and size.** Drag the panel, resize from a corner or scroll over it. With the panel focused, use the arrow keys to move, + and − to resize, and 0 to reset.
- **Light and rain.** Sunrise and sunset set the light. Rainfall intensity determines drop density, with a fallback based on the weather condition. Wind and gusts change the angle of the drops. Ripples follow their impact on the lake.
- **Sound.** Rain, wind and thunder are optional. The sound mix separates sustained wind from short gusts. Audio starts off and can be previewed in Settings. In the December 27 development preview, sustained wind starts at 15 km/h and gusts at 25 km/h if they exceed the sustained speed.

[Interactive studio preview](https://vmnorth.com/flipclock#weather-preview) · [Portfolio preview](https://viacheslavmurakhin.com/flipclock#weather-preview) · [Photograph credit](NOTICE.md)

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

## What’s new in 1.2.0

- Schedule automatic launch for specific days and hours, including overnight periods. You can also require an external display.
- Smart exclusions pause automatic launch when the Mac detects media playback, a call, screen sharing or a fullscreen app. The idle timer restarts when the activity ends.
- OLED protection offers subtle pixel shifts and a pure black background.
- Pro users can choose a gradient, a local photo or their Mac wallpaper. Images stay on the Mac.

See the [version history](./CHANGELOG.md) for earlier updates, including language and date controls in 1.1.0.

## Privacy and Accessibility

I designed privacy into the product rather than treating it as a release-only document:

- I do not require a FlipClock account.
- The macOS app contains no analytics, tracking, or advertising SDKs. It also contains no device fingerprinting or developer-operated crash reporting.
- The core clock works locally and does not make weather or location requests.
- Optional weather starts only after the user enables it and saves a coarse or precise location. The selected coordinates are sent directly to Apple WeatherKit and Apple geocoding, not to VM North or a developer-owned weather proxy.
- Settings, selected coordinates, cached Apple Weather responses, and the StoreKit entitlement result are stored locally in the app sandbox. VM North has no settings database. In the 1.4.0 preview, users can opt in to share the 11 preferences above through Apple’s iCloud Keychain.
- Apple processes App Store purchases. FlipClock receives the entitlement result needed to unlock Pro and does not receive payment-card details.

The complete disclosure, including how to disable weather and remove locally stored coordinates and caches, is available in the [Privacy Policy](https://vmnorth.com/flipclock/privacy).

I implemented accessibility support through semantic controls, descriptive labels and live regions, keyboard-friendly interactions, increased-contrast styling, reduced-motion behaviour, and status cues that do not depend on colour alone.

## Quality and Delivery

I maintain a private engineering workspace with checks for linting, TypeScript and production builds, documentation consistency, native capability boundaries, signing, packaging, and deterministic purchase scenarios. I also maintain App Store review notes, privacy disclosures, accessibility decisions, sandbox purchase scenarios, and release verification material.

This work demonstrates that I can carry a desktop product from product definition through native implementation, monetization, validation, App Store submission, public launch, and post-release maintenance.

## Recruiter Review

For a short hiring-focused summary, read [My Project Brief](./PROJECT_BRIEF.md). It covers the product, my ownership, the main engineering challenges, and the skills demonstrated by the work.

## Repository Scope

I keep this repository intentionally presentation-only. I include selected screenshots and hiring documentation, but I do not publish application source code, build configuration, credentials, certificates, provisioning profiles, logs, databases, user data, or private release evidence. These materials are proprietary and provided under the terms in [LICENSE.md](./LICENSE.md); no source-code licence is granted or implied.
