# Jaco Creator Finder

A Windows desktop app that helps a recruiting team find creators who are live on Jaco right now, check which of them can be invited to an agency, and export the results as spreadsheets.

> This repository is a showcase. It explains what the project does and how its parts fit together. The source code is not included.

---

## What it does

- **Finds live creators.** It looks through the Jaco Discover feed across categories and collects creators who are live at that moment.
- **Removes duplicates.** A creator who appears in several categories or sessions is listed once.
- **Filters the list.** You can set a minimum follower count, how many feed pages to scan, and whether to include the guest feed.
- **Checks agency eligibility.** Each creator is checked against the agency hub, so you can see who is ready to invite.
- **Checks specific creators.** You can type a username or user ID, or load a CSV with a username column, to check a chosen list instead of scanning the feed.
- **Exports results.** Two CSV files are written to the user's Desktop, ready for a spreadsheet or CRM.

## Who it is for

A recruiting or talent-management team that already has accounts on Jaco and an agency-hub login, and wants a repeatable way to build a recruitment list from live activity instead of checking creators by hand.

## How it works, end to end

The app runs in four stages. Each stage hands a plain list to the next one. Nothing is sent anywhere except the Jaco and agency-hub services that the team already uses.

```
 ┌────────────┐   ┌──────────────┐   ┌──────────────┐   ┌────────────────┐
 │ 1. Sign-in │ → │ 2. Live feed │ → │ 3. Clean &   │ → │ 4. Eligibility │
 │   (you)    │   │    scan      │   │    filter    │   │    check       │
 └────────────┘   └──────────────┘   └──────────────┘   └────────────────┘
                                                              │
                                  jaco_live_creators.csv ◄────┤
                                  jaco_agency_checks.csv ◄────┘
```

### Stage 1: Sign-in

- The team signs in to Jaco and the agency hub **once, in their own browser**. A guided login window waits for them to finish, then saves the session under a name such as "acc1".
- Each account keeps its own browser profile on the computer, so a later refresh usually needs no typing.
- The app never asks for, reads, or stores a password.
- The status panel shows which accounts are ready (for example, "1 logged in · acc1" and "Agency Hub: Logged in").

### Stage 2: Live feed scan

- The app goes through each Jaco Discover category, page by page, up to the number of pages set in the window.
- Several categories are scanned at the same time to save time.
- Each live creator's card is read into a single record: username, nickname, follower count, live viewers, likes, the live title, and profile and live links.

### Stage 3: Clean and filter

- Records are de-duplicated by the creator's user ID.
- Creators below the minimum follower count are dropped.
- A short recruitment note is written for each row.

### Stage 4: Eligibility check

- Each remaining creator is checked against the agency hub, one at a time, with a pause between checks so the hub's limits are respected.
- The result (eligible, not eligible, or pending) is saved next to the creator's record.
- If the agency login has expired, the app says so and asks the team to sign in again.

## The main window

![Jaco Creator Finder main window with accounts, live creator search and specific creator check](screenshots/main-window.png)

The window is split into three numbered sections:

1. **Accounts.** Shows which Jaco accounts and the agency hub are logged in, with buttons to add an account or log in again.
2. **Find live creators.** Minimum followers, pages to scan, and three checkboxes: include the guest feed, check agency eligibility, and check private accounts and messages. A large **Find Live Creators** button starts the run.
3. **Check specific creators.** A text box for one username or user ID, a **Check** button, and a **From CSV…** button for a list.

A status line and log sit at the bottom, with an **Open results folder** link.

## Outputs

| File | Where it is saved | What is in it |
| --- | --- | --- |
| `jaco_live_creators.csv` | Desktop | One row per live creator: the account session used, category, username, user ID, nickname, followers, live viewers, likes, live link, profile link, and a short recruitment note |
| `jaco_agency_checks.csv` | Desktop | One row per checked creator with the eligibility result |

Both files are plain CSV, so they open in Excel, Google Sheets, or any CRM import tool.

## Requirements

- Windows 10 or 11
- Google Chrome or Microsoft Edge, used by the sign-in helper
- An account on Jaco and an agency-hub login that you are authorized to use

## Limits and responsible use

- **Authorized accounts only.** Use the app only with accounts you own or are allowed to use for recruiting.
- **Platform rules.** Follow the terms of service of Jaco and the agency hub. The app can stop working whenever either service changes its pages or limits.
- **Personal data.** The exported files contain personal information about creators. Store them securely, share them only with people who need them, and delete them when the recruiting work is finished.
- **Expired logins.** When a session expires, sign in again through the app instead of pasting in values from elsewhere.

## Status

Active development. 

| Part | Tool |
|---|---|
| Application | Python 3.12 |
| Interface | Native Windows window |
| Sign-in | Google Chrome or Microsoft Edge |
| Results | CSV files |
