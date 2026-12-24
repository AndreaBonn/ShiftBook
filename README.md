**English** | [Italiano](./README.it.md)

<img src="./docs/assets/logo.png" alt="ShiftBook logo" width="96">

# ShiftBook

The shift calendar for people who work for several clients: every job in its own colour, a warning when two shifts collide or leave no time to get from one place to the next, and at the end of the month the hours and the pay, ready for the invoice.

**[Open the app](https://shiftbook-by-bonn.web.app)**: sign up with your email or Google account and use it on your phone or computer. No download from a store.

![License: Apache 2.0](https://img.shields.io/badge/license-Apache%202.0-blue)
![Web app](https://img.shields.io/badge/web%20app-installable-0b6e5f)
![Languages](https://img.shields.io/badge/languages-EN%20%7C%20IT%20%7C%20PL-555)
![Tests](https://img.shields.io/badge/tests-1961%20passed-brightgreen)
![Coverage](https://img.shields.io/badge/coverage-97%25-brightgreen)

![Week view with four jobs, a shift to confirm and a travel conflict](./docs/assets/en/calendar-week-desktop.png)

## Who it is for

Freelancers and self-employed workers who split their week between different clients and places: a clinic in the morning, a hospital shift, a few hours of telemedicine from home, home visits paid per service. ShiftBook takes the place of the spreadsheet where those hours usually end up.

## What you can do with it

### See the whole week at a glance

Each job has its own colour. The calendar has day, week and month views, and on a phone the week shows three days at a time. Tap or drag on an empty slot to add a shift, tap a shift to change it.

<p>
  <img src="./docs/assets/en/calendar-week-phone.png" alt="Three-day week on a phone" width="260">
  <img src="./docs/assets/en/day-agenda-phone.png" alt="Day agenda with a shift to confirm and one not worked" width="260">
</p>

### Get warned before you overbook

ShiftBook checks every shift against the others. It tells you when two shifts overlap and when the gap between them is shorter than the time you need to travel between the two places. You set the travel times once, per pair of places. The warning never blocks you: shift swaps and exceptions happen, and you can save anyway.

<img src="./docs/assets/en/shift-form-phone.png" alt="Shift form showing a travel time conflict" width="300">

### Close the month in a minute

Past shifts ask for a one-tap confirmation: done, not worked, or different times. The summary then shows, for each job and in total, the hours worked, the hours still planned, the gross pay and an estimated net based on the tax rate you set for each job.

![Monthly summary with hours, gross and estimated net per job](./docs/assets/en/summary-desktop.png)

### Hand the numbers to your accountant

Download the month as a CSV, in the format spreadsheets set to Italian expect (semicolon and decimal comma) or in the international one, or print it as a PDF, for all jobs or one job at a time, to attach to an invoice.

![Printable month for the invoice](./docs/assets/en/print-desktop.png)

### Pay the way you are paid

Hourly rate, a fixed amount per shift, or an amount per service: each job has its own pay model, in euro or Polish zloty. Totals in different currencies stay separate.

<img src="./docs/assets/en/jobs-phone.png" alt="Jobs with hourly, per-shift and per-service pay" width="300">

### Works offline, on any device

Add a shift on the phone with no signal: it is saved on the device and synced as soon as the connection is back, and the same data appears on your computer. Add ShiftBook to the home screen to use it like an installed app.

## Get started

1. Open [shiftbook-by-bonn.web.app](https://shiftbook-by-bonn.web.app) and create an account with your email or Google.
2. Create your first job: name, colour, place and pay.
3. Add your shifts, then open the Summary at the end of the month.

The [user guide](./docs/user-guide.md) explains every screen step by step.

## Use it with an AI assistant (MCP)

Optional, for people who already use an AI assistant such as Claude Code or Claude Desktop. A small program on your computer lets the assistant read your jobs and shifts, answer questions like "how many shifts do I have in March?" and add the shifts of a calendar you give it. Before writing anything it shows you a preview (what it would add, what is already there, overlaps) and waits for your confirmation.

It needs Node.js 20 or later, Linux or macOS (on Windows, inside WSL) and a ShiftBook account with email and password, with the email verified.

Unlike a connector that only reads, this one writes into your account: it adds shifts, marks past shifts as done or not worked, and writes shift notes. It never deletes shifts and never changes jobs or settings. Keep the assistant's confirmation on for those actions. The setup stores your password in a file on your computer, so anyone who can read that file can sign in to your account. There is no server in between: the program talks directly to Firebase, under the same security rules as the app. A safety limit of 100 writes and 600 previewed shifts per hour stops an assistant that loops.

Installation, setup and examples are in the [user guide, chapter 16](./docs/user-guide.md#16-shiftbook-and-ai-assistants-mcp).

## Your data

Your shifts and earnings are visible to you only: there is no admin panel and no analytics or advertising. Data is stored on Google Firebase in the European region. From the profile you can download all your data as a JSON file or delete your account and everything in it. Details in [SECURITY.md](./SECURITY.md).

## Languages

English, Italian and Polish, with a light and a dark theme.

## Security

To report a vulnerability, see [SECURITY.md](./SECURITY.md).

## License

Released under the Apache License 2.0. See [LICENSE](./LICENSE).

## Support the project

ShiftBook is free to use. If it helps you and you want to give something back, you can leave a tip via PayPal. The amount is up to you and it is entirely optional.

<div align="center">

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

You can also give this repository a star on GitHub: it helps other freelancers find it.
