# Zapier for Sales

Zapier for Sales lets a rep or sales team work leads and deals from Claude. It finds and updates contacts and deals, texts new leads within minutes, logs call notes to the CRM, creates deals when a meeting is booked and tracks proposals until they're signed. Do any of it once from a chat, or have Claude set it up as an automation that runs for every new lead or booked meeting.

## What you can ask

| Skill | Try asking |
|---|---|
| `lead-lookup` | "Find Dana Price in Follow Up Boss and add a note about today's showing." |
| `new-lead-follow-up` | "When a new lead comes into Pipedrive, text them within five minutes and create a call task." |
| `meeting-booked` | "When someone books a demo on Calendly, create the deal in HubSpot and post it in Slack." |
| `call-logging` | "Log my Fathom call summaries from yesterday as notes on the matching Salesforce opportunities." |
| `proposal-tracking` | "Which PandaDoc proposals sent this month are still unsigned?" |
| `sales-setup` | "I'm a sales rep on Pipedrive. What can you do?" |

## Works with

- **CRMs:** Follow Up Boss, Salesforce, HubSpot, Pipedrive, Close, Zoho CRM, LeadConnector, Copper, Freshsales, Attio, Lofty, kvCORE
- **Calls, texts and notes:** Quo, Twilio, RingCentral, Aircall, Dialpad, JustCall, Plaud, Fathom, Fireflies.ai, Gong
- **Meetings:** Calendly, Chili Piper, SavvyCal, Zoom
- **Proposals and payments:** PandaDoc, Docusign, Proposify, Stripe
- **Prospecting:** Apollo, Outreach, Salesloft, Instantly

Plus 10,000+ other apps on Zapier.

## Setup

1. Add Zapier for Sales from Claude's plugin directory, or in Claude Code run `/plugin marketplace add zapier/marketplace`, then `/plugin install sales@zapier`.
2. Sign in to Zapier when Claude asks, and connect the apps you use.
3. Say "Set me up for sales." Claude connects your CRM, phone and calendar, then shows today's new leads or booked meetings.

## What it sends and where

This plugin is a set of skills (plain-text instructions) plus a connection to Zapier's hosted MCP server at `https://mcp.zapier.com/api/v1/connect`. It runs no code on your computer. When you ask for something, Claude sends Zapier the details the request needs, such as a lead's name, a deal ID or the text of a message, and Zapier passes them to the apps you connected. Zapier stores your app connections and any automations you turn on. The skills tell Claude to show you each message, record change or automation and wait for your approval before it runs.

## Privacy and support

Zapier's [privacy policy](https://zapier.com/privacy) applies. Questions: support@zapier.com.
