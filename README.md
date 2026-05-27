# Upwork Job Discovery Agent

AI-assisted job monitoring agent for Upwork. Watches for new postings that match your criteria, drafts personalized cover letters, and sends them to you for review before you submit anything.

Human-in-the-loop by design. The agent assists, it does not auto-submit applications.

## What it does

- **Job monitoring:** Polls Upwork for new postings based on your profile and filters
- **Smart filtering:** Configurable criteria for location, hourly rate, client history, and more
- **Cover letter drafting:** LLM generates personalized letters using your qualifications and a template
- **Email notifications:** Sends job details and draft cover letters for your review
- **Manual submission:** You edit and submit the final application yourself

## Tech stack

- Python
- Upwork API
- OpenAI GPT for cover letter generation
- Email notifications
- Configurable filters and qualification profiles

## Workflow

```
Upwork API --> fetch new jobs
      |
      v
Filter by criteria (rate, location, client history)
      |
      v
LLM drafts cover letter from qualifications + template
      |
      v
Email notification --> you review and submit manually
```

## Note

This is a portfolio summary. Production code, API keys, and personal qualifications live in a private repository.
