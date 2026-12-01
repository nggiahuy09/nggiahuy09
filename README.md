<h1 align="center">Nguyen Gia Huy</h1>

<!--
  Drop your pixel art here. Commit the image into this repo (e.g. assets/avatar.png)
  and uncomment the block below.

<p align="center">
  <img alt="" src="assets/avatar.png" width="120" />
</p>
-->

<p align="center">
  Mobile Developer &middot; Flutter &amp; Dart &middot; Ho Chi Minh City
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/nggiahuy09/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-D97757?style=flat-square&logo=linkedin&logoColor=F0EEE6" />
  </a>
  <a href="mailto:nggiahuy09@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/Email-8C8B86?style=flat-square&logo=gmail&logoColor=F0EEE6" />
  </a>
</p>

<p align="center">
  <sub>Two years of production Flutter across corporate travel and merchant payments.<br />
  I like the tedious parts: safe payment retries, traceable incidents, the missing 400ms.</sub>
</p>

---

## Work

### Xperise &nbsp;·&nbsp; corporate travel &amp; expense

<sub>`Flutter` `BLoC` `GraphQL` `Drift` `Firebase` `P2C2P`</sub>

- Own trip planning, hotel booking, approval and expense modules end to end, Figma handoff to release
- Multi-destination trips, car rental, cost-center allocation, policy checks, per-km claims
- Built the P2C2P payment and OTP flow — retries, idempotency, reconciliation. Payment failures down ~20%

### XPay &nbsp;·&nbsp; merchant payment suite

<sub>`Flutter` `BLoC` `Dio` `NFC` `GoRouter`</sub>

- Card payments across manual PAN entry, QR scan and contactless NFC tap
- Idempotency keys, refunds, rate-limit retry handling, session-expiry enforcement
- Companion Android tool that personalizes contactless cards over NFC via platform channels, with non-destructive diagnostics for cards already in the field
- **[xpay-payment-sdk](https://github.com/nggiahuy09/xpay-payment-sdk)** — drop-in checkout SDK for Flutter, also shipped as an Android AAR and an iOS Swift package. It owns the card step: NFC tap, QR scan, one-time code, manual entry or linked card, OTP / PIN verification, failure recovery and corporate-wallet collection, then hands the host app a single result

<sub>Both at <b>UTS &ndash; Universal Travel Solutions Network</b>, Mar 2025 &ndash; present. Mostly company code; the payment SDK is the public piece.</sub>

<details>
<summary><sub><b>Earlier</b> &nbsp;·&nbsp; Vi Dieu Technology, intern, Jun 2024 &ndash; Feb 2025</sub></summary>

<br />

- Flutter features for iOS and Android; widget-tree efficiency and low-end-device performance
- Google Maps SDK integration — markers, permissions and local persistence, each breaking differently per platform
- Analytics instrumentation, QA, release validation, App Store and Play submissions

</details>

---

## Side projects

| Project                                                                                                                               | Stack                 |                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------- | --------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **[ngh09_ui_kit](https://github.com/nggiahuy09/ngh09_ui_kit)**                                                                        | Dart · Flutter · MIT  | Material 3 UI kit and design system                                                                                                                          |
| **[popomomo](https://github.com/nggiahuy09/popomomo)**                                                                                | Dart · Flutter · Bloc | Pomodoro timer with focus stats, calendar and a year heatmap                                                                                                 |
| **[keyboard_shop](https://github.com/nggiahuy09/keyboard_shop)** + **[admin](https://github.com/nggiahuy09/keyboard_shop_admin)**     | Dart · Firebase       | Keyboard store app and its catalog admin                                                                                                                     |
| **[IncomeApp](https://github.com/nggiahuy09/IncomeApp)** + **[currency_convertor](https://github.com/nggiahuy09/currency_convertor)** | Swift · SwiftUI       | Learning native iOS: local storage, then `async/await` networking. Log in **[swift_learning_journey](https://github.com/nggiahuy09/swift_learning_journey)** |

<details>
<summary><sub>More on <b>ngh09_ui_kit</b></sub></summary>

<br />

Colors, spacing, radii and text styles live in one token layer. Widgets read them through
`context.colors`, `context.spacing` and friends, so changing a theme means editing one file
instead of hunting for hex codes.

I started it because every project I opened began by copying the theme file from the last one
and getting it slightly wrong. Runnable example in `example/`, roadmap in `PLAN.md`.

</details>

---

## Tools

<table>
<tr>
<td><sub><b>Core</b></sub></td>
<td>
  <img alt="Flutter" src="https://img.shields.io/badge/Flutter-D97757?style=flat-square&logo=flutter&logoColor=F0EEE6" />
  <img alt="Dart" src="https://img.shields.io/badge/Dart-D97757?style=flat-square&logo=dart&logoColor=F0EEE6" />
  <img alt="BLoC" src="https://img.shields.io/badge/BLoC-D97757?style=flat-square&logoColor=F0EEE6" />
  <img alt="Clean Architecture" src="https://img.shields.io/badge/Clean%20Architecture-D97757?style=flat-square&logoColor=F0EEE6" />
</td>
</tr>
<tr>
<td><sub><b>Data</b></sub></td>
<td>
  <img alt="GraphQL" src="https://img.shields.io/badge/GraphQL-8C8B86?style=flat-square&logo=graphql&logoColor=F0EEE6" />
  <img alt="REST" src="https://img.shields.io/badge/REST%20%2F%20Dio-8C8B86?style=flat-square&logoColor=F0EEE6" />
  <img alt="Drift" src="https://img.shields.io/badge/SQLite%20%2F%20Drift-8C8B86?style=flat-square&logo=sqlite&logoColor=F0EEE6" />
  <img alt="Firebase" src="https://img.shields.io/badge/Firebase-8C8B86?style=flat-square&logo=firebase&logoColor=F0EEE6" />
</td>
</tr>
<tr>
<td><sub><b>Native</b></sub></td>
<td>
  <img alt="Swift" src="https://img.shields.io/badge/Swift-8C8B86?style=flat-square&logo=swift&logoColor=F0EEE6" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-8C8B86?style=flat-square&logo=kotlin&logoColor=F0EEE6" />
  <img alt="NFC" src="https://img.shields.io/badge/NFC-8C8B86?style=flat-square&logoColor=F0EEE6" />
  <img alt="Platform Channels" src="https://img.shields.io/badge/Platform%20Channels-8C8B86?style=flat-square&logoColor=F0EEE6" />
</td>
</tr>
<tr>
<td><sub><b>Delivery</b></sub></td>
<td>
  <img alt="GitHub Actions" src="https://img.shields.io/badge/GitHub%20Actions-8C8B86?style=flat-square&logo=githubactions&logoColor=F0EEE6" />
  <img alt="Fastlane" src="https://img.shields.io/badge/Fastlane-8C8B86?style=flat-square&logo=fastlane&logoColor=F0EEE6" />
  <img alt="App Store Connect" src="https://img.shields.io/badge/App%20Store%20Connect-8C8B86?style=flat-square&logo=appstore&logoColor=F0EEE6" />
  <img alt="Play Console" src="https://img.shields.io/badge/Play%20Console-8C8B86?style=flat-square&logo=googleplay&logoColor=F0EEE6" />
</td>
</tr>
</table>

---

## Education

**VNUHCM &ndash; University of Science** &nbsp;·&nbsp; BSc Software Engineering, 2021&ndash;2025 &nbsp;·&nbsp; GPA 3.56 / 4.00

---

## Reach me

<p>
  <a href="https://www.linkedin.com/in/nggiahuy09/">
    <img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-D97757?style=flat-square&logo=linkedin&logoColor=F0EEE6" />
  </a>
  <a href="mailto:nggiahuy09@gmail.com">
    <img alt="Email" src="https://img.shields.io/badge/nggiahuy09@gmail.com-8C8B86?style=flat-square&logo=gmail&logoColor=F0EEE6" />
  </a>
  <a href="https://github.com/nggiahuy09">
    <img alt="GitHub" src="https://img.shields.io/badge/@nggiahuy09-262624?style=flat-square&logo=github&logoColor=F0EEE6" />
  </a>
</p>
