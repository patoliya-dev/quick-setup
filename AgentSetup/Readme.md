# openbot-newserver-setup.sh

One idempotent script that turns a fresh Ubuntu/Debian machine into the same
kind of box as the reference host: **OpenBot + opencode + a multi-account fleet
dashboard + RustDesk with a fixed password**. The fleet dashboard and the guard
scripts are embedded in the file and integrity-checked at startup.

Install it straight from GitHub with one `curl` command — see
[Install straight from GitHub](#install-straight-from-github).

## What it sets up

| #   | Phase                 | Result                                                                                       |
| --- | --------------------- | -------------------------------------------------------------------------------------------- |
| 1   | OpenBot hosted server | `/opt/OpenBot`, `openbot.service`, signed in with a claim (or left for `sudo openbot login`) |
| 2   | OpenBot Fleet         | dashboard on `:9120`, `fleet` CLI, root agent over a unix socket                             |
| 3   | Guards                | nightly 06:00 restart + memory guard every 2 min (user timers, no sudo)                      |
| 4   | opencode              | CLI in `~/.opencode/bin` for the owner, symlinked to `/usr/local/bin/opencode`               |
| 5   | RustDesk              | system package + service, permanent password set and verified, one-time password off         |

No Hermes install. No pre-built `openbot2`: the first **Create instance** in the
dashboard synthesizes its clone template from `/opt/OpenBot` automatically.

Every OpenBot instance provisions its own agent runtime (opencode) inside the
account's HOME — that is OpenBot's job, not this script's. Phase 4 is the
standalone opencode CLI for the human owner.

## Requirements

- Ubuntu 22.04/24.04 or Debian 12+, systemd, x86_64 or arm64
- root (`sudo`), outbound HTTPS
- `curl` (preinstalled on stock Ubuntu/Debian; the preflight needs it before apt runs)
- 8 GiB+ RAM for two instances (each is ~1 GiB idle, several GiB under load)
- RustDesk needs a display to _show_: a desktop session, or the packaged
  service for login-screen access. Pass `--no-rustdesk` on a headless box.

## Install straight from GitHub

No clone, no `scp`. Fetch the installer to a temp file and run it — the claim is
read from **stdin**, so the script has to be a file, not a pipe (see below).

```bash
# with a claim (app: Add server -> Other options -> New server on another computer)
tmp="$(mktemp)" && curl -fsSL \
  https://raw.githubusercontent.com/patoliya-dev/quick-setup/master/AgentSetup/openbot-newserver-setup.sh \
  -o "$tmp" && printf '%s\n' '<claim>' \
  | sudo bash "$tmp" --rustdesk-password 'Kite7Harbor'; rm -f "$tmp"

# without a claim — sign in later with the email code
tmp="$(mktemp)" && curl -fsSL \
  https://raw.githubusercontent.com/patoliya-dev/quick-setup/master/AgentSetup/openbot-newserver-setup.sh \
  -o "$tmp" && sudo bash "$tmp" --rustdesk-password 'Kite7Harbor'; rm -f "$tmp"
```

The command above sets RustDesk's permanent password to `Kite7Harbor`, so the
one-time rotating password is switched off after the first run. Omit
`--rustdesk-password` and the script asks for one on the terminal instead (press
Enter on a blank prompt to generate and print one). Add any other flag from
`--help` after `"$tmp"`. Preview without touching the machine (no root needed):

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/patoliya-dev/quick-setup/master/AgentSetup/openbot-newserver-setup.sh) \
  --dry-run --owner "$USER"
```

### Why not `curl … | sudo bash`

Bash would read the installer from stdin, and the claim read then consumes a line
of the script itself — the run dies with `That does not look like an OpenBot
claim token.` Download to a file first (above), or pass `--claim` on argv.

### Pin a version

`master` moves. For a reproducible install point at a tag or a commit SHA:

```bash
.../quick-setup/refs/tags/v2.0.0/AgentSetup/openbot-newserver-setup.sh
.../quick-setup/<commit-sha>/AgentSetup/openbot-newserver-setup.sh
```

## Quick start (manual / offline)

Copy the script to the host first — for example a box that cannot reach
`raw.githubusercontent.com`:

```bash
scp openbot-newserver-setup.sh you@new-host:~/

# claim from the app: Add server -> Other options -> New server on another computer
printf '%s\n' '<claim>' | sudo bash ~/openbot-newserver-setup.sh \
  --rustdesk-password 'Kite7Harbor'

# or without a claim (sign in later with the email code):
sudo bash ~/openbot-newserver-setup.sh --rustdesk-password 'Kite7Harbor'
```

The claim goes on **stdin**, never as an argument — sudo logs argv.
Preview without touching anything: `bash openbot-newserver-setup.sh --dry-run --owner "$USER"`.

## Adding more people

Each person = **one OpenBot account + one isolated instance**:

1. Open `http://<host>:9120` (or `ssh -L 9120:127.0.0.1:9120 you@host`).
2. **Create instance** → `openbot2`, `openbot3`, … — own Unix user, HOME,
   keyring, cgroup caps. The very first one also builds the clone template from
   the vendor install, so nothing has to be pre-created.
3. **Sign in → claim** with the claim from _their_ account.

Terminal: `fleet` lists everything; `fleet logs openbot3`, `fleet restart
openbot3`, `fleet test` proves instances cannot read each other's data.

Expose the dashboard (password-protected) at install time:

```bash
sudo bash openbot-newserver-setup.sh --fleet-host 0.0.0.0 --fleet-password 'choose-one'
```

## RustDesk password

The commands in this README pass `--rustdesk-password 'Kite7Harbor'`, so an
install comes up with that permanent password and the rotating one-time code
already off.

> **Public repo warning:** this README is public, so `Kite7Harbor` is public too.
> Anyone who has the machine's RustDesk ID can connect with it. On a host
> reachable from the internet, change it after install with
> `sudo rustdesk --password '<new-password>'`.

RustDesk 1.5.x has no supported "write the password into the config" path: the
permanent password is stored as `01…` ciphertext keyed to the machine and is
only written by the app itself. `rustdesk --password` is the supported CLI and
talks to the app's IPC, which only exists in the **installed** (package +
service) layout — that is why the script installs the `.deb` and enables
`rustdesk.service` instead of a user-mode copy.

Sequence the script runs:

1. apt-installs the latest RustDesk release, enables `rustdesk.service`.
2. `rustdesk --password <pw>` (and as the desktop user if root's IPC is not the one answering).
3. Verifies with `rustdesk --option permanent-password-set` (falls back to a
   non-empty password field in `/root/.config/rustdesk/RustDesk.toml`).
4. Only after verification: `approve-mode=password` and
   `verification-method=use-permanent-password`, which switches the rotating
   one-time password off.
5. Prints the ID. When no `--rustdesk-password` was given, the script prompts
   for one on the terminal at startup (blank generates one); a generated
   password is stored in `/root/.rustdesk-password` (0600).

If verification fails, the one-time password is left enabled (so the machine
stays reachable) and the script prints the one command to finish. That case is
a real possibility because the IPC only answers once the daemon is up; check
`systemctl status rustdesk` first.

## Re-running

Idempotent: installed phases are detected and skipped; `--force` rebuilds
pieces that can be rebuilt safely. It never touches the primary's signed-in
account and never edits an OpenBot database by hand.

## Verifying afterwards

```bash
systemctl is-active openbot openbot-fleet-agent openbot-fleet-web rustdesk
sudo openbot status                 # Account + Server (online)
fleet                               # every instance + dashboard URL
fleet test                          # isolation matrix
sudo rustdesk --option permanent-password-set   # want: Y
opencode --version                  # as the owner
```

## Notes / limits

- The installer is served from
  `raw.githubusercontent.com/patoliya-dev/quick-setup/master`; the repo is
  public, so fetching it needs no token.
- The vendor installer is downloaded over TLS from GitHub and verifies its own
  release manifest; the script never pipes it to a shell.
- The embedded fleet payload is sha256-checked before use; no secrets are
  embedded.
- Instances are version-pinned at the release they were cloned from; move one
  forward with `fleet update <name>`.
- The fleet UI can restart but not delete the primary `openbot.service` — that
  belongs to the vendor updater.
- Three instances at 4–6 GiB caps do not fit on a 16 GiB host with a desktop;
  the guards shed renderers nightly and restart an instance before the cgroup
  OOM killer does, but RAM is still the budget.
