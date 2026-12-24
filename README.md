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

Once its end time has passed, a shift asks for a one-tap confirmation: **Yes** (done) or **No** (not worked). If the times were different, you tap the shift to correct it. The summary then shows, for each job and in total, the hours worked, the hours still to do, the gross pay and an estimated net based on the tax rate you set for each job. The gross is a forecast for the month: it counts the shifts done and those still planned. A shift that has ended but is not yet confirmed stays in "To confirm" and is not in the gross; once the month is over and confirmed, the gross is what you earned.

![Monthly summary with hours, gross and estimated net per job](./docs/assets/en/summary-desktop.png)

### Hand the numbers to your accountant

Download the month as a CSV, in the format spreadsheets set to Italian expect (semicolon and decimal comma) or in the international one, or print it as a PDF, for all jobs or one job at a time, to attach to an invoice.

![Printable month for the invoice](./docs/assets/en/print-desktop.png)

### Pay the way you are paid

Hourly rate, a fixed amount per shift, or an amount per service: each job has its own pay model, in euro or Polish zloty. Totals in different currencies stay separate.

You can set different rates for night hours, weekends and holidays (Italy or Poland): the rate of a band replaces the base rate. For employees there is the **Employee (salary)** model: normal shifts are included in the salary and overtime is paid separately, at its own rate.

<img src="./docs/assets/en/jobs-phone.png" alt="Jobs with hourly, per-shift and per-service pay" width="300">

### Works offline, on any device

Add a shift on the phone with no signal: it is saved on the device and synced as soon as the connection is back, and the same data appears on your computer. Add ShiftBook to the home screen to use it like an installed app.

## What ShiftBook does not do

- There are no recurring shifts and no copying of a shift: each shift is added by hand.
- Travel times are used only for conflict warnings between two consecutive shifts: they generate no reimbursement or pay for travel.
- There is no time zone change: a new shift takes the time zone of the device, an existing one keeps its own.
- You cannot add a password to an account created with Google.

The list is also in the [user guide](./docs/user-guide.md#15-what-shiftbook-does-not-do).

## Get started

1. Open [shiftbook-by-bonn.web.app](https://shiftbook-by-bonn.web.app) and create an account with your email or Google.
2. Create your first job: name, colour, place and pay.
3. Add your shifts, then open the Summary at the end of the month.

The [user guide](./docs/user-guide.md) explains every screen step by step.

## Use it with an AI assistant (MCP)

Optional, for people who already use an AI assistant such as Claude Code or Claude Desktop. A small program on your computer lets the assistant read your jobs and shifts, answer questions like "how many shifts do I have in March?" and add the shifts of a calendar you give it. Before writing anything it shows you a preview (what it would add, what is already there, overlaps) and waits for your confirmation.

It needs Node.js 20 or later, Linux or macOS (on Windows, inside WSL, the Linux environment that Windows can run inside itself) and a ShiftBook account with email and password, with the email verified. An account created with Google is not enough: the app does not let you add a password. If you start from scratch on a Mac, the guide explains how to open the Terminal and install Node.js.

Unlike a connector that only reads, this one writes into your account: it adds shifts, marks past shifts as done or not worked, and writes shift notes. It never deletes shifts and never changes jobs or settings. Keep the assistant's confirmation on for those actions. The setup stores your password in a file on your computer, so anyone who can read that file can sign in to your account. There is no server in between: the program talks directly to Firebase, under the same security rules as the app. A safety limit of 100 writes and 600 previewed shifts per hour stops an assistant that loops.

Installation, setup and examples are in the [user guide, chapter 17](./docs/user-guide.md#17-shiftbook-and-ai-assistants-mcp).

## Your data

Your shifts and earnings are visible to you only: there is no admin panel and no analytics or advertising. Data is stored on Google Firebase in the European region. From the profile you can download all your data as a JSON file or delete your account and everything in it. Details in [SECURITY.md](./SECURITY.md).

## Languages

English, Italian and Polish, with a light and a dark theme. You choose the language on the sign-in screen or in the Profile: after you sign in, the one saved in your account applies.

## Security

For an error in the app or a question, write to andreabonacci95@protonmail.com. To report a vulnerability, see [SECURITY.md](./SECURITY.md).

## License

Released under the Apache License 2.0. See [LICENSE](./LICENSE).

## Support the project

ShiftBook is free to use. If it helps you and you want to give something back, you can leave a tip via PayPal. The amount is up to you and it is entirely optional.

<div align="center">

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

You can also give this repository a star on GitHub: it helps other freelancers find it.
