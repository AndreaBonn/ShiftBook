**English** | [Italiano](./SECURITY.it.md)

# Security Policy

## Supported Versions

ShiftBook is a web app with a single live version, at https://shiftbook-by-bonn.web.app. Security fixes are published there; there are no older versions to maintain.

## Reporting a Vulnerability

Write to andreabonacci95@protonmail.com, the contact address in the app's privacy policy. Do not open a public issue.

Please include:

- a description of the vulnerability
- the steps to reproduce it
- the expected and the actual behaviour
- what an attacker could read, change or delete

<!-- TODO: state the response times you can commit to -->

Disclosure is coordinated: the details are published after the fix is live.

## Security Measures Implemented

The app has no server of its own: the browser talks directly to Google Firebase, and the database security rules decide who can read and write what.

- **Each account sees only its own data**: the database rules allow reading and writing only the data of the signed-in account. There is no admin panel.
- **Writes only from a verified email**: an account cannot save anything until its email address is verified.
- **Data checked on the server**: the rules reject data with unexpected fields, wrong types or values out of range, whatever the client sends.
- **Sign-in through Firebase Authentication**: email and password with email verification and password reset, or a Google account. Passwords are stored and checked by Firebase.
- **Account deletion asks who you are**: deleting the account requires the password or the Google sign-in again, then removes the account and all its data.
- **Sign-out clears the device**: the offline copy of your data kept in the browser is deleted when you sign out.
- **Browser protections**: the app cannot be embedded in other sites, and camera, microphone, location, payment and USB access are disabled.
- **Spreadsheet-safe export**: text in the CSV export is neutralised when it starts like a spreadsheet formula.
- **No tracking**: no analytics, no advertising, no profiling.
- **Data location**: stored in Firestore in the European multi-region `eur3`. Sign-in data may also be processed by Firebase Authentication in the United States, as stated in the [privacy policy](https://shiftbook-by-bonn.web.app/privacy).

Known gaps:

- The Content Security Policy is in report-only mode: it reports violations and does not block them yet.
- The minimum password length is 6 characters.
- Firebase App Check is not enabled.

## Security Best Practices for Users

- Use the app on devices you control: while you are signed in, your shifts are also kept in the browser so the app works offline. Sign out on shared devices.
- Do not write patient data or other health data in shift notes: the app is not designed to hold it.
- Download a copy of your data from the profile before deleting the account: deletion cannot be undone.

## Out of Scope

- Self-XSS, social engineering and physical access to an unlocked device
- Vulnerabilities in Firebase or in other third-party software already publicly disclosed: report them upstream
- Exhausting the service quotas through ordinary use

---

[Back to README](./README.md)
