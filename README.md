# Booking request system

Guests ask for a hotel room through a form in Arabic, and the team answers them from one screen. I built it in March 2026 for a client in the travel business.

## Before and after

Requests used to be scattered messages. Now each one is a row with a number and a status, on one board the whole team sees.

## What the team can do

- See every request, search it, and filter by status: new, contacted, confirmed, completed or cancelled.
- Press one button to open WhatsApp with that guest.
- Export the list to a sheet, fix it there, and import it back.
- Change the form itself. They add a question, reorder the fields or edit a list of hotels, and the page changes without any code.

It takes requests. It does not show which rooms are free.

## What I used, and why

**Next.js and React.** The public form and the team's screen are one project, and the form opens fast on a phone.

**Form fields kept in the database.** This was the main decision. The questions are rows in a table, so the page draws whatever the team saved. The harder part came after: an old request has to stay readable when a question is renamed. So each answer is saved under the id of its question, not under its text, and the export looks it up the same way.

**Supabase.** It holds the requests, the fields and the lists.

**Zod.** The form checks the answers before they are sent, with rules built from the same saved fields.

**Right to left from the start.** Dates, phone numbers and tables sit correctly in Arabic.

## What is not here

The code belongs to the client. [`structure/request-steps.md`](structure/request-steps.md) shows how a question travels from the team's screen to the guest's form. I can walk you through the rest on a call.

Kareem Amged, [kareemamgad.com](https://kareemamgad.com), kareem@kareemamgad.com
