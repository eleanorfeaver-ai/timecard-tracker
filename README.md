# Comms timekeeping — live task tracker

A self-contained HTML/CSS/JavaScript recreation of your dark weekly tracker. No installation, API keys, or external code dependencies.

## Try it

Open `index.html` in a modern browser. New installations start blank. Each week has its own task list and time history. Add tasks for the displayed week; the next week starts blank automatically. Use the week arrows to revisit earlier weeks. Refreshing during a week keeps that week’s tasks. Existing version 1 data or JSON backups are upgraded automatically: recorded sessions are assigned to their original weeks; tasks without recorded sessions are assigned to the current week. Weeks run Sunday–Saturday, with weekends hidden initially; week totals always include weekends. Dates use the browser's local timezone.

- Press ▶ beside a task to start timing. Press Ⅱ or Pause timer to pause.
- Starting a different task pauses the first, so only one timer runs.
- The timer uses timestamps, so it keeps counting if you close the page or the computer sleeps. Pause when you finish work. A timer stops automatically at the end of its Sunday–Saturday week, including when the page was closed; it does not carry a previous task into a new week. Live timers can only start on the current week. You can add manual time to past weeks.
- Click task names to edit name, location, status, or billing. Deleting a task removes its history after confirmation.
- Click a day cell to add a duration in minutes. Manual time is recorded from local midnight on the selected date; it is a duration adjustment, not an actual work start time. Cross-midnight sessions are split across day totals.
- Time entries lists sessions; delete incorrect entries there and add corrected time in the grid.
- Search and filters affect the table, summary totals, and CSV. Export includes all seven dates for the selected week, even when weekends are hidden.
- Back up JSON saves all tasks and history. A running session is captured through the backup time and paused in the backup only; your current timer keeps running. Restore JSON replaces current data after confirmation and leaves timers paused.

## Put the working tracker in Notion

Importing this HTML as a Notion page does not install its JavaScript timer app. Use an embedded hosted webpage for the live version:

1. Upload `index.html` to a static website host that supports HTTPS and iframe embedding. Keep the filename `index.html`. A static hosting service or your organization's web hosting can serve this file; no build command or server code is needed.
2. Open the resulting HTTPS URL directly and check that the tracker loads and saves a test task after refreshing.
3. On your Notion page, type `/embed`, paste that HTTPS webpage URL, and select Embed link.
4. Resize the embedded block to full width and about 750 pixels tall. The grid scrolls horizontally on narrow screens.
5. Start a short timer in the Notion embed, pause it, and reload the Notion page to verify that your browser permits the embed to save data.

Use the actual hosted webpage URL, not a file download link, GitHub source-code URL, or a local file path. The host must allow iframe embedding. If Notion reports Failed to Load, check the host's embedding restrictions or open the tracker directly.

Notion help:
https://www.notion.com/help/embed-and-connect-other-apps
https://www.notion.com/help/import-data-into-notion

## Where your time is stored

Task names and entries are saved in browser localStorage, not in a Notion database or a server. They do not sync between devices, browsers, browser profiles, or Notion members. Changing your hosted URL's origin can create a separate data store. Browser privacy settings may isolate an embedded page's storage from the same page opened directly; test saving within the embed you will actually use.

Use Back up JSON regularly. Clearing browser data, using private browsing, or storage restrictions can remove or prevent saving. A saving failure is shown in the tracker. CSV is a weekly summary you can import into Notion separately; it does not contain live timer controls or a complete restorable history.

Use one active tracker window at a time. Tabs on the same origin listen for changes, but this is not a multi-user system and simultaneous actions can overwrite one another. If you need cross-device or team synchronization, the app needs an authenticated backend; this version does not include one.

The source code contains task names from your screenshot. If publishing the file on a publicly accessible host, edit those starter names first if they should not be public. Subsequent locally entered tasks are not sent to the host by this app.

## Customize

All source is in `index.html`. Edit CSS variables at the top to change colors. New weeks start with no tasks. Use Add task for the displayed week.

## Updating from the original tracker

Back up JSON in the old tracker before replacing the hosted index.html. Keep the same hosted URL and browser profile so the new version can upgrade the saved history automatically. If using a different URL or browser, restore that JSON backup in this version. Do not reopen the old code after upgrading. Backups include every week.

## Save task compatibility update

Task IDs now work in browsers and embedded contexts where crypto.randomUUID is unavailable. The task form shows the target week and pins new tasks to that week. Saving clears list filters so the saved task is visible. You can add, edit, and save tasks in past, current, and future weeks; live timers remain limited to the current week.

## Daily totals in tenths — Duke conversion

The timesheet has a bottom row labeled Daily total (tenths of an hour), with a value under each day. Each day's exact time across the filtered tasks is added before conversion; completed minutes are converted using https://finance.duke.edu/payroll/reference/tenths/ . Residual seconds remain in the tracked time.

The bottom-right weekly value sums all seven converted daily totals, including hidden weekends. Filters affect totals. CSV exports include all seven days and the same bottom row; individual task durations remain in exact decimal hours.

Conversion examples: 2 minutes = 0.0, 3–8 minutes = 0.1, 9–14 minutes = 0.2, and 57–60 minutes = 1.0. Two tasks of 2 minutes each on one day total 4 minutes, reported as 0.1.
