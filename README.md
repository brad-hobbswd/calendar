# Our Schedule

A private two-person calendar with separate, color-coded schedules. Both invited members can add, edit, and delete entries. Includes day, week, and month views, dark/light/automatic appearance, and manual imports from pasted email text, pasted ChatGPT text, or .ics files.

## Supabase setup
1. Create a project at https://supabase.com.
2. Copy the Project URL and anon/publishable key from Project Settings → API.
3. Put those values in js/config.js. Never expose a service_role key in browser code.
4. Run supabase/schema.sql in the Supabase SQL Editor.
5. Create the first account on the website using the owner's existing email address.
6. At the bottom of schema.sql, run the first owner bootstrap statement after replacing OWNER_EMAIL_HERE. Copy the returned household UUID.
7. Run the second bootstrap statement after replacing HOUSEHOLD_UUID and OWNER_EMAIL_HERE.
8. In Supabase Authentication URL Configuration, set Site URL and allowed redirect URL to https://brad-hobbswd.github.io/calendar/.
9. Sign in as owner, open Settings, and create an invitation addressed to the second person's existing email.
10. The second person signs up using that same email, confirms the address when requested, signs in, and enters the invitation code.

## GitHub Pages
Repository Settings → Pages → Deploy from a branch → main → /(root). Website: https://brad-hobbswd.github.io/calendar/

The frontend source is public. Calendar data is stored in Supabase and protected by authentication and Row Level Security. Do not commit passwords, private details, or service-role keys.

## Import limitations
Email and ChatGPT imports are manual. The app does not automatically read inboxes or ChatGPT conversations. Text parsing recognizes explicit YYYY-MM-DD dates and two AM/PM times on a line. .ics files are supported. Review all imported entries before saving.

## Production readiness
This is an initial build, not a security-audited production service. Configure Supabase, test both accounts, verify RLS and invitations, and check timezone behavior before relying on the calendar for private scheduling.