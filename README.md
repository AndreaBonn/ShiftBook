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

Freelancers and self-employed workers who split their week between different clients and places: a clinic in the morning, a hospital shift, a few hours of telemedicine from home, home visits paid per service. It fits any work paid by the hour, by the piece or by the shift, from a bar to translations. ShiftBook takes the place of the spreadsheet where those hours usually end up.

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

Download the month as a CSV, in the format spreadsheets set to Italian or Polish expect (semicolon and decimal comma) or in the international one, or print it as a PDF, for all jobs or one job at a time, to attach to an invoice.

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

## Your data

Your shifts and earnings are visible to you only: there is no admin panel and no analytics or advertising. Data is stored on Google Firebase in the European region. From the profile you can download all your data as a JSON file or delete your account and everything in it. Details in [SECURITY.md](./SECURITY.md).

## Case study: ShiftBook and an AI assistant

For personal use, the author connected ShiftBook to a personal AI assistant through a small MCP server (the protocol an assistant uses to call external tools). The assistant reads a work schedule from a photo or a PDF and adds the shifts to the calendar. It is not a distributed or supported tool: this describes how it is built, not how to install it.

- **Preview first, then confirmation.** The assistant asks for a preview: shifts to add, duplicates already there, overlaps and travel conflicts. Nothing is written until the person confirms. If the data changed in the meantime, the server refuses to write and a new preview is needed.
- **One place that writes.** Every write goes through a single module, and a test in the suite fails if any other part of the code tries to write. The server adds shifts, marks past ones as done or not worked and writes notes; it never deletes and never changes jobs or settings.
- **The same rules as the app.** The server signs in with the person's own account and goes through the same database security rules, with no server in between. The password sits in a local file readable only by its owner.
- **A cap on writes.** At most 100 writes and 600 previewed shifts per hour, so an assistant that goes wrong and repeats itself in a loop stops there.
- **Text it reads is data.** Notes and job names may come from third-party documents: the server cleans them and flags them to the assistant as untrusted content.

## Languages

English, Italian and Polish, with a light and a dark theme. You choose the language on the sign-in screen or in the Profile: after you sign in, the one saved in your account applies.

## Contact and security

For an error in the app or a question, write to andreabonacci95@protonmail.com. To report a vulnerability, see [SECURITY.md](./SECURITY.md). The [privacy policy](https://shiftbook-by-bonn.web.app/privacy) can be read without an account.

## License

Released under the Apache License 2.0. See [LICENSE](./LICENSE).

## Support the project

ShiftBook is free to use. If it helps you and you want to give something back, you can leave a tip via PayPal. The amount is up to you and it is entirely optional.

<div align="center">

[![Donate with PayPal](https://img.shields.io/badge/Donate-PayPal-00457C?logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/AndreaBonacci19)

</div>

You can also give this repository a star on GitHub: it helps other freelancers find it.
