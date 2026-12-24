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
- **Data location**: stored in Firestore in the European multi-region `eur3`. Sign-in data may also be processed by Firebase Authentication in the United States, as stated in the privacy policy.

Known gaps:

- The Content Security Policy is in report-only mode: it reports violations and does not block them yet.
- The minimum password length is 6 characters.
- Firebase App Check is not enabled.

## Access from AI assistants (optional)

ShiftBook MCP is a separate program, published as a file with each release, that runs on the computer of whoever installs it and lets an AI assistant read and change that person's shifts. It does not add a server: the program talks directly to Firebase with the person's own email and password, under the same security rules as the app. Usage is in the [user guide](./docs/user-guide.md#16-shiftbook-and-ai-assistants-mcp).

- **A local credentials file.** The setup saves the email and password in `~/.config/shiftbook-mcp/credentials.json`, readable only by the user (permissions 600, folder 700). The password is in plain text: whoever can read the file can sign in to the account. The program refuses to start if the file is a symbolic link, belongs to another user or has looser permissions.
- **Limited writes.** The program writes only shifts: it adds new ones, marks a planned shift as done or not worked, and writes or removes a note. It never deletes, never changes the times of an existing shift and never touches jobs, places, travel times or settings. The limit lives in the program's code and in tests that check it, not in the database: the credential it uses would also be allowed to do more, because the database rules only know the account owner.
- **A cap on writes.** At most 100 write calls and 600 previewed shifts per hour.
- **Nothing is written without a preview.** New shifts are written only from a preview the program produced, and it refuses to write if the data changed in the meantime. Whether the user has seen the preview is up to the assistant: keep its confirmation on for adding shifts, marking them and writing notes.
- **No intermediate server.** Besides Firebase, the program makes one request during setup, to read the app's public configuration from its website.
- **Third-party text.** Notes and job names can come from a calendar read by the assistant: treat them as data. In a conversation that has read a hostile email or document, do not approve writes automatically.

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
