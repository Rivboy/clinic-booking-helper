# Clinic Booking Helper

Book a clinic visit in minutes — no phone queue, no paper list.

Built for Syntax Hacks 2026 (Dec 14, 2026 – Jan 17, 2027) by Divine (divboy542), solo.

## What it does
- Patients pick a Nigerian clinic, a day/time (Free, Requested, or Booked), and a visit type, then send a booking request.
- Each request gets a reference code, a calendar (.ics) reminder, and a WhatsApp message link.
- Clinic staff use the Clinic desk to confirm, reschedule, cancel, or mark visits done, and open ready-written WhatsApp reminders.
- The Clinics directory lists 12 real Nigerian clinics/hospitals with published address, phone, email, opening hours, services, website and source link, with search and city filtering.
- Booking requests only — no medical advice, minimal patient details. The public demo states clearly that requests are not sent to the listed clinics.

## Live demo
https://muse.ai/s/clinic-booking-helper-demo-nj6u6xtxiwh9xl/sB-PcjQAM1lbcaydi7m_ilfNyZwB9qNNB222jLQYpG0

## Devpost
https://devpost.com/software/clinic-booking-helper

## Run it
Open `index.html` in any modern browser. No build step, no dependencies, no server needed. Everything runs client-side; demo requests stay in the browser session.

## Data
Clinic details were researched from clinics' own websites and public listings on Dec 14, 2026. Details that weren't published or where sources disagreed were left out rather than guessed. Each clinic card links to its source.

## Built with
HTML, CSS, JavaScript, WhatsApp deep links, calendar (.ics) reminders. Built with Muse.

## What's next
More clinics (starting with Port Harcourt), SMS reminders, a daily owner summary, and a pilot with one real small clinic.
