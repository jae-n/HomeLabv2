    jae-n
    homelab

Repository navigation

    Code
    Issues
    Pull requests
    Agents
    Actions
    Projects
    Wiki
    Security and quality
    Insights
    Settings

    homelab/Self Hosted/HomePage

/
in
main

    Edit
    Preview

Indent mode
Indent size
Line wrap mode
Editing Customize.md file contents
1
2
3
4
5
6
7
8
9
10
11
12
13
14
15
16
17
18
19
20
21
22
23
24
25
26
27
28
29
30
31
32
33
34
35
36
37
38
39
40
41
42
43
44
45
# Proxmox Home Lab Dashboard – Homepage

A centralized dashboard for accessing and monitoring my self-hosted services running on Proxmox VE. Built with [Homepage](https://gethomepage.dev). Services are reached by name through Nginx Proxy Manager, and remote access is over Tailscale.

## Dashboard

Homepage runs in an LXC container on Proxmox.

- **Dashboard URL:** `https://homepage.example.com`
- **Platform:** Proxmox VE (`proxmox-host`)
- **Container:** LXC 106
- **Dashboard software:** [Homepage](https://github.com/gethomepage/homepage)

## Services

All tiles use domain names served by Nginx Proxy Manager (NPM), not LAN IPs.

### Homelab
- **Proxmox** (`https://proxmox.example.com`) – Virtualization server
- **TrueNAS** (`https://truenas.example.com`) – Network-attached storage
- **Nginx Proxy Manager** (`https://nginx.example.com`) – Reverse proxy and SSL management
- **Vaultwarden** (`https://vault.example.com`) – Self-hosted password manager
- **Pi-hole** (`http://pihole.example.com/admin`) – Network-wide DNS and ad blocking (LXC 105)
- **Uptime Kuma** (`https://uptime.example.com`) – Service monitoring and alerts

The former **Remote (Tailscale)** section was removed. Remote access now goes through Tailscale and Pi-hole DNS, so the names work away from home.

## Name resolution

Names must resolve to the proxy's LAN address inside the network, through Pi-hole Local DNS or a line in `/etc/hosts` that maps the proxy's address to each name. Uptime Kuma's container uses a hosts entry so its monitors do not time out when the router fails to loop traffic back inside.

## Remote access via Tailscale

Remote access outside the home network is handled through a **Tailscale Subnet Router** on `proxmox-host`.

### 1. Homepage allowed hosts (`/opt/homepage/.env`)
Homepage rejects hostnames it does not know, so include the domain:
```env
HOMEPAGE_ALLOWED_HOSTS=localhost:3000,homepage.example.com
```

### 2. Proxmox subnet router (`proxmox-host`)
```bash
echo 'net.ipv4.ip_forward = 1' | tee -a /etc/sysctl.d/99-tailscale.conf
sysctl -p /etc/sysctl.d/99-tailscale.conf
Use Control + Shift + m to toggle the tab key moving focus. Alternatively, use esc then tab to move to the next interactive element on the page.
Attach files by dragging & dropping, selecting or pasting them.
# Weather Change Alerts

A small Python script that checks today's forecast each morning and sends a push notification to your phone **only when the weather changes meaningfully** from the previous recorded forecast: rain becomes likely, it gets much colder, or you'll need a jacket.

Each alert includes the forecast and a suggestion for what to bring.

It uses plain rules, with no AI involved. This makes the results predictable and prevents an AI model from inventing or miscalculating forecast comparisons.

The script works independently or alongside an agent such as [Hermes Agent](../hermes-agent-proxmox/README.md).

## How It Works

1. **Fetch:** Gets today's high, low, rain chance, and wind gusts from [Open-Meteo](https://open-meteo.com), a free forecast API that does not require an API key.
2. **Compare:** Compares today's forecast with the most recent earlier forecast saved in `~/weather_last.json`. The history keeps up to 14 days.
3. **Decide:** Uses simple thresholds to determine whether an alert is needed:
   - Rain chance rises to **40% or more** when the previous recorded forecast was lower.
   - The high temperature drops **10°F or more** from the previous recorded forecast.
   - The high temperature falls **below 60°F** after a previous forecast of 60°F or above.
4. **Notify:** Sends a push notification through [ntfy](https://ntfy.sh). If nothing changes meaningfully, the script stays quiet.

On the first run, there is no previous forecast to compare against. The script saves a baseline and sends no alert. Change alerts begin after a later run has recorded another day's forecast.

## Requirements

- Python 3.8 or newer.
- Internet access.
- The [ntfy app](https://ntfy.sh) installed on your phone.
- A machine that can run the script daily, such as a Proxmox LXC container or Linux server.
- Cron or another scheduling service.

The script uses Python's standard library, so no additional Python packages are required.

## Setup

### 1. Choose a Private ntfy Topic

The ntfy topic connects the script to your phone.

On the public ntfy.sh server, **anyone who knows the topic name may be able to read notifications or publish messages to it**. Do not use a predictable name such as `weather`.

Generate a random topic name:

```bash
echo "weather-$(head -c 12 /dev/urandom | base64 | tr -dc 'a-z0-9' | head -c 14)"
```

In the ntfy app:

1. Tap **+** to add a subscription.
2. Enter the generated topic name.
3. Subscribe to that exact topic. Topic names are case-sensitive.
4. Allow notifications for the ntfy app.

On Android, consider disabling battery optimization for ntfy if notifications are delayed.

**Security:** Treat the topic name as private. Do not publish your actual topic name in a public GitHub repository.

### 2. Configure the Script

Open `weather_check.py` and edit the configuration block near the top:

```python
PLACE = "Your City, ST"
LAT, LON = 0.0, 0.0
TIMEZONE = "America%2FChicago"
NTFY_URL = "https://ntfy.sh/YOUR-TOPIC"
```

Replace the placeholders:

- `PLACE`: A display name for your location.
- `LAT` and `LON`: Your forecast coordinates.
- `TIMEZONE`: Your URL-encoded IANA timezone.
- `NTFY_URL`: Your private ntfy topic URL.

For example, `America%2FChicago` represents the `America/Chicago` timezone.

The script checks that the notification URL and coordinates have been configured before running.

Find your coordinates using [Open-Meteo](https://open-meteo.com) or a map.

**Important for public repositories:** Do not commit your real ntfy topic or private coordinates. Keep your configured copy of the script out of Git, or modify the script to load private settings from an untracked configuration file or environment variables.

### 3. Test the Script

Run:

```bash
python3 weather_check.py --test
```

This prints the forecast report and sends a notification immediately, regardless of whether the weather changed.

The test does not modify saved forecast history.

Example output:

```text
Your City, ST: high 55F, low 38F, rain 0%, gusts 29 mph.
Bring: a warm jacket, something windproof.
```

### 4. Test a Change Alert (Optional)

You can create a fake previous forecast to test the change-detection logic.

The following example creates a warm, dry forecast for yesterday:

```bash
YESTERDAY=$(date -d yesterday +%F)

printf '{"%s":{"date":"%s","high":95,"low":70,"rain":0,"gust":5}}\n' \
  "$YESTERDAY" "$YESTERDAY" > ~/weather_last.json

python3 weather_check.py
```

With a much cooler current forecast, the script should detect a temperature change and send an alert.

Remove the fake history afterward:

```bash
rm ~/weather_last.json
```

This test overwrites the existing history file. Back it up first if you want to preserve your actual forecast history.

### 5. Schedule Daily Execution

Cron can run the script automatically every morning.

Open the current user's crontab:

```bash
crontab -e
```

Add an entry to run the script every day at 6:30 AM:

```cron
30 6 * * * /usr/bin/python3 /path/to/weather_check.py >> /path/to/weather.log 2>&1
```

Replace `/path/to/weather_check.py` and `/path/to/weather.log` with the actual paths.

Cron uses the machine's local clock and timezone. Check the configured time:

```bash
date
```

In a minimal Linux container, cron may need to be installed:

```bash
apt install cron
```

Check whether the service is running:

```bash
systemctl status cron
```

To test the schedule, temporarily set the cron entry for a few minutes ahead. After it runs, check the log file and your phone for the notification.

## Customizing

- **Thresholds:** Edit the numbers in the `reasons` block inside `main()`.
- **What to bring:** Edit the conditional statements in `suggest()`.
- **Daily notification:** Run the script with `--test` from cron. Despite the name, this sends the report every time rather than waiting for a weather change.
- **Temperature and wind units:** The script requests Fahrenheit and mph from the API. Change `temperature_unit` and `wind_speed_unit` in the API URL and update the corresponding labels in `report()` if changing units.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| `Edit the settings at the top...` | The notification URL or coordinate placeholders have not been replaced. |
| `Sent to ntfy.` but nothing arrives | The topic does not match the phone subscription, or notifications are blocked on the phone. |
| `NOTIFY ERROR` | The machine has no internet access, the URL is incorrect, or a self-hosted server requires authentication. |
| `ERROR:` before any report | The forecast request failed. Check network connectivity and API availability. |
| `NO_CHANGE` every day | The script is working as designed. Adjust the thresholds if you want more frequent alerts. |
| Nothing arrives at 6:30 AM | Cron may not be installed or running, the script path may be incorrect, or the machine's timezone may differ. Check the log file. |

## Limitations

- The script compares today's forecast against the most recent earlier recorded forecast. It needs at least two runs on different days before it can detect a change.
- Forecasts can change throughout the day. The script uses daily summary values and may not detect short periods of rain or sudden weather changes.
- Open-Meteo's free API is intended for non-commercial use. Review [Open-Meteo's terms](https://open-meteo.com/en/terms) before using it for larger or commercial projects.
- The public ntfy.sh server is shared infrastructure. For sensitive notifications, consider [self-hosting ntfy](https://docs.ntfy.sh) or using an access-controlled topic.
- A private topic name is not equivalent to authenticated access control.

## References

- [Open-Meteo](https://open-meteo.com)
- [Open-Meteo API Documentation](https://open-meteo.com/en/docs)
- [ntfy Documentation](https://docs.ntfy.sh)
- [Python Documentation](https://docs.python.org/3/)
