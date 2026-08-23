# Changelog

All notable changes to Stacklight. The App Store listing carries the
same notes per release.

## 1.0.2 (August 2026)

### Unraid

- Docker containers on the detail screen: every container with its
  state and Docker's own status line ("Up 6 days"), running ones
  first, plus a running count on the dashboard card.
- Notifications now show their actual content: subject, description,
  and time for every unread warning and alert, alerts first. Details
  are only fetched when the server reports something unread, so a
  quiet box costs nothing extra.
- The server version displays correctly on Unraid 7 (the field moved
  in the newer Unraid API).

Both features came from a user request made two days before this
release.

## 1.0.1 (August 2026)

- Unraid: fixed the HTTP 400 some servers hit on refresh. Stacklight
  now queries Unraid in small independent sections, so a field one
  API version doesn't know can't take down the whole card, and any
  remaining error names the exact field. Thanks to the Unraid user
  who reported it and ran the diagnostics.
- Sonarr / Radarr / Lidarr / Readarr: the summary line no longer says
  "Healthy" next to an error count.
- Connection handling hardened for setups behind reverse proxies.
- You can now rate Stacklight from Settings.

## 1.0.0 (July 28, 2026)

Initial release. 23 integrations across servers and NAS, networking,
media, documents, monitoring, and smart home. iPhone, iPad, and Apple
Watch. No backend, no account, no analytics. Free for up to 3
services; one-time Pro unlock for unlimited.
