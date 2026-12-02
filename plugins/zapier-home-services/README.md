# Zapier for Home Services

Zapier for Home Services runs the office side of a home service or contracting business from Claude. It answers new leads, looks up jobs, quotes and invoices, chases estimates that haven't been approved, texts customers before a visit and gets more Google reviews. Do any of it once from a chat, or have Claude set it up as an automation that keeps running after the chat ends. Built for plumbing, HVAC, roofing, electrical, cleaning, landscaping, painting and remodeling companies.

## What you can ask

| Skill | Try asking |
|---|---|
| `job-lookup` | "Find the Henderson job in Jobber and add a note that the gate code is 4412." |
| `new-lead-intake` | "Whenever a new Yelp lead comes in, create a request in Jobber and text them back." |
| `estimate-follow-up` | "Which estimates from the last two weeks haven't been approved?" |
| `appointment-reminders` | "Text everyone on tomorrow's schedule a reminder with their arrival window." |
| `google-reviews` | "Ask the customers whose jobs we finished this week to leave a Google review." |
| `home-services-setup` | "I run a plumbing company. What can you take off my plate?" |

## Works with

- **Field service software:** Jobber, Housecall Pro, ServiceTitan, ServiceM8, Simpro, Workiz, Service Fusion, GorillaDesk, FieldEdge, Service Autopilot, Kickserv
- **Roofing, painting and remodeling:** JobNimbus, AccuLynx, Roofr, PaintScout, DripJobs, JobTread, Buildertrend, Procore
- **Leads and bookings:** Yelp, Angi, Thumbtack, CallRail, Facebook Lead Ads, Google Ads, BookingKoala, Urable
- **Job photos:** CompanyCam, Encircle
- **Texts and calls:** Quo, RingCentral, Twilio
- **Reviews:** Google Business Profile, Podium, Birdeye, NiceJob
- **Invoices and payments:** QuickBooks Online, Xero, Square, Stripe

Plus 10,000+ other apps on Zapier.

## Setup

1. Add Zapier for Home Services from Claude's plugin directory, or in Claude Code run `/plugin marketplace add zapier/marketplace`, then `/plugin install home-services@zapier`.
2. Sign in to Zapier when Claude asks, and connect the apps you use.
3. Say "Set me up for my business." Claude connects your field service app and a lead source, then shows tomorrow's schedule or your open estimates.

## What it sends and where

This plugin is a set of skills (plain-text instructions) plus a connection to Zapier's hosted MCP server at `https://mcp.zapier.com/api/v1/connect`. It runs no code on your computer. When you ask for something, Claude sends Zapier the details the request needs, such as a customer name, a job number or the text of a message, and Zapier passes them to the apps you connected. Zapier stores your app connections and any automations you turn on. The skills tell Claude to show you each message, record change or automation and wait for your approval before it runs.

## Privacy and support

Zapier's [privacy policy](https://zapier.com/privacy) applies. Questions: support@zapier.com.
