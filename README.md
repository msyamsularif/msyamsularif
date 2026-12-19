![Muhammad Syamsul Arif: Mobile apps. Useful agents.](assets/profile-field-notes.svg)

[**Portfolio ↗**](https://symlarif.my.id) · [**LinkedIn ↗**](https://linkedin.com/in/muhammad-syamsul-arif-300b911a0) · [**Email ↗**](mailto:syamsularif0904@gmail.com)

[Production work](#01--production-work) · [Selected projects](#02--selected-projects) · [Engineering principles](#03--engineering-principles) · [Writing](#04--writing) · [Toolkit](#05--toolkit)

## About me

I'm **Muhammad Syamsul Arif**, a mobile engineer in Indonesia. I build Flutter apps for Android and iOS and like working on features that have to hold up beyond the happy path: a shopper following a deep link, a live sale continuing while they browse, or several requests arriving just as a token expires. My open-source projects take the same approach to small, repetitive tasks: make the workflow useful, testable, and easy to take over.

## 01 / Production work

- **Maps and place selection.** Replaced an unmaintained dependency with a custom place picker and search flow. Moving the integration behind a service made it easier to control how the app calls the Maps APIs.
- **Live shopping.** Built the transition between full-screen video and an in-app mini player while keeping the WebView session alive. Shoppers could keep browsing without restarting the stream.
- **Release controls and diagnostics.** Consolidated feature-flag reads behind one entry point with caching. Added Crashlytics context to help diagnose failures that were otherwise hard to reproduce.

## 02 / Selected projects

### Mobile apps and shortcuts

- **[Tapt3 ↗](https://github.com/msyamsularif/Tapt3)** — Three taps on the back of an iPhone turn a payment screenshot into a Google Sheets row. The shortcut runs OCR; Apps Script parses the receipt and checks for duplicates before appending it.
- **[Airplane ↗](https://github.com/msyamsularif/airplane)** — A Flutter flight-booking project I adapted to practice TDD and Clean Architecture. Its layers separate presentation, booking logic, and data access.
- **[Fill-Sign ↗](https://github.com/msyamsularif/Fill-Sign)** — A Flutter prototype for saving a handwritten signature and applying it to selected PDF pages.

### AI and developer tooling

- **[Mobile AI Production Flow ↗](https://github.com/msyamsularif/mobile-ai-production-flow-plugin)** — A workflow plugin for working from a Jira ticket through planning, implementation, and validation. The workflow policy stops at a draft PR; review and merge stay with the engineer.
- **[Affiliate Threads Generator ↗](https://github.com/msyamsularif/affiliate-threads-generator)** — A Hermes Agent plugin that researches product candidates from Sheets and drafts Threads posts. The sheet records workflow state, and publishing waits for human approval.

## 03 / Engineering principles

- **Centralize shared behavior.** Put token refresh and feature-flag reads behind stable interfaces instead of repeating the logic in every feature.
- **Test transitions, not just outcomes.** Cover concurrent requests during token refresh and the move between full-screen video and the mini player, where timing and state tend to matter most.
- **Set a clear stopping point for automation.** A tool can prepare the next step. Publishing content or moving a draft toward merge stays a separate decision.

## 04 / Writing

**[Handling Token Refresh Race Condition in Flutter ↗](https://medium.com/%40syml.arif/handling-token-refresh-race-condition-in-flutter-how-to-use-completer-in-your-network-interceptors-e630773636ab)**  
A Flutter networking note on using a shared `Completer` in a Dio interceptor so concurrent requests can wait for one token refresh instead of starting their own.

## 05 / Toolkit

**Mobile:** Flutter, Dart, Android and iOS · **Networking:** Dio, REST, GraphQL  
**Delivery:** unit tests, CI/CD, Crashlytics · **Automation:** Python, MCP, Google Apps Script
