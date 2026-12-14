<p align="right">
  <a href="./README.vi.md" title="Xem bản tiếng Việt"><img alt="Tiếng Việt" src="https://img.shields.io/badge/VI-Ti%E1%BA%BFng%20Vi%E1%BB%87t-D97757?style=flat-square&amp;labelColor=262624" /></a>
</p>

<h1 align="center">Nguyen Gia Huy</h1>

<p align="center">
  <strong>Mobile Developer</strong> &nbsp;·&nbsp; Flutter &amp; Dart &nbsp;·&nbsp; Ho Chi Minh City, Vietnam
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nggiahuy09/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-D97757?style=flat-square&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="mailto:nggiahuy09@gmail.com"><img alt="nggiahuy09@gmail.com" src="https://img.shields.io/badge/nggiahuy09%40gmail.com-54534F?style=flat-square&amp;logo=gmail&amp;logoColor=white" /></a>
  <a href="https://github.com/nggiahuy09"><img alt="GitHub @nggiahuy09" src="https://img.shields.io/badge/%40nggiahuy09-262624?style=flat-square&amp;logo=github&amp;logoColor=white" /></a>
</p>

## Experience

### UTS · Universal Travel Solutions Network

**Mobile Developer** &nbsp;·&nbsp; Mar 2025 – Present

- Own Flutter features across Xperise and XPay from product design through release.
- Built network logging for both apps and deployed **Grafana** to trace API failures, business events, and device issues.

#### Xperise · Corporate travel and expenses

- Integrated P2C2P checkout and OTP verification. Safe retries and reconciliation helped cut **payment failures by about 20%**.
- Built multi-destination trip planning, hotel booking, and car rental with policy checks and cost center allocation.
- Implemented booking approvals, mileage claims, and multi-currency expense reviews.
- Blocked overlapping hotel bookings and flagged room rate changes before final approval.
- Added location search, fare quotes, and advance ride scheduling.

#### XPay · Merchant payments and ride dispatch

- Implemented card payments via NFC, QR, and manual entry, plus refunds and rate-limit handling.
- Built QR payments for corporate wallets across XPay and Xperise.
- Automated access token renewal while the app is in the foreground.
- Added driver availability controls, route estimates, and a Google Maps shortcut to the dispatch map.
- Added ride alerts and logged GPS status and notification permissions to diagnose missed requests.

#### [XPay Payment SDK](https://github.com/nggiahuy09/xpay-payment-sdk) · Partner checkout

- Built a Flutter checkout SDK with five card entry methods, OTP or PIN verification, and idempotent retries.
- Added a checkout status check to skip payment for paid, closed, or cancelled rides.
- Implemented automatic session renewal and recovery for failed payments, including escalation to XPay support.
- Packaged the SDK as an **Android AAR** and a **Swift package** for iOS.

#### XPAY Card Kit · Android NFC

- Built a MIFARE Classic 1K card personalization app using Flutter, Kotlin, and platform channels.
- Reduced NFC taps **from two to one** with QR scanning. Added chip ID checks and write verification.
- Wrote regression tests for card swaps, partial writes, and data mismatches.
- Automated Flutter analysis, tests, and signed APK builds for staging and production with GitHub Actions.

### Vi Dieu Technology

**Mobile Developer Intern** &nbsp;·&nbsp; Jun 2024 – Feb 2025

- Integrated Google Maps and reduced Flutter widget rebuilds on low-end devices.
- Added analytics and supported QA, App Store submissions, and Google Play releases.

## How I use AI

- **Claude Design** — Build and maintain the design system, map business workflows, and design screens.
- **Claude Artifacts** — Prototype interactions and refine UX before Flutter development.
- **Claude Code** — Review pull requests, check for regressions, and draft release notes with project-specific skills.
- **Task management** — Connect Claude Code to a local MCP server and resume work across devices.
- **Documentation** — Keep business rules and design decisions in sync with code changes using Claude.

## Tech stack

| Area              | Technologies                                                       |
| ----------------- | ------------------------------------------------------------------ |
| **Mobile**        | Flutter, Dart, BLoC, GoRouter, Clean Architecture                  |
| **Data**          | GraphQL, REST, Dio, SQLite, Drift, Firebase                        |
| **Native**        | Kotlin, Swift, SwiftUI, NFC, Flutter platform channels             |
| **Observability** | Self-hosted Grafana, API logs, business events, device diagnostics |
| **Delivery**      | GitHub Actions, Fastlane, App Store Connect, Google Play Console   |

## Side projects

| Project                                                      | Focus                                                                     | Stack           |
| ------------------------------------------------------------ | ------------------------------------------------------------------------- | --------------- |
| [**ngh09_ui_kit**][kit]                                      | Material 3 components and shared design tokens · MIT                      | Flutter · Dart  |
| [**popomomo**][pomodoro]                                     | Pomodoro timer, focus stats, and yearly heatmap                           | Flutter · BLoC  |
| [**keyboard_shop**][store] · [Admin][admin]                  | Keyboard store and catalog management                                     | Dart · Firebase |
| [**IncomeApp**][income] · [**currency_convertor**][currency] | Local storage and currency conversion with `async/await` · [Notes][swift] | Swift · SwiftUI |

## Education

**VNUHCM – University of Science** &nbsp;·&nbsp; 2021–2025<br />
BSc in Software Engineering &nbsp;·&nbsp; GPA **3.56 / 4.00**

[kit]: https://github.com/nggiahuy09/ngh09_ui_kit
[pomodoro]: https://github.com/nggiahuy09/popomomo
[store]: https://github.com/nggiahuy09/keyboard_shop
[admin]: https://github.com/nggiahuy09/keyboard_shop_admin
[income]: https://github.com/nggiahuy09/IncomeApp
[currency]: https://github.com/nggiahuy09/currency_convertor
[swift]: https://github.com/nggiahuy09/swift_learning_journey
