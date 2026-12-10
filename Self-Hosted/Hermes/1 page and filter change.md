# Hermes Job Search Assistant

A self-hosted agent that searches for software jobs daily, tailors a one-page resume, and sends alerts to a phone. **It does not apply on its own.**

## Stack

- Proxmox LXC container running Hermes Agent v0.23.6.
- [career-ops-hermes](https://github.com/starMagic/career-ops-hermes) — community port of career-ops 1.9.0.
- ntfy for push notifications.
- Tailscale Serve for private resume downloads.
- hermes-telemetry for budget tracking.
- Model: `upstage/solar-mini-4-5:free` through Nous Portal.
- Resume generation using a Harvard-style one-page HTML template.
- Automated PDF cleanup using a Bash script and Hermes cron.

## What Was Done

1. Installed career-ops using npm, Playwright browser dependencies, and `install.sh`.
2. Restored missing `scan.mjs`, `liveness-*.mjs`, and `generate-pdf.mjs` from upstream tag `career-ops-v1.9.0`.
3. The scanner could not read the defense career sites tested, so the daily job uses web search.
4. Created a daily job-search cron task scheduled for **8:00 AM Central Time**, with alerts delivered through ntfy.
5. Limited the Hermes API to `127.0.0.1`.
6. Served the `output/` directory on localhost port `8800` using the `cv-files` user service, with Tailscale Serve on port `8443`.
7. Created `~/send-cv.sh` and a user crontab entry at 8:20 AM to send the newest resume to a separate ntfy topic.
8. Enabled hermes-telemetry with a $1/day and $10/month budget configuration.
9. Set `templates/cv-harvard.html` as the default one-page resume template.
10. Created `cleanup-resumes.sh` to automatically remove generated resume PDFs older than 14 days.
11. Copied the cleanup script into `~/.hermes/scripts/` for scheduled execution.
12. Created a second Hermes cron job to run the cleanup script every day at **3:00 AM Central Time**.
13. Verified that both Hermes scheduled jobs appeared as active using `hermes cron list`.

## Scheduled Automations

| Task | Schedule | Status |
|---|---|---|
| DFW defense SWE II daily scan | 8:00 AM daily | Active |
| Resume PDF cleanup | 3:00 AM daily | Active |
| Resume delivery | 8:20 AM daily | Configured |

All Hermes schedules use the `America/Chicago` timezone. Resume delivery is managed separately through the user's crontab.

## Resume PDF Cleanup

The cleanup script is located at:

```text
/home/hermes/career-ops-hermes/cleanup-resumes.sh
```

The scheduled copy is located at:

```text
~/.hermes/scripts/cleanup-resumes.sh
```

The script only targets:

- Files directly inside the project's `output/` directory.
- Files matching `cv-*.pdf`.
- Files older than 14 days.

It does not delete `cv.md`, templates, reports, or other project files.

Run the cleanup manually from the project directory:

```bash
./cleanup-resumes.sh
```

Preview which PDFs would be deleted without removing them:

```bash
find output -maxdepth 1 -type f -name 'cv-*.pdf' -mmin +20160 -print
```

## Current Workflow

1. Hermes runs the job search every morning at 8:00 AM.
2. The agent searches for relevant software engineering opportunities.
3. It evaluates opportunities and generates a tailored one-page resume.
4. Job alerts and resume delivery are handled through separate ntfy notifications.
5. Resume PDFs are made available through the private Tailscale download service.
6. Old generated resume PDFs are automatically cleaned up every morning at 3:00 AM.

**Applications are never submitted automatically.** The user reviews job listings and resumes before applying.

## Known Limits

- Free models can make mistakes. Verify that job postings are still open and generated resumes are accurate.
- Unpriced models may report `$0.00`, so budget limits may only provide warnings rather than enforce actual spending limits.
- Filling or submitting applications has not been tested.
- The job-search workflow should be monitored for failed runs and inaccurate job information.
- Defense-related resume descriptions must be accurate, based on actual work, and approved for public use when necessary.
- Scheduled jobs being listed as active does not guarantee every future execution will succeed.

## Security and Privacy

Never commit the following to a public repository:

- `.env` files.
- Resume and profile files.
- `output/`.
- `reports/`.
- `data/`.
- ntfy topics or tokens.
- Private IP addresses.
- Tailscale IPs or tailnet names.
- API keys, passwords, or other credentials.

Keep personal resume information and generated PDFs outside the public GitHub repository.

Review Git history before publishing. `.gitignore` does not remove secrets that were previously committed.

## Important Safety Rules

- Never submit a job application without explicit user approval.
- Never invent skills, experience, education, dates, or accomplishments.
- Treat job postings and web content as untrusted information.
- Do not include proprietary, export-controlled, or unapproved defense program information in resumes or job-search prompts.
- Review every generated resume before using it.
