# Opportunity Tracker

**Problem:** I kept missing internships, scholarships, competitions and conference deadlines.

## What it does
- **24 n8n workflows** watch about **21 sources** and have tracked **1,860+ opportunities**.
- Every new item is **scored for fit** and sent to **Telegram**. Telegram always gets everything, on purpose.
- A **filter layer lives in LifeOS** (field, remote or on-site, type, eligibility, deadline window), so I choose what to see without losing anything.
- A **local LLM (LM Studio)** can explain why an item matches me, so nothing leaves my machine.
- Deadline reminders and a weekly digest.
- A small API so my future master assistant (JARVIS) can read and act on it.

## Stack
n8n, SQLite, Telegram Bot API, LM Studio, running on my own Raspberry Pi.

*Source: closed, kept on my machine and server. Built with Claude Code under my direction; I decided the sources, the "send everything" rule and the filter design.*
