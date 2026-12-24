**English** | [Italiano](./user-guide.it.md)

# ShiftBook user guide

How to use [ShiftBook](https://shiftbook-by-bonn.web.app), from the first sign-in to the monthly export. Each section is self-contained: jump to the one you need.

[Back to README](../README.md)

## Contents

1. [Before you start](#1-before-you-start)
2. [Create your account and sign in](#2-create-your-account-and-sign-in)
3. [Find your way around](#3-find-your-way-around)
4. [Create your jobs](#4-create-your-jobs)
5. [Set travel times](#5-set-travel-times)
6. [Add a shift](#6-add-a-shift)
7. [Confirm past shifts](#7-confirm-past-shifts)
8. [Read the calendar](#8-read-the-calendar)
9. [Conflict warnings](#9-conflict-warnings)
10. [The monthly summary](#10-the-monthly-summary)
11. [Export: CSV and PDF](#11-export-csv-and-pdf)
12. [Profile and settings](#12-profile-and-settings)
13. [Offline use and installing the app](#13-offline-use-and-installing-the-app)
14. [Your data: export and account deletion](#14-your-data-export-and-account-deletion)
15. [What ShiftBook does not do](#15-what-shiftbook-does-not-do)
16. [Troubleshooting](#16-troubleshooting)

## 1. Before you start

ShiftBook works with three ideas:

- a **job** is where you work and how you are paid: name, colour, place, rate;
- a **shift** is a block of time worked for one job: start, end, status;
- a **place** is where a job takes place. Between two places there is a **travel time**, used to warn you when two consecutive shifts are too close. **Home** is a place like any other: it is created when, in a job, you fill in **Time from home (min)**.

You create each job once, then pick it every time you add a shift. Hours and pay are calculated from the shifts.

A shift starts as **planned**. Once its end time has passed you confirm it as **Done** or **Not worked** ([section 7](#7-confirm-past-shifts)). The **gross** is the pay before taxes and contributions: in the summary it includes the shifts done and the planned shifts that have not ended yet ([section 10](#10-the-monthly-summary)).

## 2. Create your account and sign in

<img src="./assets/en/sign-in-phone.png" alt="Sign-in screen" width="280">

1. Open [shiftbook-by-bonn.web.app](https://shiftbook-by-bonn.web.app). At the top you can choose the language and switch between light and dark theme. The language you choose here applies to that device; after you sign in, the one saved in your account wins (see [section 12](#12-profile-and-settings)).
2. Choose how to sign in:
   - **Continue with Google**: no password to remember, the account is ready at once. The app does not let you add a password later to an account created with Google.
   - **Email and password**: open the **Create an account** tab, enter your email and a password of at least 6 characters, then press **Sign up**.
3. With email and password, ShiftBook sends you a verification link. Open it, go back to the app and press **I have verified**. Did not get it? Check the spam folder or press **Resend email**. Until you verify the email, ShiftBook saves no jobs or shifts.
4. Forgot your password? On the **Sign in** tab press **Forgot your password?**, enter your email and press **Send the link**.

On your first sign-in a short tutorial in 5 steps shows the main ideas. You can skip it and see it again later from the Profile (**Review the tutorial**).

## 3. Find your way around

| Section | What you find |
|---|---|
| **Today** | The shifts of the day, with the buttons to add and confirm them |
| **Calendar** | Day, week and month views of all your shifts |
| **Summary** | Hours and pay of the month, and the exports |
| **Jobs** | Your jobs, with their place and pay |
| **Travel** | Places and travel times between them |
| **Profile** | Account, language, theme, settings, your data |

On a computer all sections are in the bar at the top. On a phone the bar is at the bottom: **Travel** and **Profile** are under **More**.

Until you have a job and a shift, the **Start here** box on the **Today** page guides you through the two steps.

## 4. Create your jobs

<img src="./assets/en/jobs-phone.png" alt="Jobs page" width="280">

1. Open **Jobs** and press **New job** (or **Create your first job**).
2. Fill in **The job**:
   - **Name**, for example "Rossi Clinic";
   - **Colour**, from a palette of 8 colours chosen to stay readable;
   - **Location**: type the place, then pick it from the list or choose **Create "…"** to add a new one. Places are reused across jobs;
   - **Time from home (min)**: shown when the place is not your home. These are the minutes needed to get there from home; you can also change them later in Travel. Filling it in makes ShiftBook create the place **Home**, which you then find in Travel like the others. It matters only when a shift takes place at Home, for the warning between it and the shift before or after; it generates no reimbursement or pay ([section 5](#5-set-travel-times)). For a job you do from home, for example telemedicine, type **Home** in the **Location** field: no time from home is asked.
3. Fill in **The pay**:
   - **Pay model**:
     - **Hourly**: the rate is for one hour and each minute of the shift is paid in proportion;
     - **Per service**: the pay is the rate times the number of services you enter in the shift (the **Services** field). The length does not matter;
     - **Fixed per shift**: the same amount whatever the length;

     Paid per piece of work rather than by time (a translation, a delivery, a visit)? Use **Per service** if one shift can hold several pieces, or **Fixed per shift** if each shift is one piece. A shift always has a start and an end: give it the time you actually spent, which also keeps the conflict warnings meaningful;
     - **Employee (salary)**: for an employee contract, see [The employee model](#the-employee-model);
   - **Rate**, for example 25.50;
   - **Currency**: euro or Polish zloty;
   - **Estimated taxes and contributions (%)**: the part of your gross pay that goes to taxes, for example 22. It is only used to estimate the net;
   - optionally, the collapsible section **Night, weekend and holiday rates**: see [below](#night-weekend-and-holiday-rates).
4. Press **Save**. After your first job, ShiftBook offers to **Add the first shift** straight away.

To change a job press **Edit**. A job you no longer work for can be **archived**: it disappears from the choices for new shifts but stays in past months. Archived jobs are listed at the bottom of the page and can be **restored**.

### Night, weekend and holiday rates

If some hours are paid more, open the collapsible section **Night, weekend and holiday rates** in the job form. Under the title is the rule: "Empty = base rate. Where a rate is set, it replaces the base rate for those hours."

- **Night**, **Weekend** and **Holiday** are three fields, each in the unit of the pay model: per hour, per service or per shift. Leave empty the ones you do not need.
- **Night from** and **Night until** say when the night starts and ends. They start at 22:00 and 06:00.
- The weekend is Saturday and Sunday.
- **Holiday country** (Italy or Poland) decides which days count as holidays. It starts as Poland if the currency is the zloty, otherwise Italy.
- The rate of a band **replaces** the base rate, it does not add to it. If several bands apply to the same hour (for example night and holiday), the highest wins.

How it applies depends on the pay model:

- **Hourly**: each minute is paid at the rate of its band. With a base of 20 per hour, night 28 and a shift from 20:00 to 02:00 (no weekend or holiday rates), the pay is 2 hours × 20 + 4 hours × 28 = 152.
- **Per service** and **Fixed per shift**: the whole pay of the shift uses the band in which the shift starts. With a night band from 22:00, a fixed shift starting at 21:59 is paid at the base rate and one starting at 22:00 at the night rate, whatever its length.

The **Holiday** field of the shift is explained in [section 6](#6-add-a-shift).

### The employee model

With **Employee (salary)** the pay does not depend on the single shifts.

- Normal shifts add no pay: they show "included in the salary".
- In the job you enter the monthly salary (**Monthly gross salary**; if you already know the amount you receive, tick **The amounts I enter are net**) and the **Overtime, per hour** rate.
- For an extra shift, tick **Overtime** in the shift form: that shift is paid separately at the job's overtime rate, and the form shows "Paid separately" with the hourly rate.
- The night, weekend and holiday rates apply to overtime only.
- In the summary overtime has its own line, "Job name · Overtime". In the CSV the Type column says "overtime".
- The model of an employee job cannot be changed: create a new job to change it.

## 5. Set travel times

<img src="./assets/en/travel-phone.png" alt="Travel page" width="280">

Open **Travel** (on a phone: **More**, then **Travel**).

- **Default time between two different places**: applies to every pair of places without a time of its own. Between two shifts in the same place the time is 0.
- **Place names**: rename a place here; the change shows in every job that uses it.
- **Times between places**: one field for each pair of places. Leave it empty to use the default time, which is shown inside the field.

Places are created together with jobs, so this page fills up as you add jobs. **Home** appears among the places if in a job you filled in **Time from home (min)**.

These times are used only for conflict warnings between two consecutive shifts ([section 9](#9-conflict-warnings)). There is no check between home and the first shift of the day, and they generate no reimbursement or pay for travel.

## 6. Add a shift

<img src="./assets/en/shift-form-phone.png" alt="Shift form" width="280">

There are several ways to open the **New shift** form:

- press **New shift** on the Today page or in the Calendar (on a phone in the Calendar it is the **+** button);
- in the day or week view of the Calendar, tap an empty slot: the form opens at that time;
- drag across the slots to choose start and end at once. On a phone, keep your finger pressed for a moment, then drag;
- on a computer, in the Calendar, press the **N** key.

In the form:

1. **Job**: pick the job. If you have none yet, the form offers to create one.
2. **Start** and **End**. A night shift can end the next day: the form shows **Ends the next day**. A shift lasts at most 24 hours and counts on the day and in the month in which it starts: a shift that crosses midnight, even at the end of the month, goes entirely in the month it starts, in the summary and in the CSV.
3. **Services**: only for jobs paid per service, the number of services done, a whole number from 0 to 1000. The pay is the rate times this number; the length does not matter.
4. **Holiday**: shown only if the job has a Holiday rate ([Night, weekend and holiday rates](#night-weekend-and-holiday-rates)). Leave **Automatic**: it follows the calendar of the holiday country, and the brackets say what that calendar decided for this day (**Automatic (yes)** = it is a holiday). Choose **Always a holiday** or **Never a holiday** only to override it. The choice, even **Always a holiday**, covers only the day the shift starts: for a shift that runs past midnight, the hours after midnight follow the calendar of the next day. Example: a bar shift from 20:00 on 31 December to 03:00 on 1 January gets the holiday rate from midnight on, because 1 January is a holiday.
5. **Overtime**: only for employee jobs. Ticked, the shift is paid separately ([The employee model](#the-employee-model)).
6. **Status**: shown when you edit a shift, and for a new shift that is already over (a new shift in the future is always planned). For a past shift you add afterwards it starts as **Planned**: choose **Done** if you worked it, otherwise it waits in **To confirm** and stays out of the gross. **Done** counts in the summary; **Not worked** stays visible but does not count anywhere.
7. **Note**: free text, up to 500 characters. Do not enter patient data or other health data.
8. Below the times you see the length and the expected gross, for example "7 h 40 min · €180.00 gross".
9. Press **Save**.

To change or delete a shift, tap it in the calendar or press the pencil next to it on the day page. **Delete** asks for a confirmation.

**Time zone.** A new shift takes the time zone of the device you create it on; an existing shift keeps its own. You cannot choose or change it.

## 7. Confirm past shifts

<img src="./assets/en/day-agenda-phone.png" alt="Day agenda with a shift to confirm" width="280">

A shift you planned stays **planned** until you tell ShiftBook how it went. Once its end time has passed it is marked **To confirm**, with a question mark in the calendar.

On the day page the shift asks **Confirm?**:

- **Yes**: the shift becomes **Done** and counts in the summary;
- **No**: the shift becomes **Not worked**. It stays visible, struck through, and does not count;
- different times? Tap the shift (or press the pencil next to it), correct start and end, and save it as **Done**.

In the app a job is never deleted, only archived. If the job of a shift no longer exists for another reason, only **Not worked** is offered. When you confirm, the pay conditions of that moment stay fixed on the shift.

The summary lists the shifts still to confirm, under **To confirm (n)**, so none get lost at the end of the month.

## 8. Read the calendar

![Month view](./assets/en/calendar-month-desktop.png)

- **Day**, **Week** and **Month** switch the view. On a phone the calendar opens on the day, on a computer on the week. On a phone the week shows three days at a time.
- The arrows move to the previous or next period, **Today** brings you back.
- Tap a day name to open its agenda. In the month view, tap a day to see it in the day view.
- Each job has its colour. The **legend** explains the marks:

| Mark | Meaning |
|---|---|
| Dashed border | Planned shift |
| Solid border | Done shift |
| Question mark | To confirm |
| Struck-through text | Not worked |
| Triangle | Possible conflict with another shift or with the travel time |

When some shifts of the period fall outside the visible hours, a line above the calendar lists them (**Out of view**) with a link to the first one.

## 9. Conflict warnings

ShiftBook checks each shift against the others and warns you of two problems:

- **Overlap**: two shifts cover the same time;
- **Not enough travel time**: the time between the end of one shift and the start of the next is shorter than the travel time between the two places.

The warning appears in the form while you are entering the shift, for example "Starts 20 min after the end of Telemedicine: 40 needed from Home to St Luke's Hospital". It is only a warning: press **Save anyway** if it is fine (a swap, an exception). The shift then keeps a triangle in the calendar.

Shifts marked **Not worked** are left out of the checks.

## 10. The monthly summary

![Monthly summary](./assets/en/summary-desktop.png)

Open **Summary**. The arrows change month, **Today** brings you back to the current one.

For each job and in total:

| Column | What it means |
|---|---|
| Hours worked | Hours of the shifts confirmed as done |
| Still to do | Hours of the planned shifts that have not ended yet |
| Gross | Pay of the shifts done plus that of the planned shifts not yet ended: hours × rate, services × rate, or shifts × amount, depending on the pay model |
| Estimated net | Gross minus the tax percentage of each job |

The gross is therefore a forecast of the month, not only what you have already worked. The summary does not show the amount of the worked shifts alone: at the end of the month, once no future shifts are left and you have confirmed the past ones, the gross equals what you earned. A planned shift that has ended but is not confirmed is in neither the hours nor the gross: it stays in **To confirm (n)** until you confirm it. Shifts marked **Not worked** never count. A shift that crosses midnight counts in the month it starts. For an employee job, overtime has its own line, "Job name · Overtime".

At the top, two boxes show the estimated net and the gross of the month. With jobs in different currencies, each currency has its own totals.

If some past shifts are still to confirm, a notice tells you how much pay is on hold: those amounts are not in the gross until you confirm them. Press **Confirm** next to the shift. Different times? Tap the shift to correct it.

The net is an estimate: under the Italian flat-rate regime, for example, taxes are calculated on your total income, not shift by shift.

## 11. Export: CSV and PDF

From the **Summary** of the month:

- **Download CSV**: one row per shift with date, job, start, end, hours, services, gross, estimated net, currency, place, status, note and type (the **Type** column says whether the row is a shift, overtime or a salary, the latter for employee jobs). By default the file uses semicolons and a decimal comma, the format Excel expects when it is set to Italian or Polish. If it goes to software set to English, open **CSV file options** and tick **International format (comma and dot)** first.
- **PDF / Print**: opens a printable page of the month. Choose **All jobs** or a single job, press **Print** and select "Save as PDF" in the print window to get a file to attach to an invoice.

![Printable month](./assets/en/print-desktop.png)

Past shifts still to confirm appear in both files marked **To confirm**, and are not included in the totals. Shifts that cross midnight appear on the day they start.

## 12. Profile and settings

<img src="./assets/en/profile-phone.png" alt="Profile page" width="280">

In **Profile** (on a phone: **More**, then **Profile**):

- **Sign out**;
- **Language**: Italiano, English or Polski. The choice is saved in your account and, after you sign in, wins over the one chosen on the sign-in screen. On the first sign-in the account takes the language you were using;
- **Theme**: light or dark;
- **Currency proposed for new jobs**: euro or zloty;
- **Week starts on**: Monday or Sunday;
- **Review the tutorial**: shows the 5-step introduction again;
- **Your data** and **Danger zone**: see [section 14](#14-your-data-export-and-account-deletion);
- links to the privacy policy and the terms of service.

## 13. Offline use and installing the app

**Offline.** ShiftBook keeps a copy of your data on the device. Without a connection you can still open the app and add or change shifts: they are marked **Waiting to sync** and are sent as soon as the connection is back, and then appear on your other devices.

If you sign out while some changes have not been sent yet, ShiftBook warns you: signing out deletes them from the device. Choose **Stay signed in** and wait for the connection.

**Install on the home screen.** ShiftBook is a web app: there is nothing to download from a store.

- iPhone and iPad (Safari): press the Share button, then **Add to Home Screen**.
- Android (Chrome): open the browser menu and choose **Install app** or **Add to Home screen**.
- Computer (Chrome or Edge): press the install icon in the address bar.

When a new version is published, a **New version available** notice appears: press **Update** when it suits you, and the app reloads.

## 14. Your data: export and account deletion

**Export.** In **Profile**, under **Your data**, press **Export all my data**: you get a JSON file with jobs, shifts, places, travel times and settings. If you are offline the file contains only what is saved on the device, and the app tells you.

**Delete the account.** In **Profile**, under **Danger zone**, press **Delete my account**:

1. Step 1 of 2 suggests downloading a copy of your data first. Press **Continue**.
2. Step 2 of 2: type **DELETE**, then confirm it is you with your password, or with the Google sign-in.
3. Press **Delete permanently** and keep the app open until it finishes.

Deletion removes the account and all its data, on the server and on the device, and cannot be undone. It needs a connection. If it is interrupted, it resumes at your next sign-in.

## 15. What ShiftBook does not do

Features you might look for that are not in the app:

- **Recurring shifts or copying a shift**: each shift is added by hand, one at a time.
- **Reimbursement or pay for travel**: travel times are used only for conflict warnings between two consecutive shifts and generate no amounts.
- **A check between home and the first shift of the day**: the warnings compare only two consecutive shifts.
- **Time zone change**: a new shift takes the time zone of the device, an existing one keeps its own, and you cannot change it.
- **Adding a password to a Google account**: the app does not allow it: an account created with Google always signs in with Google.

## 16. Troubleshooting

| What you see | What to do |
|---|---|
| "The email is not verified yet" | Open the link in the verification email (check spam), then press **I have verified**. **Resend email** sends a new one |
| "Your browser blocked the Google window" | Allow pop-ups for the site and try again |
| "This email is already registered with a different sign-in method" | Sign in the way you used the first time (Google or email and password) |
| A past shift is missing from the gross in the summary | It is **To confirm**: confirm it with **Yes** in the day agenda or with **Confirm** in the summary |
| "This shift has not ended yet" | A shift can be marked Done only after its end time. Save it as planned, or correct the end time |
| "Check the times: they must exist on that day" | The time falls in the hour skipped by the clock change, or the shift is longer than 24 hours |
| "Could not load …" with **Try again** | Check the connection and press **Try again** |
| "Saving failed" | The server refused the change. What you entered is kept: press **Try again**. If it happens on every save, check that you verified your email ([section 2](#2-create-your-account-and-sign-in)) |
| "For security, sign out, sign in again and retry" | Some actions, like deleting the account, need a recent sign-in |

Questions about your data or the service, or an error you do not find here: write to andreabonacci95@protonmail.com and say what you were doing and what you saw. A security vulnerability is reported as explained in [SECURITY](../SECURITY.md).
