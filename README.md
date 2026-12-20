# NSMQ LiveScore

A web-based platform designed to make following the National Science & Maths Quiz (NSMQ) easier for fans in Ghana and across the world.

NSMQ LiveScore brings contest information, live scores, and results into one accessible platform, reducing the need to search across multiple social media platforms for updates.

## Preview

**Status:** Live Netlify host is currently offline. The screenshots and demo video below were captured while the app was live.

![NSMQ LiveScore main screen](home.png.PNG)


https://github.com/user-attachments/assets/af48d6ef-713d-4a2b-85e9-20c4eeb90812

## Project Overview

NSMQ LiveScore is an independent web application developed to improve how audiences follow the National Science & Maths Quiz. It provides a centralised experience for tracking competitions, monitoring live scores, and accessing contest results.

## Key Features

* Live contest score tracking.
* Contest information and updates.
* Results monitoring.
* Administrative interface for managing score updates.
* Real-time data synchronisation.
* Mobile-friendly web interface.
* Centralised database for contest information.

## Technology Stack

* **Frontend:** HTML, CSS, and JavaScript.
* **Backend services:** Supabase.
* **Database:** PostgreSQL through Supabase.
* **Real-time updates:** Supabase Realtime.
* **Hosting:** Netlify (currently offline).
* **Development:** AI-assisted software development.

## Project Structure

* `index.html` – Main application interface.
* `contest.html` – Contest-related interface.
* `desk.html` – Administrative scoring interface.
* `login.html` – Admin login page.
* `setup.html` – Initial application configuration.
* `css/` – Styling and responsive layouts.
* `js/` – Application logic and functionality.
* `supabase/` – Database schema and seed data.

## Local Setup

1. Create a Supabase project and run `schema.sql`, then `seed.sql` from the `supabase/` folder.
2. Copy your **Supabase URL** and **anon public key** from **Supabase → Project Settings → API**.
3. Open `setup.html`, paste your Supabase URL and anon public key, enter your chosen Desk PIN, and select **Save and open live scores**.

## Purpose

The long-term vision is to develop NSMQ LiveScore into a comprehensive digital platform for NSMQ followers, with expanded statistics, school profiles, fixtures, historical results, notifications, and potential mobile applications.

## Disclaimer

NSMQ LiveScore is an independent project and is not an official National Science & Maths Quiz platform. Any future official collaboration or integration would be subject to the relevant permissions.

## Contributions

Suggestions, feedback, and contributions that can improve the platform are welcome.

Built with a vision to make following NSMQ easier for everyone.
