# Stacklight

Native iOS and Apple Watch dashboard for your homelab.

23 integrations. No servers. No analytics. No account.

[**Download on the App Store →**][app-store]

[![Web](https://img.shields.io/badge/web-stacklightapp.com-0a84ff?style=flat-square)](https://stacklightapp.com)
[![Privacy](https://img.shields.io/badge/data%20collected-none-22c55e?style=flat-square)](https://stacklightapp.com/privacy/)
[![Pricing](https://img.shields.io/badge/Pro-%249.99%20one--time-1f2937?style=flat-square)](https://stacklightapp.com)
[![Feedback](https://img.shields.io/badge/feedback-public%20tracker-orange?style=flat-square)](https://github.com/stacklightapp/feedback/issues)

## Screenshots

| Dashboard | TrueNAS detail | Pi-hole detail | Apple Watch |
|:---:|:---:|:---:|:---:|
| ![Dashboard](assets/screenshots/dashboard.png) | ![TrueNAS](assets/screenshots/truenas.png) | ![Pi-hole](assets/screenshots/pihole.png) | ![Apple Watch](assets/screenshots/watch.png) |

## What it is

A typed HTTP client over your stack. Stacklight is a status panel and remote control for self-hosted services you already run. Talks directly to each service's API. Renders a glanceable dashboard on iOS, iPad, and Apple Watch.

## Integrations

| Servers & NAS | Network | Media & Downloads | Documents & Photos | Monitoring | Other |
|---|---|---|---|---|---|
| TrueNAS Scale<br>Synology DSM<br>Unraid<br>Proxmox VE<br>Docker (Portainer)<br>Linux host (Glances) | Pi-hole<br>AdGuard Home<br>Nginx Proxy Manager<br>OPNsense | Plex<br>Jellyfin<br>Sonarr / Radarr / Lidarr / Readarr / Prowlarr<br>Overseerr / Jellyseerr<br>qBittorrent<br>Transmission | Immich<br>Paperless-ngx | Uptime Kuma<br>Scrutiny<br>Bitaxe | Home Assistant<br>Gitea / Forgejo |

23 total. New integrations on a regular cadence.

## What's new

**1.0.2** adds Docker containers to the Unraid detail screen (state +
status for every container) and full notification contents (subject,
description, time for unread warnings and alerts). Both were user
requests, shipped two days after they were made.

**1.0.1** fixed the Unraid HTTP 400 some servers hit on refresh:
queries are now sectioned per data type, so one field an API version
doesn't know can't take down the whole card.

Full history: [CHANGELOG.md](CHANGELOG.md)

## Privacy

- No backend. Stacklight has no servers.
- No analytics, no telemetry, no third-party SDKs.
- Credentials live in iOS Keychain, never transmitted off-device.
- Configuration syncs through your own iCloud account, not Stacklight's.

Full policy: [stacklightapp.com/privacy/](https://stacklightapp.com/privacy/)

## Feedback and bug reports

- Public issue tracker: [stacklightapp/feedback][feedback]
- Email: [support@stacklightapp.com](mailto:support@stacklightapp.com)

[app-store]: https://apps.apple.com/app/stacklight-homelab-monitor/id6772347262
[feedback]: https://github.com/stacklightapp/feedback/issues
