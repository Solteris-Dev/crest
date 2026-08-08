# Roadmap

Ideas, roughly ordered by utility-per-line. Everything here has to pass the
same filter, which is the whole reason the script is worth using:

> **login never blocks · everything degrades silently · unprivileged · ~0.2s**

A row that can hang a shell, or that needs root at render time, or that
prints an error where data belongs, doesn't ship — no matter how useful it
sounds. The wire framework exists because network rows *can* satisfy that
filter, as long as rendering only ever reads cache.

---

## Shipped

- [x] Config file (`~/.config/sys-health/config`) — forks become configs, not patches
- [x] Disk autodetect + NVMe SMART (ATA attribute rows and NVMe health logs differ)
- [x] `reboot` row — missing modules dir + pacman kernel compare, shown only when true
- [x] `pressure` row — PSI `some avg10`
- [x] The wire — cached network rows, per-row TTLs, sanitize-on-write, stale-cache guard
- [x] `sites` / `weather` / `live` (Twitch + YouTube)
- [x] Width-adaptive layout

---

## Next: infrastructure

The repo is a published tool now, so these are worth more than another row.

- [ ] **shellcheck + CI** — a 10-line GitHub Actions workflow. For a bash
      project this is *the* trust signal; it belongs before any new feature.
- [ ] **`--help` / `--version`** — it's a published command with a config
      file and no way to ask it anything.
- [ ] **`--no-wire` / `--only <row>` flags** — useful for debugging a row
      without editing config.
- [ ] **Row ordering via config** (`SH_ROWS=(uptime load gpu ...)`) — lets a
      fork reorder or drop rows without touching source. Probably the last
      structural thing needed before the script is genuinely general.
- [ ] **Non-Arch package backends** — `updates` assumes `checkupdates`,
      `reboot` assumes pacman. Both should detect apt/dnf/zypper or skip.

## Next: local rows

Cheap, no network, no new failure modes.

- [ ] **`net` row** — default interface, IP, wifi SSID + signal. Standard,
      genuinely used, no reason it isn't in already.
- [ ] **`battery` row** — `/sys/class/power_supply`; self-skips on desktops.
      The obvious gap for anyone adopting this on a laptop.
- [ ] **`temp` spread** — hottest NVMe/drive alongside CPU, since the SMART
      cache already carries per-device temperatures and nothing displays them.
- [ ] **`zram` / swap pressure** — this box runs 31 GiB of zram and the panel
      says nothing about it.
- [ ] **`btrfs`/`zfs` scrub + pool health** — for anyone running either, this
      matters more than free space. Skips silently otherwise.
- [ ] **Failed-unit detail** — `services` prints a count; the *names* of
      recently-failed units are usually what you want next.

## Next: the wire

Same contract as the shipped rows: cache-only render, per-row TTL, sanitize
on write, unknown-not-offline on ambiguity.

- [ ] **GitHub notifications / review requests** via `gh api` — reuses
      existing auth, no new credentials. Probably the highest-utility wire
      row not yet built.
- [ ] **Twitch official Helix API** as an alternative to decapi, for people
      who'd rather not tell a third party which channels they follow.
      Needs client-credentials token caching.
- [ ] **YouTube Data API** path when an API key is configured — one small
      JSON request instead of a ~190 KB scrape. Watch the quota: `search.list`
      costs 100 units against a 10k/day budget, so ~96 checks/day at the
      current TTL fits, but only just.
- [ ] **Cert expiry** for `SH_SITES` — "expires in 9 days" is the kind of
      thing you want on a banner rather than in an inbox.
- [ ] **Self-hosted service health** — a configurable JSON endpoint + jq
      path, so one row can surface anything you already monitor.
- [ ] **A headline** — one RSS/HN title. This is `fortune` (1978) with a
      network card; the lineage approves. Strictly ornamental, and the
      sanitizer matters most here since the text is fully attacker-chosen.

## Deliberately not doing

- **Animation.** Sustained cost, breaks on non-tty and in scrollback, and a
  login shell that isn't finished when it looks finished. The crest exists
  because one-shot generation gets the same delight for none of that.
- **Fake-data ornament.** A generated sparkline across the header would look
  great and would be read as a real metric. In a *health panel*, decoration
  shaped like data is a bug.
- **Random remote content by default.** Fetching arbitrary sites at login is
  a novelty that decays in about a week, and it's a standing invitation to
  print attacker-controlled bytes into a terminal. User-chosen endpoints
  compound in value; random ones don't. For offline serendipity, moon phase
  is computable and `fortune` already exists.
- **Anything requiring root at render time.** The SMART row's cache-and-timer
  split exists precisely to avoid this, and it's the pattern any future
  privileged data should follow.
