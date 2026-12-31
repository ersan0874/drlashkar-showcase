<h1 align="center">Dental Clinic Website & Online Booking</h1>

<p align="center"><b>Patients book online and pay a deposit; the secretary sees everything in one calendar.</b></p>

<p align="center"><b>English</b> · <a href="README.md">فارسی</a></p>

<p align="center">
  <img alt="Status" src="https://img.shields.io/badge/status-live%20%C2%B7%20private%20code-green">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white">
  <img alt="By Toraj Mohseni" src="https://img.shields.io/badge/by-Toraj%20Mohseni-blue">
</p>

![Website home page](assets/home.jpg)

This website was built for a dental clinic and is live now: [drlashkar.ir](https://drlashkar.ir). Before it, booking was by phone and by hand, and patients had nowhere to learn about the doctor and her services. Now patients see services and case photos, read articles, book online and pay their deposit on the spot; the secretary sees the calendar in the panel.

Built by [Toraj Mohseni](https://torajmohseni.ir) — design, development and maintenance are mine.

## Table of contents

- [The problem](#the-problem)
- [How it works](#how-it-works)
- [Features](#features)
- [What the admin panel can do](#what-the-admin-panel-can-do)
- [Gallery](#gallery)
- [Architecture & technology](#architecture--technology)
- [Status & roadmap](#status--roadmap)
- [FAQ](#faq)
- [Why the code is not public](#why-the-code-is-not-public)
- [Order a similar website](#order-a-similar-website)

## The problem

- Phone booking means busy lines, booking mistakes and uncertain patients.
- Deposits were taken separately from bookings and tracked by hand.
- Patients could not get to know the doctor and her services before coming; Instagram was as far as it went.
- Educational articles had nowhere to be found on Google.

## How it works

1. **The patient sees the site** — services, case photos and articles; all in Persian, right-to-left, on phone and computer.

2. **Signs in with an email code** — no password; a one-time code arrives by email and they are in.

3. **Books and pays a deposit** — picks a time and pays; the money is held until the patient completes their information, then confirmed.

4. **The secretary sees the calendar** — every booking is in the secretary's calendar; confirmation and rescheduling stay manual, under the clinic's control.

## Features

| Feature | What it gives you |
|---|---|
| Online booking | Patients book at any hour, no phone call, no waiting |
| Email-code sign-in | No password to forget; fast sign-in on the phone |
| Deposit held until details are complete | Money never gets lost and no booking is left ownerless |
| Secretary calendar | All bookings in one place; the clinic keeps final control |
| Full admin panel | Secretary and doctor manage bookings, patients, deposits and articles from one place |
| Educational articles & SEO | Patients arrive from Google, not only from Instagram |
| Persian, RTL, mobile-first | Most patients come by phone; the site is built for that |

## What the admin panel can do

The site is not just a showcase; behind it is an admin panel the secretary and the doctor use every day. It has two separate roles — doctor and secretary — each with its own account.

| Panel section | What it does |
|---|---|
| Secretary weekly calendar | Saturday-to-Friday week in Jalali dates with the state of every slot; the secretary sees at a glance which hours are taken and which are free |
| Manual booking entry | A phone or walk-in patient is booked on the spot and that hour closes for online booking; two bookings never land on the same hour |
| Confirm, cancel, reschedule | Clear, prominent actions, with a card layout on the secretary's phone |
| Patient search | Search auto-fills and locks the patient's name, mobile and email; a new patient is registered as a site member right there |
| Attendance tracking | Each booking records whether the patient showed up or not, so their history stays clear |
| Deposit management | Every deposit has its own unique amount and is matched automatically against the bank SMS; money is held until the patient completes their information, and an unclaimed payment stays for manual review |
| Articles & SEO | Articles are written in the panel, and before publishing the draft can be previewed exactly as the public page — visible only to a signed-in admin, not to Google or visitors |
| Site statistics | Traffic and site performance are visible in its own built-in stats, and the analytics ID is set from inside the panel |

## Gallery

![Services page](assets/services.jpg)
*Clinic services, each explained clearly for patients*

![Educational articles](assets/articles.jpg)
*Educational articles for Google visibility and patient trust*

![Mobile version](assets/mobile.jpg)
*The mobile version — where most patients see the site*

> Screenshots are from the live site; public pages only, no patient data.

## Architecture & technology

Next.js and TypeScript, PostgreSQL database, deployed with Docker. The interface is fully Persian and right-to-left, and pages are SEO-optimized so articles get found on Google.

```mermaid
flowchart LR
    A[Patient] --> B[Website & booking]
    B --> C[Deposit payment]
    B --> D[(PostgreSQL)]
    D --> E[Secretary calendar]
```

## Status & roadmap

- **Status:** live and in daily use at [drlashkar.ir](https://drlashkar.ir)
- **Next:** a weekly article and step-by-step SEO improvements

## FAQ

**Can you build the same for our clinic?**
Yes — with your own services, colors and workflow, not a ready-made template.

**How is the deposit payment safe?**
The money is held until the patient completes their information, then confirmed; an unclaimed payment stays for manual review.

**Does the secretary need to use the system?**
Yes, the secretary calendar is simple, and final booking confirmation stays with the clinic.

## Why the code is not public

This site was built for a specific clinic and works with patient data; its code and data are private and not published here. This page is a showcase only — you can see the site itself live: [drlashkar.ir](https://drlashkar.ir)

## Order a similar website

If your clinic still books by phone and patients cannot find you on Google, I will build this same site for you — with your own services and workflow.

Built by [Toraj Mohseni](https://torajmohseni.ir) — to order a similar website, message me via my personal site: [torajmohseni.ir](https://torajmohseni.ir)
