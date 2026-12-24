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
17. [ShiftBook and AI assistants (MCP)](#17-shiftbook-and-ai-assistants-mcp)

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

Until you have a job and a shift, the **Start here** box on the first page guides you through the two steps.

## 4. Create your jobs

<img src="./assets/en/jobs-phone.png" alt="Jobs page" width="280">

1. Open **Jobs** and press **New job** (or **Create your first job**).
2. Fill in **The job**:
   - **Name**, for example "Rossi Clinic";
   - **Colour**, from a palette of 8 colours chosen to stay readable;
   - **Location**: type the place, then pick it from the list or choose **Create "…"** to add a new one. Places are reused across jobs;
   - **Time from home (min)**: shown when the place is not your home. These are the minutes needed to get there from home; you can also change them later in Travel. Filling it in makes ShiftBook create the place **Home**, which you then find in Travel like the others. It is used only for conflict warnings and generates no reimbursement or pay ([section 5](#5-set-travel-times)). For a job you do from home, for example telemedicine, type **Home** in the **Location** field: no time from home is asked.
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
- **Per service** and **Fixed per shift**: the whole pay of the shift uses the band in which the shift starts.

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
4. **Holiday**: shown only if the job has a Holiday rate ([Night, weekend and holiday rates](#night-weekend-and-holiday-rates)). Leave **Automatic**: it follows the calendar of the holiday country, and the brackets say what that calendar decided for this day (**Automatic (yes)** = it is a holiday). Choose **Always a holiday** or **Never a holiday** only to override it. The choice covers the day the shift starts: for a shift that runs past midnight, the hours after midnight follow the calendar of the next day. Example: a bar shift from 20:00 on 31 December to 03:00 on 1 January gets the holiday rate from midnight on, because 1 January is a holiday.
5. **Overtime**: only for employee jobs. Ticked, the shift is paid separately ([The employee model](#the-employee-model)).
6. **Status**: shown when you edit a shift, and for a new shift that is already over (a new shift in the future is always planned). **Done** counts in the summary; **Not worked** stays visible but does not count anywhere.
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
| Solid border | Completed shift |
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

- **Recurring shifts or copying a shift**: each shift is added by hand, one at a time. With the AI assistant you can import the shifts of a calendar in one go ([section 17](#17-shiftbook-and-ai-assistants-mcp)); in the app you cannot.
- **Reimbursement or pay for travel**: travel times are used only for conflict warnings between two consecutive shifts and generate no amounts.
- **A check between home and the first shift of the day**: the warnings compare only two consecutive shifts.
- **Time zone change**: a new shift takes the time zone of the device, an existing one keeps its own, and you cannot change it.
- **Adding a password to a Google account**: the app does not allow it. To use the AI assistant you need an account created with email and password.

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

## 17. ShiftBook and AI assistants (MCP)

### What it is

ShiftBook MCP is a small program that runs on your computer and lets an AI assistant that supports MCP (Claude Code, Claude Desktop and others) work with your jobs and shifts. MCP is the protocol an assistant uses to call external tools.

There is no ShiftBook server in between. The program signs in to Firebase with your account and goes through the same security rules as the app. You download it, set it up once and register it in your assistant. It is optional: if you do not use it, you lose nothing of the app.

### What it does and does not do

It can:

- list your jobs, the shifts in a date range and the summary of a month, calculated the way the app does;
- import the shifts of a calendar: it checks them first (overlaps, shifts already in the account, warnings), shows you a preview and writes only after you confirm;
- mark a past shift as done or not worked;
- write or remove the note of a shift.

It cannot delete shifts, change the times of an existing shift, or edit jobs, places, travel times and settings.

Three things to know:

- **It writes into your account.** Unlike a connector that only reads, this one adds shifts and changes shift status and notes.
- **Imported shifts are saved as planned,** even when they are in the past. You confirm them afterwards, in the app or by asking the assistant.
- **Shifts you already confirmed stay locked.** The assistant can mark as done or not worked only a planned shift whose end time has passed. For a shift already confirmed or marked not worked, you make the correction in the app. A note, instead, can be changed on a shift in any status.

### Requirements

- **Node.js 20 or later.** You download it from [nodejs.org](https://nodejs.org); `node --version` tells you which version is installed.
- **Linux or macOS.** On Windows, use it inside WSL (Windows Subsystem for Linux), the Linux environment that Windows can run inside itself: the commands in this guide go in its terminal.
- A ShiftBook account with email and password, with the email verified. Without verification the app and the program refuse to save anything. If you sign in to the app only with Google you have no ShiftBook password, and the program has no way to sign in. The app does not let you add a password to an account created with Google: you need an account created with email and password (with another email, if yours is already registered with Google). It is a separate account: the jobs and shifts of the Google account stay there and the app has no way to import them into the new one, so decide at the start which account to use.
- An MCP-compatible assistant, for example Claude Code or Claude Desktop. Claude Desktop is downloaded from [claude.ai/download](https://claude.ai/download); for Claude Code see the [official documentation](https://docs.claude.com/en/docs/claude-code), which also explains how to install it. If you have neither yet, Claude Desktop is the simplest: it installs like a normal app.

### If you start from scratch on a Mac

1. **Open the Terminal.** Press Cmd+Space, type "Terminal" (or "Terminale", if the Mac is in Italian) and press Return. A window opens where you paste the commands of this guide, one at a time, pressing Return after each.
2. **Check Node.js.** Type `node --version` and press Return. If it answers with version 20 or later, you are set.
3. **If it answers with an error or an older version, install it.** Go to [nodejs.org](https://nodejs.org), download the installer of the **LTS** version, open it and follow the steps. Then type `node --version` again: it must show version 20 or later.

### Install and verify

The commands go in the Terminal. Download the files from the latest release (the most recent version published on the project's [releases page](https://github.com/AndreaBonn/ShiftBook/releases)) and check that the program is the published one:

```bash
mkdir -p ~/.local/share/shiftbook-mcp && cd ~/.local/share/shiftbook-mcp
curl -LO https://github.com/AndreaBonn/ShiftBook/releases/latest/download/shiftbook-mcp.mjs
curl -LO https://github.com/AndreaBonn/ShiftBook/releases/latest/download/shiftbook-mcp.mjs.sha256
```

Then the check, with the line for your system:

```bash
shasum -a 256 -c shiftbook-mcp.mjs.sha256   # macOS
```

```bash
sha256sum -c shiftbook-mcp.mjs.sha256       # Linux
```

The check must answer `OK`. If it does not, delete the file and download it again: do not use it. All the commands that follow run from this same folder: if you reopen the Terminal, first type `cd ~/.local/share/shiftbook-mcp`. `node shiftbook-mcp.mjs --version` shows the version and `--help` lists the commands. The third-party components it contains are listed in `THIRD_PARTY_LICENSES.txt`, attached to the same release.

### Set up the credentials with `init`

```bash
node shiftbook-mcp.mjs init
```

The command reads the app's public configuration from the ShiftBook website, so it needs an internet connection. Then it:

1. asks for your ShiftBook email and password and tries the sign-in;
2. saves the credentials file in `~/.config/shiftbook-mcp/credentials.json`, readable only by you (permissions 600, folder 700);
3. prints the command to register the program in Claude Code and the JSON block for Claude Desktop, with the real paths of your computer. If you lose this output, you do not need to run `init` again: the two paths are the folder of the program (`~/.local/share/shiftbook-mcp/shiftbook-mcp.mjs`) and the credentials file (`~/.config/shiftbook-mcp/credentials.json`), and the block below shows where they go.

`init` speaks Italian. What it shows, in order:

| On screen | Meaning |
|---|---|
| `Configurazione di Shiftbook MCP: le credenziali vanno in <path>` | Setting up; the credentials will be saved at that path |
| `Esiste già <path>. Lo sostituisco? [s/N]` | The file already exists: replace it? `s` = yes, Enter = no |
| `Email di Shiftbook:` | Type your ShiftBook email |
| `Password:` | Type your password (nothing appears while you type) |
| `Credenziali salvate in <path> ...` | Done: the file is saved, readable only by you |
| `Per collegare Shiftbook a Claude Code:` / `Per Claude Desktop aggiungi questo blocco...` | The command for Claude Code, then the block for Claude Desktop |
| `... : nessun file scritto.` | It stopped and saved nothing; the words before the colon say why (see the table in [When something does not work](#when-something-does-not-work)) |

If the credentials file already exists, for example because you changed your password, `init` first asks whether to replace it: answer `s` (the prompt is in Italian, `s` stands for yes), then close and reopen the assistant so it uses the new credentials. With any other answer, or if the sign-in fails, the old file stays as it was.

### Connect it to Claude Code

Copy the command that `init` printed. It has this shape:

```bash
claude mcp add shiftbook -e SHIFTBOOK_CREDENTIALS_PATH=<path of the credentials file> -- node <path of shiftbook-mcp.mjs>
```

The program must be registered with no other arguments. `claude mcp list` must show `shiftbook` as connected.

### Connect it to Claude Desktop

Claude Desktop reads MCP servers from the file `claude_desktop_config.json`, which you open with **Settings > Developer > Edit Config**. On disk it is at:

- macOS: `~/Library/Application Support/Claude/claude_desktop_config.json`
- Linux: `~/.config/Claude/claude_desktop_config.json`

If the file is empty or has no `"mcpServers"` entry, paste the whole block that `init` printed. If it already has `"mcpServers"`, copy only the `"shiftbook": { ... }` part and paste it inside the existing entry, separated from the other servers by a comma. The paths must be complete: inside the JSON the tilde `~` is not expanded. Shape of the block, on macOS:

```json
{
  "mcpServers": {
    "shiftbook": {
      "command": "node",
      "args": ["/Users/<your-name>/.local/share/shiftbook-mcp/shiftbook-mcp.mjs"],
      "env": {
        "SHIFTBOOK_CREDENTIALS_PATH": "/Users/<your-name>/.config/shiftbook-mcp/credentials.json"
      }
    }
  }
}
```

With another server already there, the result looks like this (the comma goes after the brace that closes the previous server):

```json
{
  "mcpServers": {
    "other-server": { "command": "..." },
    "shiftbook": {
      "command": "node",
      "args": ["..."],
      "env": { "SHIFTBOOK_CREDENTIALS_PATH": "..." }
    }
  }
}
```

Save the file, quit Claude Desktop completely (on macOS Cmd+Q, closing the window is not enough) and reopen it. To check that it works, ask "Which jobs have I set up?": if it answers with your jobs, the connection is in place.

### Ask for confirmation on the three actions that write

Four of the tools only read: `list_jobs`, `list_shifts`, `month_summary` and `preview_shifts` (which computes a preview without saving it). Three write into your account: `apply_preview` (adds the shifts of a preview), `set_shift_status` (marks a shift done or not worked) and `set_shift_note` (writes or removes a note). Configure your assistant so that it asks your permission every time it uses these three, and do not put them on an automatic-approval list. Claude Code and Claude Desktop ask for permission when the assistant uses a tool. For these three, pick the option that allows it once, never the one that always allows it. In Claude Code, do not add them to the `permissions.allow` list of the settings either. The program guarantees that it writes exactly the preview it produced; that you have seen that preview is up to the assistant's confirmation.

### Examples of requests

- "Add these shifts for January to my calendar" (with a photo or a PDF of the work schedule attached)
- "How many shifts do I have in March?"
- "Which jobs do I have set up?"
- "Show me my shifts from 1 to 15 February."
- "Summarise February: hours and pay for each job."
- "Mark last Tuesday's evening shift as done."
- "Add the note 'ask for the keys' to Saturday's shift."

### How adding shifts works

1. The assistant reads the calendar you give it and asks the program for a preview. Nothing is written yet.
2. It shows you the preview: the shifts it would add, the ones skipped because they are already in your account (same job, same start and end), overlaps and shifts too close to travel between places, and the shifts that are in the past.
3. You read it, ask for corrections if needed, then confirm. Only then are the shifts written, all together.

Overlaps and travel conflicts are reported and do not block the writing, exactly as in the app. A preview is valid for 15 minutes and only until the assistant is closed or restarted: after that you need a new one. If your data changed in the meantime, for instance because you edited a shift from your phone, the program refuses to write and the assistant asks for a new preview. If the connection drops while writing, repeating the confirmation on the same preview does not create copies.

A preview holds from 1 to 100 shifts. Hourly limit: 100 write operations and 600 previewed shifts. It is not a quota of your account: it stops an assistant that goes wrong and repeats itself in a loop, and it starts again from zero each time the assistant starts the program.

### Undo

- **Shifts imported by mistake:** delete them from the app, one at a time, as explained in [section 6](#6-add-a-shift): tap the shift in the calendar and press **Delete**. The program does not delete shifts.
- **A note written by mistake:** when the assistant changes a note it also gets the previous text back, so you can ask it to restore it.
- **A shift marked done or not worked by mistake:** correct it in the app.

### Stop using it

1. Remove it from the assistant: in Claude Code run `claude mcp remove shiftbook`; in Claude Desktop delete the `"shiftbook"` part from `claude_desktop_config.json` and restart it.
2. Delete the credentials and the program: `rm -r ~/.config/shiftbook-mcp ~/.local/share/shiftbook-mcp`.
3. If you think someone else read the credentials file, change your ShiftBook password with the password reset on the sign-in screen.

### Security: what to know

- **The password is on disk, in plain text.** The credentials file holds your ShiftBook password. Whoever can read it can sign in to your account, so keep it out of shared or synchronised folders and do not send it to anyone. The program refuses to start if the file or its folder has permissions that are too open.
- **The limit on what it writes lives in the program.** The program writes only shifts, but the access it uses could also do more: the database rules only know the account owner. That it does not is guaranteed by its code and by the tests that check it.
- **An assistant can be tricked by the text it reads.** Notes and job names can come from a calendar, an email or a document. If the same conversation has read content you do not trust, do not approve writes automatically.
- **Your data goes to the assistant.** What the program reads, such as jobs, shifts and notes, is shown to the model of the assistant you use, under its terms.
- **No server in between.** The program talks directly to Firebase. The only other request is made once, during `init`, to read the app's public configuration.

More in [SECURITY](../SECURITY.md).

### When something does not work

Every error has a code; the program's messages are in Italian, so look for the code or for the Italian words in the table below.

Messages from `init` (they end with `nessun file scritto`, nothing was saved):

| Italian message | Meaning and fix |
|---|---|
| `impossibile raggiungere Shiftbook` | No connection: check the internet and retry |
| `il sito di Shiftbook non ha risposto correttamente` | The site had a problem: retry later |
| `accesso rifiutato: email o password non validi, oppure troppi tentativi` | Wrong email or password, or too many attempts: check them, or wait a few minutes |
| `email e password non possono essere vuote` | You left one empty |
| `annullato` | You stopped it (or the Terminal was not interactive) |
| `file esistente non sovrascritto` | You answered no to replacing the file |
| `Credenziali Shiftbook: ...` | A problem with the credentials file or its folder; `chmod 600` fixes the permissions case |

Codes the assistant may report while you use it:

| Code | What it means | What to do |
|---|---|---|
| `AUTH_FAILED` | ShiftBook did not let you in: email and password do not match | Run `node shiftbook-mcp.mjs init` again with the right details (answer `s` when it asks to replace the file), then close and reopen the assistant: the program already running does not try again for 5 minutes |
| `PERMISSION_DENIED` | The security rules refuse the operation. The most common cause is an email not verified yet | Open the verification link in the email ShiftBook sent you (check spam), or from the app press **Resend email**, then close and reopen the assistant and try again. |
| `RATE_LIMITED` | The hourly limit (100 writes, 600 previewed shifts) is used up | Wait: the message says after how many seconds the same request will go through. Restarting the assistant resets the count, but first look at what it was doing: the limit fires exactly when the assistant repeats itself |
| `PREVIEW_STALE` | The data changed after the preview | Nothing was written. Ask the assistant for a new preview |
| `PREVIEW_EXPIRED`, `PREVIEW_NOT_FOUND` | The preview is older than 15 minutes, was already applied, or the assistant was restarted | Ask for a new preview. If the shifts were already added, check the calendar before repeating |
| `STATE_LOCKED` | The shift is already confirmed or marked not worked | Correct it in the app |
| `VALIDATION_ERROR` | A value in the request is not valid, for example a job that does not exist or is archived, or a time that does not exist because of the clock change | Read the detail, fix that value and ask again |
| `UNAVAILABLE` | Firebase is not reachable, or the operation took more than 20 seconds | Check the connection and repeat. If it happened while writing, repeat the confirmation on the same preview: no copies are created |
| `CREDENTIALS_INSECURE` | The credentials file or its folder is too open, belongs to another user, or the file is a symbolic link | `chmod 600 ~/.config/shiftbook-mcp/credentials.json` and `chmod 700 ~/.config/shiftbook-mcp`, then restart the assistant |
| `CREDENTIALS_MISSING`, `CREDENTIALS_NOT_FOUND`, `CREDENTIALS_INVALID` | The path is not set, the file does not exist, or it is not valid | Run `init` again and register the program again with the command it prints |
| `INTERNAL` | Unexpected error | Try again; if it persists, write to andreabonacci95@protonmail.com |

A tool error does not close the program: the next request gets an answer. The `CREDENTIALS_*` errors are different: the file is read at startup, so fix it and restart the assistant.

### License

ShiftBook MCP is released under the Apache License 2.0, like the rest of the project: see [LICENSE](../LICENSE).

---

[Back to README](../README.md)
