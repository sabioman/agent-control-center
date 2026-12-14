---
title: Static site with n8n for the contact form
type: Decision
status: Current
project: PRJ-1
date: 2026-12-08
decided_by: Owner
---
## Options
1. Keep the CMS.
2. Static site; form posts to an n8n webhook that writes to the CRM and alerts on Telegram.

## Decision
Option 2.

## Why
Faster, cheaper to host, and every lead is logged. The webhook validates the payload and uses header auth.
