# FreeBlock

**Turn your free time into time with friends.**

FreeBlock is a social app that helps University of Utah students turn the gaps in their schedules into plans with other students. Our team of four built it as our senior capstone project in 2026.

**[Website](https://freeblock.org)** · **[Web app](https://app.freeblock.org)** · **[Tutorial](https://freeblock.org/tutorial/)** · **[Team](https://freeblock.org/team/)**

> This repository is a project showcase. It describes the project and my role in it, and does not contain the source code.

<p align="center">
  <img src="https://freeblock.org/assets/img/tutorial/campus_event/events_feed.webp" width="23%" alt="Campus Events feed listing university events with dates and locations">
  <img src="https://freeblock.org/assets/img/tutorial/campus_event/linked_events.webp" width="23%" alt="A campus event with a related student-hosted FreeBlock">
  <img src="https://freeblock.org/assets/img/tutorial/chat/chat_view.webp" width="23%" alt="Group chat for a study session">
  <img src="https://freeblock.org/assets/img/tutorial/recap_and_badges/recap.webp" width="23%" alt="Opening slide of the Fall 2026 semester recap">
</p>

## The problem

College schedules are full of short gaps: an hour between classes, a free afternoon, a quiet Friday night. Many students, especially new ones, spend that time alone because it is hard to see who else is free. Group chats and campus calendars help, but neither one shows who is around right now and what they are doing.

## Our solution

A **FreeBlock** is a short activity that any student can post, such as lunch at the Union, a study session, a pickup game or a hike. Other students find it, ask to join, and plan it together in a group chat. Sign-up requires a `utah.edu` email address, which keeps the community to University of Utah students.

## Features

| Feature | What it does |
| --- | --- |
| **Explore** | Browse activities as cards or on a map, filter by category, and see a feed ranked to your interests |
| **Host and join** | Post an activity with a time, place, photo and category, then approve or decline join requests |
| **Campus events** | Browse official university events and find or create FreeBlocks linked to them |
| **Chat and notifications** | Real-time group chat for every event, plus alerts for messages, requests and reminders |
| **Campus Now** | A feed of photos and videos from ongoing events, reviewed by automated moderation before going public |
| **My Schedule** | Add classes and other commitments so suggestions avoid conflicts |
| **Sharing** | Send an event link with a public preview, or design an invitation for Instagram Stories |
| **Badges and recap** | Earn badges and get a story-style recap at the end of the semester |
| **Safety** | Profile visibility, blocking, reporting and location-sharing controls |

## My role: Back-End Developer

I'm **Anshika Gupta**. I led backend development and owned the campus events feature from start to finish.

**Campus events pipeline**
- Built a Supabase Edge Function that collects University of Utah events on a weekly schedule and stores them, so the app reads from our database instead of scraping on each request.
- Added LLM-based classification through Ollama to sort events into categories, with batching and a fallback category for events the model can't place.
- Handled scraping errors, and added fallback images for events that don't have their own.

**Campus events in the app**
- Connected the data to the explore feed, category filters, event cards and detail views.
- Linked campus events to FreeBlocks, so students can find or start a group to attend with.

**Event lifecycle**
- Implemented the requested, attending, hosted and past event views, along with canceling requests and duplicating past events.
- Kept exact locations hidden until a student is confirmed to attend.
- Added event favorites, calendar downloads and post-event feedback.

**Onboarding and quality**
- Built the interactive tour of the explore, events, chat and notifications areas.
- Wrote shared data types, hooks and focused tests to support these features.

## Team

| Name | Role | Highlights |
| --- | --- | --- |
| **[Anshika Gupta](https://www.linkedin.com/in/anshikagupta2208)** | Back-End Developer | Backend development, campus events pipeline |
| **Christina Dong** | Full-Stack Engineer | Campus Now, photo and video moderation, notifications, profiles |
| **David Thatcher** | Mobile App Developer | Explore feed, real-time chat, map view, invitation designer, landing page |
| **Meena Balamurugan** | Database Engineer | Database schema, schedule-aware recommendations, My Schedule, recap and badges |

## User testing

In October and November 2026, we ran recurring feedback sessions with 15 students from four Utah universities, including commuter, graduate and international students. Their feedback led us to fix bugs, refresh pages automatically, sort notifications and add location autocomplete.

## Architecture

One Expo codebase serves iOS, Android and the web. Supabase provides the backend, and row-level security policies protect data access.

```mermaid
flowchart LR
    Students([Students]) --> Client["FreeBlock app<br/>Expo, React Native, TypeScript"]
    Client <--> Supabase["Supabase<br/>Auth, Postgres, Realtime, Storage"]
    Client --> Maps["MapLibre and MapTiler<br/>maps"]
    Cron["Scheduled jobs"] --> Edge["Supabase Edge Functions"]
    Campus["University of Utah<br/>event and term calendars"] --> Edge
    Edge <--> Ollama["Ollama<br/>event classification"]
    Edge --> Supabase
    Supabase <--> Worker["Media moderation worker"]
    Worker <--> OpenAI["OpenAI<br/>moderation"]
```

## Tech stack

| Area | Technologies |
| --- | --- |
| **App** | Expo SDK 54, React Native, React 19, TypeScript, Expo Router |
| **Backend** | Supabase (Postgres, Auth, Realtime, Storage), Edge Functions on Deno |
| **AI services** | Ollama for event classification, OpenAI for media moderation |
| **Maps and location** | MapLibre, MapTiler, Photon |
| **Landing page** | Eleventy |
| **Hosting** | Firebase Hosting |
| **Testing** | Jest, SQL tests |

## Try it

Open **[app.freeblock.org](https://app.freeblock.org)** in any modern browser. You need a `utah.edu` email address to create an account. The [tutorial](https://freeblock.org/tutorial/) walks through each feature with screenshots. The iOS and Android apps are not published in the app stores.

## Contact

Questions about the project or my work on it? Connect with me on [LinkedIn](https://www.linkedin.com/in/anshikagupta2208) or [GitHub](https://github.com/Anshi2208).
