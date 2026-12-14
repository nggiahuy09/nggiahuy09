<h1 align="center">Nguyen Gia Huy</h1>

<p align="center">
  <strong>Mobile Developer</strong> &nbsp;·&nbsp; Flutter &amp; Dart &nbsp;·&nbsp; Ho Chi Minh City, Vietnam
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nggiahuy09/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-D97757?style=flat-square&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="mailto:nggiahuy09@gmail.com"><img alt="nggiahuy09@gmail.com" src="https://img.shields.io/badge/nggiahuy09%40gmail.com-54534F?style=flat-square&amp;logo=gmail&amp;logoColor=white" /></a>
  <a href="https://github.com/nggiahuy09"><img alt="GitHub @nggiahuy09" src="https://img.shields.io/badge/%40nggiahuy09-262624?style=flat-square&amp;logo=github&amp;logoColor=white" /></a>
</p>

I've been building Flutter apps since 2024, mostly for corporate travel and payments.
I like figuring out what the **Retry** button should do when a payment goes through
but the phone never gets a response.

## Experience

### UTS · Universal Travel Solutions Network

**Mobile Developer** &nbsp;·&nbsp; Mar 2025 – Present

I build **Xperise** for employees booking business trips and **XPay** for merchants and
drivers collecting payments. I take features from the first Figma designs through release.

I built a network logging service for both apps and set up **Grafana** on our own
infrastructure. When a payment fails, I can follow the checkout steps alongside API
response times and status codes, then check whether the issue is specific to a device
model or app version.

#### Xperise · Corporate travel and expenses

`Flutter` `BLoC` `GraphQL` `Drift` `Firebase` `P2C2P`

- Built a **multi-destination trip planner** for hotel bookings and car rentals. Employees can split costs across cost centers and check company policy before submitting a trip.
- Blocked overlapping hotel bookings at approval time. If a room rate changes while a request is pending, the final approver sees the new price before paying.
- Added mileage claims and an expense review screen with totals by currency, budget details, and approval history.
- Integrated P2C2P checkout and OTP verification for flights and hotels. Safer retries and payment reconciliation helped reduce **payment failures by about 20%**.

#### XPay · Merchant payments and ride dispatch

`Flutter` `BLoC` `Dio` `GoRouter` `Kotlin` `NFC`

- Built both sides of **corporate wallet payments**. The driver shows a QR code in XPay. The passenger scans it in Xperise, checks the fare, and confirms payment.
- Added card payments by NFC tap, QR scan, or manual entry, plus refunds and session expiry handling. For rate limits, the app retries once if the server's `Retry-After` delay is three seconds or less.
- Made ride alerts visible when drivers leave the map screen. If a driver misses a request, I can check the logs for GPS status and notification permissions at the time.

#### [XPay Payment SDK](https://github.com/nggiahuy09/xpay-payment-sdk) · Partner checkout

- Built a Flutter checkout SDK and packaged it as an **Android AAR** and a **Swift package** for iOS. It supports five card entry methods, including one-time codes and linked cards. The SDK handles OTP or PIN verification and returns one result to the host app.
- To prevent duplicate charges, the SDK reuses the idempotency key when it resends the same request after a timeout. A new NFC tap or a fresh attempt after a decline gets a new key.

#### XPAY Card Kit · Android NFC tooling

- Built an Android app for staff to personalize MIFARE Classic 1K cards. Scanning the printed QR code first cuts the process from **two NFC taps to one**.
- Connected Flutter to the Kotlin NFC code through platform channels. The app checks the chip ID before writing, reads the data back to verify it, and flags partially written cards so staff can set them aside.

### Vi Dieu Technology

**Mobile Developer Intern** &nbsp;·&nbsp; Jun 2024 – Feb 2025

- Built Flutter features for Android and iOS and reduced unnecessary widget rebuilds on low-end phones.
- Integrated Google Maps, including markers, location permissions, and local storage.
- Added analytics events, tested release builds with QA, and helped submit updates to the App Store and Google Play.

## How I use AI

I use **Claude Design** to create and maintain the design system. When I handle product
design myself, I map out the business workflow and sketch the screens there, then build a
clickable prototype in **Claude Artifacts**. Walking through it helps me spot awkward
steps before I write any Flutter code.

In **Claude Code**, I use project-specific skills to review pull requests, spot regressions,
and draft release notes. On payment changes, I check for cases where the code treats a
timeout as a decline. The first charge may already have gone through.

I also use Claude to document business rules and design decisions. When the code changes,
I update those notes so the team can see what changed and why.

I connected Claude Code to a **local MCP server** for task management. When I'm away from
my desk, I can check on a task in Claude and pick up where I left off on another device.

## Tech stack

| Area              | Technologies                                                       |
| ----------------- | ------------------------------------------------------------------ |
| **Mobile**        | Flutter, Dart, BLoC, GoRouter, Clean Architecture                  |
| **Data**          | GraphQL, REST, Dio, SQLite, Drift, Firebase                        |
| **Native**        | Kotlin, Swift, SwiftUI, NFC, Flutter platform channels             |
| **Observability** | Self-hosted Grafana, API logs, business events, device diagnostics |
| **Delivery**      | GitHub Actions, Fastlane, App Store Connect, Google Play Console   |

## Side projects

| Project                                                      | What I built                                                                                                                 | Stack           |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------- | --------------- |
| [**ngh09_ui_kit**][kit]                                      | A Material 3 component library with shared design tokens.                                                                    | Flutter · Dart  |
| [**popomomo**][pomodoro]                                     | A Pomodoro timer with focus stats, a calendar, and a yearly heatmap.                                                         | Flutter · BLoC  |
| [**keyboard_shop**][store] · [Admin][admin]                  | A keyboard storefront and a companion app for managing the catalog.                                                          | Dart · Firebase |
| [**IncomeApp**][income] · [**currency_convertor**][currency] | An income tracker with local storage and a currency converter that fetches rates with `async/await`. [Learning notes][swift] | Swift · SwiftUI |

<details>
<summary><strong>Why I built ngh09_ui_kit</strong></summary>

I used to start every Flutter project by copying the last project's theme file and getting
something slightly wrong. Now the kit keeps colors, spacing, corner radii, and text styles
in one place. Widgets use helpers like `context.colors` and `context.spacing`, so I can
change the theme without hunting through widgets for hex codes.

The [kit][kit] is MIT-licensed. You can try it in `example/` and see what's next in `PLAN.md`.

</details>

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
