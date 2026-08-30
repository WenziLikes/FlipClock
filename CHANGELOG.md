# FlipClock Display Version History

This file records public, user-facing changes to FlipClock Display. Internal build artifacts, credentials, reviewer information, transaction data, and private release evidence are intentionally excluded from this presentation-only repository.

## 1.0.4 — August 30, 2026

- Improved recognition and restoration of existing Pro purchases after reinstalling or reopening the app.
- Prevented checkout while the App Store is still verifying existing Yearly or Lifetime access.
- Prevented a second checkout while an App Store transaction is pending.
- Added automatic Pro activation when a later verified transaction update arrives.
- Preserved Pro access during Apple's Billing Grace Period and transient StoreKit failures.
- Improved keyboard focus and screen-reader status announcements in purchase and reset dialogs.
- Restricted StoreKit purchase commands to the Mac App Store build.

This release did not change the Free/Pro feature model, privacy behaviour, or minimum macOS version.

## Public launch — August 10, 2026

FlipClock Display became publicly available on the Mac App Store for Apple silicon Macs running macOS 13 or later.

The Free experience includes the complete primary-display clock. Pro is available as a Yearly subscription, with a 3-day free trial for eligible new subscribers, or as a one-time Lifetime purchase. Purchases and trial eligibility are managed by Apple.

[View FlipClock Display on the Mac App Store](https://apps.apple.com/app/flipclock-display/id6759590290)
