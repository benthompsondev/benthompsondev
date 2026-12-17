# Portfolio map

[GitHub profile](https://github.com/benthompsondev) · [Website](https://benthompsondev.github.io/) · [PowerShell script index](https://github.com/benthompsondev/enterprise-powershell-systems/blob/main/docs/script-index.md)

## Public repo index

[UsageLoop](#usageloop) · [CloakScan](#cloakscan) · [SignalSpace Finance](#signalspace-finance) · [Enterprise PowerShell Systems](#enterprise-powershell-systems) · [Wedding 50/50 Draw](#wedding-5050-draw) · [Web and teaching](#web-and-teaching)

## UsageLoop

[Try the timeline](https://benthompsondev.github.io/usageloop/#timeline) · [Windows and Linux downloads](https://benthompsondev.github.io/usageloop/#download) · [Source](https://github.com/benthompsondev/usageloop) · [Tests](https://github.com/benthompsondev/usageloop/tree/main/tests) · [Actions](https://github.com/benthompsondev/usageloop/actions)

If my first Codex request goes out at 6 AM, I can sit down at 9 AM with a reset due around 11 AM instead of 2 PM. A weekly routine can start the next eligible five-hour window after each reset, then pause overnight. Each start is a real request against my allowance. UsageLoop needs to be running on an awake computer.

[![UsageLoop weekly schedule with 6 AM weekdays, 9 AM weekends and an overnight pause](../images/weekly.png)](https://github.com/benthompsondev/usageloop/blob/main/docs/guide.md#set-your-weekly-routine)

[When does the five-hour window start?](https://benthompsondev.github.io/usageloop/codex-five-hour-window.html) explains how to check your own account.

The interesting part was deciding **when to do nothing**. The PySide6 desktop app and Python CLI use the local Codex app-server. UsageLoop checks the reported window and weekly limit before sending. If it can't tell whether a request went through, it won't blindly send another.

- [Shared ChatGPT and Codex usage](https://benthompsondev.github.io/usageloop/chatgpt-codex-shared-usage.html) explains which activity can draw from the same allowance. Scheduling goes through Codex. Weekly-only plans have no five-hour window to start.
- [Dashboard and history](https://github.com/benthompsondev/usageloop/blob/main/docs/gallery.md) show reset countdowns, usage trends and forecasts. You can also track [banked resets](https://benthompsondev.github.io/usageloop/banked-resets.html) and set expiry reminders.
- [Antigravity](https://benthompsondev.github.io/usageloop/antigravity-usage.html) and [Claude](https://github.com/benthompsondev/usageloop/blob/main/docs/guide.md#claude-subscription) are off by default. Gemini scheduling is optional on Windows. The public release tracks Claude usage only.

## CloakScan

[Browser demo](https://benthompsondev.github.io/cloakscan/) · [Windows and Linux downloads](https://github.com/benthompsondev/cloakscan/releases/latest) · [Source](https://github.com/benthompsondev/cloakscan) · [Screenshots](https://github.com/benthompsondev/cloakscan/tree/main/docs/screenshots) · [Actions](https://github.com/benthompsondev/cloakscan/actions)

I used this to get my PowerShell work ready to share. Try the sample and compare Safe-share with Portfolio-code. A placeholder is fine in a log, but once you replace half the names in a script, it's hard to tell what the script does. Portfolio-code lets you map those names to readable ones.

Scanning runs on your device. Review the output before sharing it. [What the scanner can miss](https://github.com/benthompsondev/cloakscan/blob/main/SECURITY.md).

## SignalSpace Finance

[Product tour](https://benthompsondev.github.io/ledger-local-finance/) · [Windows beta](https://github.com/benthompsondev/ledger-local-finance/releases/latest) · [Source](https://github.com/benthompsondev/ledger-local-finance) · [Setup](https://github.com/benthompsondev/ledger-local-finance/blob/main/docs/GETTING_STARTED.md) · [Actions](https://github.com/benthompsondev/ledger-local-finance/actions)

If I buy groceries on a credit card and pay the bill from chequing, I only bought groceries once. SignalSpace separates card payments and transfers from spending, and flags ambiguous statement imports instead of guessing.

The Windows installer includes a React and TypeScript interface, a Rust/Tauri shell and a Python engine that does the math. Each profile has its own local SQLite database. [Optional AI features](https://github.com/benthompsondev/ledger-local-finance/blob/main/SECURITY.md) are read-only and off by default.

## Enterprise PowerShell Systems

[Repository](https://github.com/benthompsondev/enterprise-powershell-systems) · [Script index](https://github.com/benthompsondev/enterprise-powershell-systems/blob/main/docs/script-index.md) · [Reviewer guide](https://github.com/benthompsondev/enterprise-powershell-systems/blob/main/docs/reviewer-guide.md) · [Demo checks](https://github.com/benthompsondev/enterprise-powershell-systems/actions)

These demos use fake records and local files. They cover automation I wrote, migrations I supported and scripts I reviewed for other teams.

- [Learner onboarding](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-healthcare-systems/learner-onboarding-automation) takes an intake file through validation, account planning and handoff.
- [Password remediation](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-healthcare-systems/password-remediation-workflow) keeps state between runs and rechecks accounts before following up.
- [Workstation replacements](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-endpoint-systems/workstation-migration-state-toolkit) and [browser migration](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-endpoint-systems/browser-bookmark-migration) cover what to capture, restore and verify.
- [Exchange migration support](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-messaging-systems/o365-migration-readiness-toolkit) includes the checks behind my [shared mailbox case study](https://benthompsondev.github.io/shared-mailbox-migration-readiness/).
- [Identity migration](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-identity-systems/workforce-platform-identity-migration) and [code review examples](https://github.com/benthompsondev/enterprise-powershell-systems/tree/main/enterprise-support-systems/enterprise-support-and-code-review-utilities) cover messy source data and explaining a fix to the next person.

## Wedding 50/50 Draw

[Event page](https://benthompsondev.github.io/wedding-50-50/) · [Source](https://github.com/benthompsondev/wedding-50-50) · [Tests and deployment](https://github.com/benthompsondev/wedding-50-50/actions)

The draw has closed. I built the React and TypeScript site for our wedding fundraiser. Google Apps Script handled email and kept the entry list in a private Sheet. The public page showed totals. We checked payments manually and printed a slip for each confirmed entry for the physical draw.

## Web and teaching

- [This profile](https://github.com/benthompsondev/benthompsondev) and [my personal site](https://github.com/benthompsondev/benthompsondev.github.io) share the same Cambridge riverfront. The site is plain HTML and CSS on GitHub Pages.
- [Python teaching exercises](https://github.com/benthompsondev/comp10001-python-teaching-exercises) are from my time helping students learn Python at Mohawk College.
- [AI coding labs](https://github.com/benthompsondev/ai-coding-labs) includes a [course chatbot fix](https://github.com/benthompsondev/ragchatbot-course-fix). I traced a failing query through an outdated model ID and a broken tool loop.

The teaching and course repositories are archived. I've left out upstream forks I didn't build.
