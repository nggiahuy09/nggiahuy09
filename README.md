<h1 align="center">Nguyen Gia Huy</h1>

<p align="center">
  <strong>Mobile Developer</strong> &nbsp;·&nbsp; Flutter &amp; Dart &nbsp;·&nbsp; Ho Chi Minh City, Vietnam
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nggiahuy09/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-D97757?style=flat-square&amp;logo=linkedin&amp;logoColor=white" /></a>
  <a href="mailto:nggiahuy09@gmail.com"><img alt="nggiahuy09@gmail.com" src="https://img.shields.io/badge/nggiahuy09%40gmail.com-54534F?style=flat-square&amp;logo=gmail&amp;logoColor=white" /></a>
  <a href="https://github.com/nggiahuy09"><img alt="GitHub @nggiahuy09" src="https://img.shields.io/badge/%40nggiahuy09-262624?style=flat-square&amp;logo=github&amp;logoColor=white" /></a>
</p>

I've spent the past two years building Flutter apps for corporate travel and merchant payments.
One of my favorite problems is making **Retry** safe when a payment goes through but the
phone loses its connection before the response arrives.

## Experience

### UTS · Universal Travel Solutions Network

**Mobile Developer** &nbsp;·&nbsp; Mar 2025 – Present

I work on both sides of a business trip, from the employee's travel request in Xperise to the
driver collecting the fare in XPay. I take features from Figma handoff through release.

I built a network logging service for **Xperise and XPay** and deployed **Grafana** to
investigate production issues. I compare API response times and status codes with business
events, device details, and app versions to trace failed payments and missed ride requests.

#### Xperise · Corporate travel and expenses

`Flutter` `BLoC` `GraphQL` `Drift` `Firebase` `P2C2P`

- **Trip planning.** Built multi-destination itineraries with hotel bookings and car rentals. Travelers can split costs across cost centers and check company policy before submitting a trip.
- **Approvals.** Added checks that block overlapping hotel bookings and show the final approver any room rate changes before payment.
- **Expenses.** Built mileage claims and gave approvers a breakdown of expenses by currency, along with the applicable policy, budget, and approval history.
- **Payments.** Integrated P2C2P checkout and OTP verification for flight and hotel bookings. Adding safe retries and reconciling payment status helped cut **payment failures by about 20%**.

#### XPay · Merchant payments and ride dispatch

`Flutter` `BLoC` `Dio` `GoRouter` `Kotlin` `NFC`

- **Merchant checkout.** Added refunds and card payments by NFC tap, QR scan, or manual entry. Handled expired sessions and used `Retry-After` to retry a rate-limited request at most once.
- **Corporate wallet.** Implemented both ends of the payment flow. The driver displays a QR code in XPay, and the rider scans it in Xperise to review the fare and confirm payment.
- **Ride dispatch.** Added incoming ride alerts outside the map screen and logged GPS availability and app permissions to help diagnose missed requests.

#### [XPay Payment SDK](https://github.com/nggiahuy09/xpay-payment-sdk) · Partner checkout

- Built a Flutter checkout SDK and packaged it as an **Android AAR** and an **iOS Swift package**. It supports five ways to pay by card, including one-time codes and linked cards, handles OTP or PIN verification, and returns a single result to the host app.
- Designed the retry logic to prevent duplicate charges. After a timeout, the SDK reuses the same idempotency key for the same card. After a confirmed decline, the next attempt gets a new key.

#### XPAY Card Kit · Android NFC tooling

- Connected Flutter to Android's NFC APIs through Kotlin platform channels to personalize MIFARE Classic 1K cards. Scanning the printed QR code first reduces **two NFC taps to one**.
- Added a chip ID check to catch card swaps before writing. The app reads the data back before confirming success and flags partially written cards for staff to set aside.

### Vi Dieu Technology

**Mobile Developer Intern** &nbsp;·&nbsp; Jun 2024 – Feb 2025

- Built Flutter features for Android and iOS and reduced unnecessary widget rebuilds on lower-end devices.
- Integrated Google Maps, including markers, location permissions, and local storage.
- Added analytics events, tested release builds with QA, and helped submit updates to the App Store and Google Play.

## Side projects

| Project | What I built | Stack |
| --- | --- | --- |
| [**ngh09_ui_kit**][kit] | A Material 3 component library with shared design tokens. | Flutter · Dart |
| [**popomomo**][pomodoro] | A Pomodoro timer with focus stats, a calendar, and a yearly heatmap. | Flutter · BLoC |
| [**keyboard_shop**][store] · [Admin][admin] | A keyboard storefront and a companion app for managing the catalog. | Dart · Firebase |
| [**IncomeApp**][income] · [**currency_convertor**][currency] | Two native iOS projects exploring local storage and `async/await` networking. [Learning notes][swift] | Swift · SwiftUI |

<details>
<summary><strong>Why I built ngh09_ui_kit</strong></summary>

I kept starting Flutter projects by copying the last project's theme file and getting it
slightly wrong. Now widgets read colors, spacing, radii, and typography from a shared set of
tokens through helpers like `context.colors` and `context.spacing`. I can change a theme in
one place without hunting through widgets for hex codes.

The [repository][kit] includes a runnable example in `example/` and a roadmap in `PLAN.md`. It's licensed under MIT.

</details>

## Tech stack

| Area | Technologies |
| --- | --- |
| **Mobile** | Flutter, Dart, BLoC, GoRouter, Clean Architecture |
| **Data** | GraphQL, REST, Dio, SQLite, Drift, Firebase |
| **Native** | Kotlin, Swift, SwiftUI, NFC, Flutter platform channels |
| **Observability** | Self-hosted Grafana, network and business event logging |
| **Delivery** | GitHub Actions, Fastlane, App Store Connect, Google Play Console |

### How I use AI

I take on responsibilities that typically sit with a product team. I use **Claude Design**
and **Claude Artifacts** to define business workflows, design user interfaces, and refine
the user experience through interactive prototypes before building features in Flutter.

I connected **Claude Code** to a **local MCP server** to manage tasks from my development
environment. I also use project-specific skills to review pull requests, catch regressions,
and draft release notes. When reviewing payment changes, I check how the code handles
timeouts and retries.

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
