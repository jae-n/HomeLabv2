# Hermes Job Search Assistant

A daily job search that finds one good software role, builds a tailored resume, and sends both to your phone. **It never applies for jobs on its own.**

## Stack

- Proxmox host with an LXC container running [Hermes Agent](https://github.com/NousResearch/hermes-agent), tested with v0.23.6.
- [career-ops-hermes](https://github.com/starMagic/career-ops-hermes), a community port of career-ops 1.9.0.
- ntfy for push notifications.
- Tailscale Serve for private resume downloads.
- Git 2.47, Node.js 22, npm 12.

Placeholders used throughout this documentation:

- `<CTID>` – Proxmox container ID.
- `<TOPIC>` – private ntfy topic.
- `<HOST>.<TAILNET>` – Tailscale MagicDNS hostname.
- `<JOB_ID>` – Hermes cron job ID.

## 1. Install career-ops

Run as the `hermes` user:

```bash
cd ~
git clone https://github.com/starMagic/career-ops-hermes.git
cd career-ops-hermes
npm install
```

During installation, `npm install` reported one high-severity vulnerability. It has not been reviewed with `npm audit`.

Install the browser dependencies as root. From the Proxmox host:

```bash
pct enter <CTID>
```

Inside the container:

```bash
cd /home/hermes/career-ops-hermes
npx playwright install-deps chromium
chown -R hermes:hermes /home/hermes/career-ops-hermes
su - hermes
```

Continue as `hermes`:

```bash
cd ~/career-ops-hermes
npx playwright install chromium
./install.sh
```

The installation script installs 17 skills.

Start Hermes:

```bash
hermes
```

## 2. Configure the Profile

Inside Hermes, provide your resume and have it create `cv.md`.

Update the relevant profile files, including:

- `config/profile.yml`
- `config/portals.yml`
- Other related profile configuration files.

Review every generated claim before using the profile. The assistant must only use facts supported by your actual resume and experience.

Keep your personal resume and profile files out of the public repository.

## 3. Restore Missing Files

The community port was missing several scripts. These were restored from the upstream `career-ops-v1.9.0` tag:

- `scan.mjs`
- `liveness-browser.mjs`
- `liveness-core.mjs`
- `generate-pdf.mjs`

The file `data/pipeline.md` also had to be created.

The restored scanner could not read the nine defense-company career sites tested. The daily workflow therefore uses web search instead.

This is a limitation of the tested setup, not a guarantee that every employer's career site will fail.

## 4. Configure ntfy Notifications

Generate a private topic and add it to the Hermes environment file.

Run once as `hermes`:

```bash
T="hermes-$(openssl rand -hex 12)"

printf 'NTFY_TOPIC=%s\nNTFY_ALLOWED_USERS=%s\nNTFY_HOME_CHANNEL=%s\n' \
  "$T" "$T" "$T" >> ~/.hermes/.env

echo 'API_SERVER_HOST=127.0.0.1' >> ~/.hermes/.env
```

Install and restart the Hermes gateway if needed:

```bash
hermes gateway install
hermes gateway restart
```

Subscribe to the generated topic in the ntfy app and send a test notification:

```text
hello
```

`API_SERVER_HOST=127.0.0.1` configures the command-capable API to listen on the local loopback interface rather than a network interface.

Check the listening address:

```bash
ss -ltn | grep 8642
```

Do not publish `~/.hermes/.env` or the generated ntfy topic.

## 5. Configure the Daily Job

Create a Hermes cron job with these settings:

- Schedule: 8:00 AM.
- Timezone: `America/Chicago`.
- Working directory: `/home/hermes/career-ops-hermes`.
- Skill: `career-ops-shared`.

Edit the generated job:

```bash
hermes cron edit <JOB_ID> --deliver ntfy --prompt "Web-search for open Software Engineer II / Level 2 / P2 jobs in DFW at any company. Include only defense roles or roles requiring or preferring a clearance. Open each link to verify it is open. Skip jobs already in data/pipeline.md and record new ones. Pick only the single best fit and make its CV PDF in output/ using only facts from cv.md. Write reports/today.md. Reply in under 4000 characters: title, company, location, clearance, score, unmet requirements, job link, and https://<HOST>.<TAILNET>.ts.net:8443/ followed by the PDF filename. If nothing fits, say so. Never apply."
```

Test the job manually:

```bash
hermes cron run <JOB_ID>
```

The job is instructed to search, verify, select, and prepare a resume. It must not submit applications.

## 6. Configure Private Resume Downloads

The resume PDFs are served from the container through a local HTTP server and exposed privately through Tailscale Serve.

On the Proxmox host:

```bash
pct set <CTID> --dev0 /dev/net/tun
pct reboot <CTID>
pct enter <CTID>
```

Install Tailscale inside the container:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

As the `hermes` user, create a user-level systemd service:

```bash
export XDG_RUNTIME_DIR=/run/user/$(id -u)

mkdir -p ~/.config/systemd/user

cat > ~/.config/systemd/user/cv-files.service <<'EOF'
[Service]
ExecStart=/usr/bin/python3 -m http.server 8800 --bind 127.0.0.1 --directory %h/career-ops-hermes/output
Restart=on-failure

[Install]
WantedBy=default.target
EOF
```

Enable the service:

```bash
systemctl --user daemon-reload
systemctl --user enable --now cv-files
```

As root inside the container, configure Tailscale Serve:

```bash
tailscale serve --bg --https=8443 8800
```

Enable Serve when prompted. Leave Funnel disabled.

The resulting URL follows this format:

```text
https://<HOST>.<TAILNET>.ts.net:8443/
```

Tailscale Serve provides access to devices authorized on your tailnet. It is not intended to be a public download link. Keep tailnet membership and access controls restricted to trusted devices and users.

## 7. Send the Resume Through ntfy

As `hermes`, subscribe to `<TOPIC>-cv` in the ntfy app.

Create the notification script:

```bash
cat > ~/send-cv.sh <<'EOF'
#!/bin/bash

T=$(grep '^NTFY_TOPIC=' ~/.hermes/.env | cut -d= -f2)
F=$(basename "$(ls -t ~/career-ops-hermes/output/*.pdf | head -n 1)")

curl -fsS \
  -H "Title: Latest resume" \
  -H "Filename: $F" \
  -H "Attach: https://<HOST>.<TAILNET>.ts.net:8443/$F" \
  -d "$F" \
  "https://ntfy.sh/$T-cv" >/dev/null && echo "Sent $F"
EOF

chmod +x ~/send-cv.sh
```

Schedule the notification for 8:20 AM, but only if a PDF was created within the last 30 minutes:

```bash
(crontab -l 2>/dev/null; echo '20 8 * * * [ -n "$(find ~/career-ops-hermes/output -name "*.pdf" -mmin -30)" ] && ~/send-cv.sh') | crontab -
```

The schedule assumes the container clock uses Central time. Verify it:

```bash
date
```

The notification contains the resume filename and a private Tailscale Serve attachment URL.

## 8. Daily Workflow

1. Read the 8:00 AM job-search notification.
2. Review the job description and confirm the position is still open.
3. Connect to Tailscale.
4. Open the resume PDF using the provided private link.
5. Review the tailored resume for accuracy.
6. Apply manually on the employer's website if the position is suitable.

The assistant prepares job-search materials but does not apply, submit applications, or make employment decisions.

## 9. GitHub Security

Keep the following files and directories out of a public repository:

- `~/.hermes/.env`
- `cv.md`
- `config/profile.yml`
- `config/portals.yml`
- `output/`
- `reports/`
- `data/`
- Generated resume PDFs.
- Private ntfy topics.
- Real Tailscale hostnames and tailnet names.
- Personal information and job-search history.

Example `.gitignore` entries:

```gitignore
.env
*.env
cv.md

config/profile.yml
config/portals.yml

output/
reports/
data/

*.pdf
```

The actual Hermes environment file is stored under the user's home directory, outside the project. Do not copy it into the repository.

Review Git history as well as the current files before publishing. `.gitignore` does not remove secrets that were already committed.

