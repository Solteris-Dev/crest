# crest

A login banner that draws a different mark every time — and is still,
recognizably, *your machine's* mark.

```
 ╭─ system health   solteris-tower · Fri 18:30     ██▓░      ░▓██
 │                                                 █▓▒        ▒▓█
 │  uptime   8 hours, 12 minutes
 │  load     1.89  2.03  2.74  (24 cores)
 │  cpu      56°C     powersave
 │  memory   28%      17.6 / 62.4 GiB
 │  gpu      43°C     6% util   1.2 / 31.9 GiB   31W   894rpm   Radeon AI PRO R9700
 │  vm       ● win2k22   running   6 vcpu · 7.8 GiB
 │           passthrough: GeForce GTX 1060 6GB  ·  looking-glass 64 MiB
 │  disk     / 73%  ·  /home 90%  ·  ws-hdd1 69%
 │  ssd      sda ● 98% life   sdb ● 0 realloc   sdc ● 0 realloc   sdd ● 99% life
 │  services 0 failed
 │  updates  53 pending
 │  vpn      Disconnected
 │
 ╰─
```

The two-line block in the top-right corner is the **crest**. It regenerates
on every render, one shot, pure bash arithmetic — nothing animates, nothing
runs after the prompt appears.

## The crest

Lineage, honestly stolen from four traditions:

- **[OpenSSH randomart](https://pthree.org/2013/05/30/openssh-keys-and-the-drunken-bishop/)** —
  the mechanism. A drunken-bishop walk staggers across a grid; visit counts
  render as a density ramp. Randomart's purpose was "recognize this machine
  at a glance," which is literally a login banner's job.
- **[GitHub identicons](https://en.wikipedia.org/wiki/Identicon)** — mirror
  symmetry, the one trick that makes random data look designed instead of
  like line noise.
- **[Urbit sigils](https://urbit.org/blog/creating-sigils)** — the seed
  philosophy: pure randomness is undifferentiated mush, so identity anchors
  it. The seed's stable half hashes `/etc/machine-id`; the volatile half
  mixes uptime, loadavg, and `$RANDOM`. Every render differs; every render
  is still this box's mark. Run it on another machine and you get a visibly
  different *family* of crests.
- **Roguelike worldgen** — the ` ·░▒▓█` shade ramp.

The crest draws from its own violet palette lane. Green/yellow/red are
reserved for data — decoration never wears the colors that mean something.

## The panel

Everything runs unprivileged and completes in ~0.2s:

- cpu / load / memory — `/proc`, `sensors` (AMD `Tctl` and Intel
  `Package id 0` both handled)
- gpu — amdgpu sysfs (temp, util, VRAM, power, fan), one row per card;
  cards bound to vfio-pci are skipped (they belong to a guest)
- vm — libvirt guests via the **read-only** socket (`virsh -r`), which never
  trips a polkit password prompt; plus vfio-passthrough GPUs and the
  looking-glass shm buffer
- ssd — SMART from a root-written cache (see `smart/`), so the banner
  itself needs no privileges
- updates / news — cached, refreshed in the background; login never blocks

The layout adapts to the pane width: optional segments (card name, fan rpm,
looking-glass size) drop out narrowest-first, the per-drive SMART spread
collapses to a `● 4 ok · worst life 98%` summary, and the crest sits out
below 66 columns rather than wrap. No line ever exceeds the terminal width.

## Install

```sh
install -m 755 sys-health ~/.local/bin/
```

Then call it from `~/.bashrc` for top-level interactive shells:

```sh
if [ -z "$TMUX" ] && [ "${SHLVL:-1}" -eq 1 ] && command -v sys-health >/dev/null 2>&1; then
  sys-health
fi
```

For the SMART row (optional):

```sh
sudo install -m 755 smart/sys-health-smart-collect /usr/local/bin/
sudo install -m 644 smart/sys-health-smart.{service,timer} /etc/systemd/system/
sudo install -d /var/lib/sys-health
sudo systemctl enable --now sys-health-smart.timer
```

## Knobs

| Variable | Effect |
|---|---|
| `SYS_HEALTH_CREST=0` | no crest |
| `SYS_HEALTH_VM=0` | no VM section |

## Adapting to your box

This is my banner, built for my machine — a fork is expected to edit:

- the `df` targets in the **disk** row
- the drive list (`sda sdb sdc sdd`) in `smart/sys-health-smart-collect`
- the **vpn** row (expects `mullvad`) and **news** row (expects
  [`informant`](https://github.com/bradford-smith94/informant)) — both
  self-skip if the command is absent

## License

[MIT](LICENSE)
