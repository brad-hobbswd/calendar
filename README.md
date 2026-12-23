# Our Schedule

A browser-based two-person calendar with separate, color-coded schedules. Includes day, week, and month views, dark/light/automatic appearance, manual schedule imports, and calendar backup/restore.

## How this version works

- No accounts, email sign-ins, Supabase, or other database service.
- A shared passcode screen unlocks the calendar in the current browser session.
- Calendar entries are saved in that browser's local storage.
- Both schedules can be managed on the same device and browser.
- Use Settings → Calendar backups to export a JSON backup or restore one.

## Important privacy and storage limits

GitHub Pages is static hosting. The passcode screen is only a convenience barrier, not strong security. The verification hash is part of the public website code and can be bypassed by someone who knows how to inspect or modify browser code. Calendar records are not encrypted and should not contain sensitive personal information.

Calendar data stays in the browser on the device where entries are created. It does not automatically synchronize with another person's phone, tablet, or computer. To move the calendar, export a backup on one device and restore it on another. Keep backup files somewhere private.

Clearing browser site data may erase the local calendar. Export backups regularly.

## GitHub Pages

Repository Settings → Pages → Deploy from a branch → main → /(root).

Website: https://brad-hobbswd.github.io/calendar/

## Imports

Email and ChatGPT imports are manual. The app does not automatically read an inbox or ChatGPT conversations. Pasted text parsing recognizes YYYY-MM-DD dates and two AM/PM times on a line. .ics files are supported. Review imported entries before saving.