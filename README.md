# ProLinkHub — HVAC Field Sales Automation Platform

![ProLinkHub Sales Flywheel](assets/Screenshot%202026-07-20%20114404.png)

> A proprietary Sales OS that centralizes lead management, follow-up workflows, opportunity recovery, and field-sales operations.


**Role:** Freelance Full-Stack Developer & Automation Engineer  
**Client:** William Macon, CEO — ProLinkHub.ai / R.S. Andrews–Bardi  
**Stack:** n8n · Supabase · Twilio · Claude API (OCR + Voice) · Lovable · APITemplate  
**Live site:** https://prolinkhub.ai


## The Problem

R.S. Andrews–Bardi's HVAC field sales team had no unified system to track jobs, calculate commissions, or keep sales reps updated in real time. Commission calculations were manual and error-prone, job documentation was scattered, and reps had no live visibility into their own activity or earnings.

## What I Built

A full automation backbone connecting the field sales workflow end-to-end:


Commission Engine — a custom n8n workflow that automatically calculates and tracks sales rep commissions based on job data, removing manual spreadsheet work entirely.
Supabase Integration — REST API layer acting as the system of record for jobs, reps, and commission data.
Twilio SMS Automation — automated notifications keeping reps and management updated on job status and commission events.
Claude API (OCR + Voice Recap) — processes scanned job documents via OCR and generates voice recap summaries, cutting down manual data entry after each job.
Automated PDF Generation — job reports and commission statements generated automatically via APITemplate.
Lovable Frontend — a real-time activity log dashboard so the sales team can see commissions and job status update live, no refresh needed.


## Outcome

The sales team moved from manual, delayed commission tracking to a live, automated system — reducing admin overhead and giving reps real-time visibility into their own performance and earnings.

## Architecture Notes

The system is built as a set of coordinated n8n workflows triggered by Supabase webhooks, with Claude API calls handling unstructured input (scanned docs, voice notes) and converting them into structured job records. The Lovable frontend polls Supabase in real time to reflect activity as it happens.


This is a case study for a proprietary client project — source code is not public due to client confidentiality. Happy to walk through the architecture or demo the live activity log o

## Confidentiality

This is a proprietary client project. Source code, private workflows, customer data, and business metrics are not public. I can walk through the architecture and implementation approach during an Upwork consultation.

**[Hire me on Upwork](https://www.upwork.com/freelancers/moveofgod)**
